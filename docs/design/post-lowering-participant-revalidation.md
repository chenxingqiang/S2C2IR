---
cursor:
  subagentId: "bc-3e1a2a39-111e-5e33-a726-d418e70ccb27"
---

# Post-Lowering Participant Revalidation — 设计

设计阶段。基线 `main@a9ef8a7f0740264169bb5745a01ca60a16db8ecc`。不改源码、测试、分支或 PR。`can-run-plan` 仍是 `no`，`next_cut` 仍是 `NOT OPENED`。不返工 #418、#419、#421，不改 W0-3/2 apply host。

审计结论已冻结在 `docs/design/collective-participant-completeness-audit.md`。本文只规定 lowering 之后怎样独立重建并核对 participant，不实现它。

## 要证明的事

源检查已经能发现 participant 不完整。正常 lowering 不删 collective，但 fidelity 在函数带有 `s2c2.hb_d_edges` 时只走 `checkRecorded`：记下的 anchor 还在，每个还在的 collective 自己的 rank 有结果 pack。源程序若缺一个 rank，这个 rank 没有 anchor，fidelity 不会再找它。

验收标准：即使不跑 `--check-s2c2-hb-d`，`--lower-s2c2-hb-d` 之后的 `--check-s2c2-hb-d-fidelity` 也要拒绝 participant 不完整的 IR。拒绝发生在有 `s2c2.hb_d_edges` 的路径上。没有 anchor 的 `checkLoweredShape` 不能拿来充当这个证明。

因此降低后的检查不能把「源检查当时看到的 participant 列表」当作 oracle。那份列表和 lowered IR 会一起缺 rank，等式会假成立。预期集合来自仍然留在模块里的 `shard.grid`。观察到的集合每次都从 collective 的操作数重新推导。

```text
P_required(grid) = { 0, 1, ..., MeshSize(grid) - 1 }

P_lowered(instance) = { ownerRank(operand of C) | C 属于这个 instance }

要证的等式：P_lowered(instance) = P_required(grid(instance))
```

`MeshSize` 是 `shard.grid` shape 的乘积，和 RFC §1 一致。动态或空 shape 没有可枚举的 rank，沿用 `rank is outside the mesh`。

## 1. Source 到 lowered 的对应

对应关系分两层。两层都不用「op 名字 + 全函数文本顺序」。

**Op 身份。** `--lower-s2c2-hb-d` 在改写之前调用 `assignAnchors`，给每个 op 一个 `s2c2.hb_anchor`，并把 collective 的 id 写入 `s2c2.hb_d_collectives`。async 的 `wrapCollective` 和 sync 的 `inlineWrapper` / `orderBlock` 都是移动已有 op，属性留在 op 上。fidelity 在 `stripRelation` 之前读这些 id。这是「这个 lowered op 就是那个 source op」的对应。它不是 participant 集合，也不能代替集合。

**Instance 身份。** 同一次调用的键是现在 `keyOf` 已经使用的语义键，不是文本位置：

```text
key = (signature, inputLogicalObject, resultLogicalObject)

signature = op 名
          + collective 的 grid 符号
          + grid_axes
          + reduction 或 gather_axis / scatter_axis
          + 操作数类型
          + 结果类型
```

`inputLogicalObject` 是操作数 buffer 经 `stor.localize` 回到的 global object。`resultLogicalObject` 是同一 rank 上、`isCollectiveImage` 为真的那些 `stor.pack` 的 global object。同一个 collective 的结果 pack 必须回到同一个对象，否则沿用 `collective instance result identity does not match`。

同一个 rank 上两个 collective 的 key 相同时，用这个 rank 自己的程序顺序区分 callsite，不用 sync 之后的全局文本顺序。`buildRankOrder` 把同一 rank 的 op 串成 frontier。sync 的 `linearExtension` 保留这些边，所以同一 rank 的相对顺序在重排后还在。不同 rank 可以交错，全局第 i 个 collective 不是 callsite i。

同一 rank 上 key 相同的两次 collective，只有该 rank 的程序顺序已经分出先后，才能用这个先后区分 callsite。`sched.concurrent` 的兄弟之间没有这道顺序。没有这道顺序时，不用文本 walk 的下标，也不用 sync 里 `linearExtension` 的平局打破，把它们配成同一次调用。这次失败沿用 `collective instance call order does not match`。这里的意思是该 rank 没有能区分这两次调用的程序顺序。

有 anchor 时，再加一条双射，作为 Fidelity 而不是 Completeness：

- `s2c2.hb_d_collectives` 里每个 id 恰好解析到一个 v0 collective。
- 每个 v0 collective 恰好有一个被记下的 anchor。

两个 lowered collective 带着同一个 `s2c2.hb_anchor` 时，对应是坏的。这不是同一个 participant 的两份写法。不能只留下后写入查找表的那一个 op，再把另一个 collective 当成这次调用的重复表示。

没有 anchor 时不做这条双射。这时只能说「这份 IR 自己的 participant 齐不齐」，不能说「lowering 没有丢掉源 op」。

## 2. 独立重建

`revalidateParticipants(func)` 只读 lowered 函数。它不接收源检查留下的 `CollectiveParticipant` 数组。rank 只来自再算一遍 `ownerRank`。

```text
按 (global, sharding) 把 stor.localize 分组。
同一组里同一个 rank 出现两次：
    duplicate mesh rank
这是第 4 节 Uniqueness 和第 5 节已有的规则，不是一条新诊断。

对 func.walk 见到的每个 v0 collective C：
  操作数必须是 stor.unpack，否则
      collective operand is not this rank's local tensor
  rank = ownerRank(unpack.buffer)
  grid = C 的 grid 符号，N = MeshSize(grid)
  loc  = 该 buffer 的 stor.localize
  若 shardingGrid(loc.sharding) != grid：
      collective mesh does not match localize mesh
  若 rank 不在 0 .. N-1：
      rank is outside the mesh
  计算 key
  若同一 rank 上同一 key 的另一次调用与 C 之间没有程序顺序：
      collective instance call order does not match
      不用 walk 下标，也不用 sync 平局把它们配成同一次调用
  否则把 C 按该 rank 的程序顺序追加到 sequence[grid][rank]

对每个出现过 collective 的 grid：
  对每个 key：
    present = { r in 0..N-1 | 这个 rank 的序列含该 key }
    若 present 不是整个 0..N-1：
        collective instance is missing a rank
    若每个 rank 都有该 key，但次数不同：
        collective instance has an extra participant
    若次数相同但该 rank 序列中的顺序不同：
        collective instance call order does not match
    否则这个 key 的第 i 次出现是一个 instance
        P_lowered = {0..N-1}
        每个 rank 恰好一个 op
```

程序顺序是定义。文本 walk 只有在它已经尊重 per-rank happens-before 时才能当作这个顺序的实现。sync 的线性扩展只保留已经存在的 per-rank 边。它给没有边的同一 rank 调用补上的文本顺序，不是程序顺序，不能当作 callsite。async 把 collective 移进 `sched.task` 后，`func.walk` 仍能看见它；操作数 unpack 可以留在 task 外面，`ownerRank` 不依赖 task 边界；结果对象继续用 `isCollectiveImage` 穿过 `sched.yield`。

`P_required` 不从 `sequence` 里「已经出现的 rank」归纳。某个 rank 的序列是空的，它仍然在 `0 .. N-1` 里，于是 `present` 不是全集。这就是绕过源检查之后仍能拒绝缺 rank 的原因。

网格上没有任何 v0 collective 时，重建不发明一次调用。只有 localize、没有 collective，不是 participant 不完整。`s2c2.hb_d_collectives` 非空但一个 collective 都解不开时，这是记下的 op 丢了，按缺少的 rank 报 `collective instance is missing a rank`，不要报 `collective drops a participant`。

## 3. Mesh 一致性

v0 不允许 collective 的 `grid` 和操作数 `stor.localize` 的 sharding grid 不是同一个符号。

RFC §1 把 rank 定义成某一个 mesh 的线性下标。§5 规定 participant 集合是这个 collective 自己的 mesh 的全部 rank。`@tp` 的 rank 0 和 `@dp` 的 rank 0 是两个参与者空间里的两个下标。两边 shape 都是 2，只说明两个空间各有两个 rank，没有给出从一边到另一边的映射。v0 也没有 subgroup：`grid_axes` 必须是该网格全部轴的一个排列。

因此不定义跨 mesh 的 rank 换算。符号不同就拒绝，包括两个 shape 都是 1 的网格。诊断是新句子 `collective mesh does not match localize mesh`，发在 collective 上。不用 `rank is outside the mesh`，也不用 `collective drops a participant`。当前实现没有这个句子；这是设计，不是已有行为。

`shardingGrid` 已经能从 `shard.sharding` 取出 grid 符号（`DistributionCoverage.cpp`）。重建只调用这个事实，不新增属性。

## 4. 四项规则

Sync 和 async 调用同一个 `revalidateParticipants`。模式只影响顺序证据。sync 用 `textuallyBefore`。async 用来证明同一 participant 顺序的可达，只走该 rank 的 op：`rankOf` 属于另一 rank 的 op 不进入这条路径，跨 rank 的 collective 边不能单独让这次可达成立。没有 rank 的 op，只有在它就是该 rank 的 frontier 事件时，才能进入这条路径。其他没有 rank 的 op 不能把同一 participant 的两次 collective 证成已排序。`HBGraph::reaches` 做不到这一点。参与者集合不分成两套规则。

| 规则 | 判定 | 不看什么 |
| --- | --- | --- |
| Completeness | 每个 instance 的 `P_lowered = P_required(grid)` | 不看源检查留下的 rank 列表 |
| Uniqueness | 一个 `(grid, key, callsite, rank)` 只有一个 collective。同一 `(global, sharding)` 的 localize 组里一个 rank 只出现一次 | 两个 rank 各有两次相同的 key，是两次调用，不是重复 |
| No-extra | 没有 `0 .. N-1` 之外的 rank。没有只在部分 rank 上多出来的 key | 网格上多一个没用到的 localize，而没有任何 collective，不算 extra participant |
| Fidelity | 有 anchor 时，`s2c2.hb_d_collectives` 和现有 collective 双射，且同一个 anchor 不能落在两个 collective 上。sync 的边用 `textuallyBefore`。async 证明同一 participant 的顺序时不走其他 rank；没有 rank 的 op 只有作为该 rank 的 frontier 事件才能进入这条路径。签名从 op 自己读 | 双射不证明集合完整。没有 anchor 时不做双射。整图 `HBGraph::reaches` 不是这条顺序证据 |

`collective drops a participant` 收窄为：这个 collective op 还在，但它自己的 rank 没有 `isCollectiveImage` 的结果 pack。这是 `checkContribution` 里 `sawResult == false` 的情况。它不表示「网格里某个 rank 没有 collective」。

## 5. 诊断矩阵

| 情况 | 句子 | 现在有没有 |
| --- | --- | --- |
| `0 .. N-1` 里某个 rank 没有这次 key | `collective instance is missing a rank` | 有。源检查会发。fidelity 的 anchor 路径今天不发 |
| 每个 rank 都有这次 key，但某个 rank 次数更多 | `collective instance has an extra participant` | 没有。今天长短不齐一律报 missing |
| 同一 localize 组里 rank 重复 | `duplicate mesh rank` | 有。只在源检查的 `checkLocalizeGroups` |
| rank 下标不在该网格内 | `rank is outside the mesh` | 有 |
| collective grid 和 localize mesh 不是同一个符号 | `collective mesh does not match localize mesh` | 没有 |
| key 相同但各 rank 的程序顺序不同，或同一 rank 上 key 相同的两次调用之间没有程序顺序 | `collective instance call order does not match` | 有。这是顺序，不是成员资格。这句包括「没有程序顺序」 |
| collective 还在，自己的结果 pack 没有 | `collective drops a participant` | 有。设计上只保留这个意思 |
| 记下的 collective anchor 解不开 | `collective instance is missing a rank` | 今天误用 `collective drops a participant` |
| 记下的 localize anchor 解不开 | `missing mesh rank` | 今天误用 `collective drops a participant` |

优先级：mesh 符号不一致，然后 rank 越界，然后 localize 重复或缺失，然后 missing，然后 extra，然后调用顺序，最后才是结果 pack 缺失。缺 rank 优先于多一次调用，因为验收的是不完整。

Runtime 不在矩阵里。`s2c2-dist-runtime` 的 `MPI_Comm_size` 仍然只和它手里那份 IR 的匹配结果比较。

## 6. 两个现有函数的职责

`checkRecorded` 继续负责 localize 和 collective 的 anchor 还能解析，以及 `s2c2.hb_d_edges` 仍然成立。sync 的边用 `textuallyBefore`。async 里同一 participant 的顺序不使用整图 `HBGraph::reaches`。解析失败时改用矩阵里的句子。它不再把「anchor 都还在」写成 completeness。完整性分类先于 `checkContribution`。缺 rank 仍在时，先报 `collective instance is missing a rank`，不先报 `collective drops a participant`。`checkContribution` 在这之后检查每个还在的 collective 自己的结果 pack 和顺序。

`checkLoweredShape` 不再单独用「函数里某个 rank 有没有任意 localize、有没有一个类型相同的 pack」近似 participant。那个近似会把别的对象上的 pack 算进这个 collective。无 anchor 时也调用同一个 `revalidateParticipants`，所以手写的不完整 IR 得到同一句 missing 诊断。这条路径仍然只证明「这份 IR 自己不完整」。测试正常 lowering 时必须先跑 lower，让 `s2c2.hb_d_edges` 存在，从而走 `checkRecorded` 加重建，而不是走 `checkLoweredShape`。

`checkContribution` 保留，并且是 `collective drops a participant` 的唯一来源。

## 7. 不新增 IR 类型

重建用到的都已经在 IR 里：

- `shard.grid` 的 shape 给出 `P_required`。Lowering 不改它。
- collective 的 `grid`、`grid_axes`、reduction、`gather_axis`、`scatter_axis` 和类型给出 signature。
- `stor.unpack` 和 `stor.localize` 的 `rank` 给出 participant 下标。
- `shard.sharding` 的 grid 符号给出 localize 所属的 mesh。
- `stor.pack` 加上 `isCollectiveImage` 给出结果对象。
- `s2c2.hb_anchor` 和 `s2c2.hb_d_collectives` 只做 op 双射。它们是 lowering 和 fidelity 之间已有的属性，fidelity 结束时 `stripRelation` 会删掉，不是新的 dialect 类型。

缺一个 rank 时不需要给它补一个 anchor。网格已经把这个整数列出来了。

不增加 `dist.mesh`、participant 列表属性、新的 collective op，也不把源检查的 `CollectiveParticipant` 向量写进 IR。

## 8. 验收例子

这些例子说明设计，这次不写成测试，也不跑。

1. `shard.grid @tp(shape = 2)`，rank 0 和 rank 1 都有 localize，只有 rank 0 有 `shard.all_reduce` 和它的结果 pack。不跑源检查。`--lower-s2c2-hb-d=async` 然后 `--check-s2c2-hb-d-fidelity=mode=async` 必须失败，句子是 `collective instance is missing a rank`。函数上有 `s2c2.hb_d_edges`，所以失败点不是 `checkLoweredShape`。`mode=sync` 同样失败，同一句。
2. 两个 rank 的 all-reduce、all-gather、reduce-scatter 都在。async 和 sync 都通过。集合是 `{0,1}`。
3. 同一 mesh 上两个对象各有一次完整调用。重建出两个 instance，不能把对象 B 的 rank 1 填进对象 A。
4. collective 在 `@tp` 上，操作数 localize 的 sharding 在 `@dp` 上，两边 shape 都是 2，rank 0 和 1 的整数都出现。必须失败，句子是 `collective mesh does not match localize mesh`。
5. 直接把例子 1 交给 fidelity，不先 lower。也失败，句子相同。这个结果只说明无 anchor 路径和重建共用诊断。它不算验收 1 已经成立。
6. `MPI_Comm_size` 等于 2 不能让例子 1 通过。

## 核对

对照基线 `a9ef8a7` 的 lowering、fidelity，以及 #421 的 rank-local HB 审计。该审计不在本仓库。只核下面四项。

**A. Anchor 唯一性：需要补一句约束。** `assignAnchors` 给每个 op 一个互异的整数。`wrapCollective` 和 `inlineWrapper` 移动 collective，不复制它，所以当前 lowering 里一个 source collective 的 anchor 仍在那一个 op 上。上面的双射已经要求每个记下的 id 对应一个 collective，每个 collective 有一个记下的 anchor。共用同一个 id 的两个 collective 不能当成同一个 participant 的两份写法；这句原先没有。现有 `anchorsOf` 是 `byId[id] = op`，后遇到的 op 盖住前一个，查找仍像「一个 id 一个 op」。

**B. Rank-local 调用顺序：已由当前设计覆盖。** 同一 rank 上 signature 和逻辑对象 key 相同的两次调用，用该 rank 自己的程序顺序区分。`buildRankOrder` 把同一 rank 的 op 串在 `front[rank]` 上，sync 的 `linearExtension` 保留这些边。另一 rank 在 sync 里插到中间，只改变全局文本位置；全局第 i 个 collective 不是 callsite。

**C. reaches 的 rank 边界：需要补一句约束。** 原设计把 async 的顺序证据写成 `reaches`，没有排除跨 rank 边。设计要求是：这条可达只证明同一 participant 的顺序。现有实现不是这条要求。`HBGraph::reaches` 沿全部后继走，fidelity 的 `checkRecorded` 在 async 用的就是它。`addCollectiveDependencies` 会加上另一 rank 的输入到本 rank collective 的边，整图可达可以因此为真。`reachesOnRank` 在 `CheckS2C2HbD.cpp` 里，下一步的 `rankOf` 不是目标 rank 时不入栈；调用它的前提是 wait token 的 rank 已经等于该 collective 操作数的 rank。#421 的审计写明 `reaches(wait, rank 1 collective)` 仍可经跨 rank 边为真，嵌套 rank 的测试在 must-valid 处返回，没有调用 `reachesOnRank`。那次审计不是 `reachesOnRank` 的专项覆盖。

**D. Mesh 符号一致：已由当前设计覆盖。** collective 的 grid 和 localize 的 sharding grid 必须是同一个符号。`@tp(shape = 2)` 不是 `@dp(shape = 2)`。shape 相同不建立 rank 映射。代码没有做符号比较：`ownerRank` 只读 localize 上的整数，`signatureOf` 只记下 collective 自己的 grid。

## 不做的事

不把这份设计写成 pass，不改 `CheckS2C2HbD.cpp` 和 `LowerS2C2HbD.cpp`，不改 RFC 页面，不打开 `next_cut`。实现与否等这次设计被接受后再决定。
