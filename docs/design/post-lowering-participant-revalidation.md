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

observedParticipants(membershipKey) =
    { rank | 该 rank 至少有一次这个 key 的 collective 贡献 }

observedContributions(membershipKey, rank) =
    该 key、该 rank 上实际看到的全部 collective，包括定不了序的

orderedSequences(membershipKey) =
    只含 lowering 之前已经定序的同 key 贡献，只做同 key 重复调用消歧

orderedRankStreams(grid, rank) =
    该 rank 上按 lowering 之前的程序顺序排成的
    (membershipKey, collective 身份) 流

participant completeness 只看 observedParticipants：
    observedParticipants(membershipKey) = P_required(grid)

次数只看 |observedContributions|，不看 orderedSequences 的长度
```

`MeshSize` 是 `shard.grid` shape 的乘积，和 RFC §1 一致。动态或空 shape 没有可枚举的 rank，沿用 `rank is outside the mesh`。

## 复审五项：反例和唯一期望

下面五条是这次要写进规则的判定。每条只有一个首报。场景 A、B、C、跨 key 反向、缺结果 pack、anchor 双射，仍按第 8 节原例。

1. **lowering 前 rank-local 顺序证据的载体和边界。** 反例：同一 rank 上两次 collective 在 lowering 之前没有同 rank frontier 边；整图 `HBGraph::reaches` 经另一 rank 的 collective 边为真，或 sync 的 `linearExtension` 用文本平局排出了先后。唯一期望：`collective instance call order does not match`。整图可达和文本平局都不能把这两次调用证成已排序。
2. **无 anchor 路径缺少顺序证据。** 反例：函数没有 `s2c2.hb_d_edges`，同一 rank、同一 membershipKey 有两次 collective，文本上能看出先后。唯一期望：`collective instance call order does not match`。不得用文本顺序配对，也不得静默接受。completeness 仍只看 `observedParticipants`。
3. **跨 key 流不等长。** 反例甲：rank 0 的已定序流是 A 然后 B，rank 1 是 A、B、B；对应位置的 key 相同。唯一期望：`collective instance has an extra participant`。流更长本身不是 call order。反例乙：rank 0 是 A 然后 B，rank 1 是 B、A、B；第一个对应位置的 key 不同。唯一期望：`collective instance call order does not match`。次数也不同时，仍先报调用顺序。
4. **结果身份和非本 rank 操作数进入首报全序。** 反例甲：某个 collective 的操作数不是该 rank 的 `stor.unpack`，同时另一个 membershipKey 缺一个有贡献的 rank。唯一期望：`collective operand is not this rank's local tensor`。反例乙：每个 rank 都有贡献和结果 pack，结果 pack 回到的对象不一致。唯一期望：`collective instance result identity does not match`。结果 pack 缺失仍报 `collective drops a participant`，不先要求结果身份对齐。
5. **`missing mesh rank` 的独立可达。** 反例甲：函数里没有 v0 collective，某个 `(global, sharding)` localize 组缺一个 rank。唯一期望：`missing mesh rank`。反例乙：localize 组缺 rank 1，并且 rank 1 没有这次 membershipKey 的 collective 贡献。唯一期望：`collective instance is missing a rank`。真实缺贡献仍先报。

## 1. Source 到 lowered 的对应

对应关系分两层。两层都不用「op 名字 + 全函数文本顺序」。

**Op 身份。** `--lower-s2c2-hb-d` 在改写之前调用 `assignAnchors`，给每个 op 一个 `s2c2.hb_anchor`，并把 collective 的 id 写入 `s2c2.hb_d_collectives`。async 的 `wrapCollective` 和 sync 的 `inlineWrapper` / `orderBlock` 都是移动已有 op，属性留在 op 上。fidelity 在 `stripRelation` 之前读这些 id。这是「这个 lowered op 就是那个 source op」的对应。它不是 participant 集合，也不能代替集合。

**Instance 身份。** 判断一个 rank 有没有这次调用，用 membership key，不是文本位置，也不把结果 pack 算进这个键：

```text
membershipKey = (signature, inputLogicalObject)

signature = op 名
          + collective 的 grid 符号
          + grid_axes
          + reduction 或 gather_axis / scatter_axis
          + 操作数类型
          + 结果类型
```

`inputLogicalObject` 是操作数 buffer 经 `stor.localize` 回到的 global object。`resultLogicalObject` 是同一 rank 上、`isCollectiveImage` 为真的那些 `stor.pack` 的 global object。结果 pack 都在、且回到的对象不一致时，沿用 `collective instance result identity does not match`。结果 pack 不在时，不拿它来做 key 对齐。

同一个 rank 上两个 collective 的 membership key 相同时，用这个 rank 自己的程序顺序区分 callsite，不用 sync 之后的全局文本顺序。`buildRankOrder` 在 lowering 之前把同一 rank 的 op 串成 frontier。sync 的 `linearExtension` 只保留这些已经存在的边。不同 rank 可以交错，全局第 i 个 collective 不是 callsite i。

**载体。** lowering 之前 rank-local 顺序证据的载体，是改写前源函数上 `buildRankOrder` 为每个 rank 建立的 frontier：同一 rank 上已经由 `front[rank]` 串起来的先后。有 `s2c2.hb_d_edges` 时，`s2c2.hb_anchor` 只把 lowered collective 对回这些 source op。调用顺序读的是这些 source op 在 lowering 之前的同 rank frontier。

**边界。** 这份证据只含同一 rank 的 frontier 边。它不含 `addCollectiveDependencies` 加上的跨 rank 边，不含整图 `HBGraph::reaches`，不含今天 `recordEdges` 按整图 `reaches` 写下的 `s2c2.hb_d_edges` 对，不含 lowered IR 的 `func.walk` 顺序，不含 sync `linearExtension` 的文本平局，也不含 lowering 之后重算出来的 frontier。整图可达或文本平局即使为真，也不能把两次 collective 证成已排序。

sync 的顺序证据必须在 lowering 之前记下。lowering 之后的 participant revalidation 不得重算 sync frontier。lowered IR 里的文本平局不得变成新的程序顺序或 happens-before 边。lowering 可以保留并校验已经记下的顺序证据，不能靠重新分析造出额外的顺序证据。

同一 rank 上 membershipKey 相同的两次 collective，只有该 rank 的程序顺序已经分出先后，才能用这个先后区分 callsite。`orderedSequences` 只做这件事。`sched.concurrent` 的兄弟之间没有这道顺序。没有这道顺序时，不用文本 walk 的下标，也不用 sync 里 `linearExtension` 的平局打破，把它们配成同一次调用。这次失败沿用 `collective instance call order does not match`。这只说明调用顺序不清。该 rank 仍留在 `observedParticipants` 里，这次贡献仍留在 `observedContributions` 里，不改记成 `collective instance is missing a rank`，也不改记成 `collective instance has an extra participant`。

跨 membershipKey 的顺序用 `orderedRankStreams[grid][rank]`。每一项保留 membershipKey 和 collective 身份。比较只用 lowering 之前的 rank-local 顺序证据，不用 lowered IR 的文本 walk，也不用线性扩展的平局，也不用整图 `HBGraph::reaches`。两个不同的 key 之间没有这道证据时，报 `collective instance call order does not match`，不得静默接受。各 key 内部的 `orderedSequences` 仍然对齐，也不能抵消这条失败。rank 0 先 A 后 B、rank 1 先 B 后 A，就是这种失败。

跨 key 流长度不同时，按对应的已定序调用比序，不把流更长本身当成顺序对不齐。先用 lowering 之前的 rank-local 证据排出各 rank 的 `orderedRankStreams`。比较第 i 个对应项：membershipKey 不同，或同一对 key 的先后与另一 rank 相反，报 `collective instance call order does not match`。对应前缀的 key 序列相同，只是某一个 rank 的 `|observedContributions|` 更大，这是真实 extra，报 `collective instance has an extra participant`。流长短不同不是 call order。若对应项已经表明顺序相反，即使次数也不同，仍先报调用顺序。

有 anchor 时，anchor fidelity 是单独的证明，不是 completeness，也不是调用顺序。`s2c2.hb_d_collectives` 里每个 id 必须恰好解析到一个 v0 collective，每个 v0 collective 必须恰好有一个被记下的 anchor。解不开、重复，或不是双射，报 `collective instance anchor does not resolve`。这只说明 source 到 lowered 的对应失败，不证明该 rank 没有贡献，也不改写 `observedParticipants`。两个 lowered collective 带着同一个 `s2c2.hb_anchor` 时，用这一句，不能只留下后写入查找表的那一个 op。

没有 anchor 时不做这条双射。这时只能说「这份 IR 自己的 participant 齐不齐」，不能说「lowering 没有丢掉源 op」。没有 `s2c2.hb_d_edges` 时，也没有 lowering 之前记下的 rank-local 顺序证据。无 anchor 路径仍用 `observedParticipants` 和 `observedContributions` 判断这份 IR 自己齐不齐、次数是否相同。需要区分同一 rank 上的两次同 key 调用，或需要比较跨 key 先后时，不得用文本 walk、`textuallyBefore` 或 `linearExtension` 平局补上这份证据。缺这份证据时报 `collective instance call order does not match`，不得静默接受。每个 rank 上每个 membershipKey 至多一次贡献，且每个 rank 的流不需要跨 key 比序时，不因为缺少顺序证据而报调用顺序。当前实现没有这条规则：无 anchor 时走 `checkLoweredShape`。`hb-d-lower-invalid.mlir` 的 `@f07_dropped_rank` 今天报的是 `collective drops a participant`，不是 `collective instance is missing a rank`。

## 2. 独立重建

`revalidateParticipants(func)` 只读 lowered 函数。它不接收源检查留下的 `CollectiveParticipant` 数组。rank 只来自再算一遍 `ownerRank`。

```text
先收集，再按第 5 节的同一优先级只报第一条。
不得先返回 duplicate mesh rank、
collective instance call order does not match、
或 extra，
从而盖住操作数不是本 rank 的 local tensor、
mesh 符号不一致、rank 越界或 missing。
调用顺序无法确定，不得记成 missing。
操作数不是本 rank 的 local tensor 时，记下该句，不把这个 C 算进
observedParticipants 或 observedContributions。此时不返回。

按 (global, sharding) 把 stor.localize 分组。
同一组里同一个 rank 出现两次：
    记下 duplicate mesh rank
某个 0 .. N-1 的 rank 不在这一组里：
    记下 missing mesh rank
这是第 4 节 Uniqueness 和第 5 节已有的规则，不是一条新诊断。
此时不返回。
有 anchor 且记下的 localize anchor 解不开：
    记下 missing mesh rank
    不记成 collective drops a participant

对 func.walk 见到的每个 v0 collective C：
  操作数必须是 stor.unpack，且 ownerRank 能从该 unpack 的 buffer 读出，
  否则记下 collective operand is not this rank's local tensor
      不把这个 C 算进 observedParticipants 或 observedContributions
      此时不返回，继续收集
  rank = ownerRank(unpack.buffer)
  grid = C 的 grid 符号，N = MeshSize(grid)
  loc  = 该 buffer 的 stor.localize
  若 shardingGrid(loc.sharding) != grid：
      记下 collective mesh does not match localize mesh
  若 rank 不在 0 .. N-1：
      记下 rank is outside the mesh
  membershipKey = (signature, inputLogicalObject)
  结果 pack 不进入 membershipKey
  observedParticipants[membershipKey] 加入 rank
  observedContributions[membershipKey][rank] 加入 C
  这两步不看程序顺序。无序的 C 仍算一次贡献
  若 C 还在，且该 rank 没有 isCollectiveImage 的结果 pack：
      记下 collective drops a participant
      不把缺结果 pack 当成 key 没对齐，也不记成 missing a rank
      不把 rank 从 observedParticipants 删除
      不把 C 从 observedContributions 删除
  若该 rank 上 isCollectiveImage 的结果 pack 都在，
      但回到的 global object 不一致：
      记下 collective instance result identity does not match
      不把结果对象写进 membershipKey
      不把 rank 从 observedParticipants 删除
  若没有 lowering 之前记下的 rank-local 顺序证据，
      并且这次比较需要先后
      （同一 rank 同一 key 已有另一次贡献，
        或同一 rank 上已有另一个 key 的贡献）：
      记下 collective instance call order does not match
      不用 walk 下标，也不用 sync 平局，也不用整图 reaches
      不把 C 插进 orderedSequences 或 orderedRankStreams
      不把 rank 从 observedParticipants 删除
      不把 C 从 observedContributions 删除
  否则若该 rank 上已有贡献，
      且 C 与其中某一次之间
      没有 lowering 之前记下的 rank-local 程序顺序：
      记下 collective instance call order does not match
      不用 walk 下标，也不用 sync 平局，也不用整图 reaches
      不把 C 插进 orderedSequences 或 orderedRankStreams
      不把 rank 从 observedParticipants 删除
      不把 C 从 observedContributions 删除
  否则这个 C 由 lowering 之前的 rank-local 先后关系定位，
      不按 func.walk 的遇到次序追加：
      orderedSequences[membershipKey][rank] 放入 C
      同 key 的第一次已定序贡献也放入，不能因为没有更早的同 key 贡献而漏掉
      orderedSequences 只做同 key 重复调用消歧
      orderedRankStreams[grid][rank] 放入 (membershipKey, C)
      流的先后是记下的 rank-local 程序顺序，不是 walk 顺序

func.walk 只用来发现 collective。
orderedSequences 和 orderedRankStreams 都按 lowering 之前记下的
rank-local 先后关系排列。
只有这道证据定不了所需先后，或各 rank 上已经定下的先后互相矛盾，才报调用顺序不清。
walk 顺序、线性扩展平局和整图 reaches 不能单独制造这个故障，也不能用来通过它。
无 anchor 且缺少这道证据时，需要比序就记下调用顺序不清，不得静默接受。

对每个 grid：
  用 lowering 之前的 rank-local 顺序证据比较各 rank 的 orderedRankStreams
  按对应的已定序调用比序，不把流更长本身当成顺序对不齐
  若第 i 个对应项的 membershipKey 不同，
      或两个 rank 上不同 key 的先后相反，
      或同一 rank 上两个 key 之间没有这道证据：
      记下 collective instance call order does not match
      不得因为每个 key 自己的 orderedSequences 看起来对齐而接受
      不因此改写 observedParticipants 或 observedContributions
  若对应前缀的 key 序列相同，只是流更长：
      不记调用顺序
      次数差留给 extra

对每个 membershipKey：
  若 observedParticipants 不是整个 0..N-1：
      记下 collective instance is missing a rank
      只因为某个 rank 的 observedContributions 为空
  次数 = 各 rank 的 |observedContributions|
  不用 |orderedSequences|
  若每个 rank 都有贡献，但次数不同：
      记下 collective instance has an extra participant
      次数不同本身不是顺序对不齐
  若已定序的同 key 贡献先后不一致，或有贡献但定不了序：
      记下 collective instance call order does not match
      序列更长或更短不单独构成这一条
  完整性用 observedParticipants
  同 key 的第 i 次对应只在 orderedSequences 含有每一次已定序贡献时成立

记下的 collective anchor 解不开、重复，或不是双射：
    记下 collective instance anchor does not resolve
    不记成 missing a rank
    不从 observedParticipants 删除仍有贡献的 rank

按第 5 节优先级发出第一条已记下的故障。
调用顺序和次数都已记下时，先报调用顺序，不让次数差盖住它。
真实缺贡献和 missing mesh rank 都已记下时，先报 missing a rank。
```

三个集合分开。`observedParticipants` 是至少有一次贡献的 rank。participant completeness 只看它。`observedContributions` 是该 key、该 rank 上实际看到的全部 collective，包括定不了序的。次数只用它的长度。`orderedSequences` 只含 lowering 之前已定序的同 key 贡献，只做重复调用消歧。`orderedRankStreams` 才比较跨 key 的顺序。调用顺序无法确定，不等于 participant 缺失，也不等于次数不同。

程序顺序是 lowering 之前记下的 per-rank frontier，只约束 `orderedSequences` 和 `orderedRankStreams`。载体是改写前 `buildRankOrder` 的同 rank frontier。边界不含整图 `HBGraph::reaches`、跨 rank collective 边、`func.walk` 顺序和 `linearExtension` 文本平局。`func.walk` 只发现有哪些 collective。这两份序列按记下的先后关系排列，不按 walk 遇到的次序追加。同 key 的第一次已定序贡献也进入 `orderedSequences`。sync 的线性扩展只保留已经存在的 per-rank 边。lowering 之后不得重算这份 frontier。lowered IR 里由平局打破得到的文本顺序不是程序顺序，也不是新的 happens-before 边，不能当作 callsite，也不能用来把一个 rank 移出 `observedParticipants`。lowering 可以保留并校验已经记下的顺序证据，不能靠重新分析造出额外的顺序证据。无 anchor 时没有这份记下的证据；需要比序就报调用顺序不清，不得用文本顺序补上。async 把 collective 移进 `sched.task` 后，`func.walk` 仍能看见它；操作数 unpack 可以留在 task 外面，`ownerRank` 不依赖 task 边界；结果对象继续用 `isCollectiveImage` 穿过 `sched.yield`，但结果对象不进入 membershipKey。

`P_required` 不从 `orderedSequences` 或 `orderedRankStreams` 归纳。某个 rank 插不进有序序列，它仍然留在 `observedParticipants` 里，它的 collective 仍留在 `observedContributions` 里，不因此变成 missing，也不因此变成 extra。只有 `observedParticipants` 真的少一个有贡献的 rank，才报 `collective instance is missing a rank`。

网格上没有任何 v0 collective 时，重建不发明一次调用。只有 localize、没有 collective，不是 participant 不完整。anchor 故障单独记下，不用来制造 missing。`s2c2.hb_d_collectives` 里有 id 解不开、重复或不是双射时，记下 `collective instance anchor does not resolve`。若同时某个 rank 的 `observedContributions` 为空，missing 仍按优先级先报，因为那个 rank 确实没有贡献；anchor 故障不是这句 missing 的理由。若 `observedParticipants` 已经齐，只报 `collective instance anchor does not resolve`，不报 missing。

## 3. Mesh 一致性

v0 不允许 collective 的 `grid` 和操作数 `stor.localize` 的 sharding grid 不是同一个符号。

RFC §1 把 rank 定义成某一个 mesh 的线性下标。§5 规定 participant 集合是这个 collective 自己的 mesh 的全部 rank。`@tp` 的 rank 0 和 `@dp` 的 rank 0 是两个参与者空间里的两个下标。两边 shape 都是 2，只说明两个空间各有两个 rank，没有给出从一边到另一边的映射。v0 也没有 subgroup：`grid_axes` 必须是该网格全部轴的一个排列。

因此不定义跨 mesh 的 rank 换算。符号不同就拒绝，包括两个 shape 都是 1 的网格。诊断是新句子 `collective mesh does not match localize mesh`，发在 collective 上。不用 `rank is outside the mesh`，也不用 `collective drops a participant`。当前实现没有这个句子；这是设计，不是已有行为。

`shardingGrid` 已经能从 `shard.sharding` 取出 grid 符号（`DistributionCoverage.cpp`）。重建只调用这个事实，不新增属性。

## 4. 五项规则

Sync 和 async 调用同一个 `revalidateParticipants`。模式只影响顺序证据。sync 校验的是 lowering 之前记下的 rank-local 顺序是否仍被文本顺序保持，不是在 lowered IR 上重算 frontier。async 用来证明同一 participant 顺序的可达，只走该 rank 的 op：`rankOf` 属于另一 rank 的 op 不进入这条路径，跨 rank 的 collective 边不能单独让这次可达成立。没有 rank 的 op，只有在它就是该 rank 的 frontier 事件时，才能进入这条路径。其他没有 rank 的 op 不能把同一 participant 的两次 collective 证成已排序。`HBGraph::reaches` 做不到这一点。完整性、调用顺序、anchor fidelity 是三件分开的证明。`observedParticipants` 只用于完整性。`observedContributions` 只用于次数。`orderedSequences` 和 `orderedRankStreams` 只用于调用顺序。anchor 解不开不改写前三个集合。

| 规则 | 判定 | 不看什么 |
| --- | --- | --- |
| Completeness | `observedParticipants(membershipKey) = P_required(grid)`。至少有一次贡献的 rank | 不看 `orderedSequences` 或 `orderedRankStreams` 是否排得下。不看次数。不看 anchor 是否解开 |
| Uniqueness | 同 key 的 callsite 只在 `orderedSequences` 已定序时区分。同一 `(global, sharding)` 的 localize 组里一个 rank 只出现一次 | 定不了序的两次贡献不是少一次，也不是多一次 |
| No-extra | 次数是 `|observedContributions(membershipKey, rank)|`。无序贡献仍算一次。没有 `0 .. N-1` 之外的 rank | 不用 `|orderedSequences|`。网格上多一个没用到的 localize，而没有任何 collective，不算 extra participant |
| Anchor fidelity | 记下的 collective anchor 恰好双射到现有 v0 collective。失败报 `collective instance anchor does not resolve` | 不证明该 rank 没有贡献。不代替 completeness 或调用顺序 |
| Order fidelity | sync 只校验 lowering 之前记下的 rank-local 顺序，不重算 frontier，文本平局不成为新的 happens-before 边。async 证明同一 participant 的顺序时不走其他 rank；没有 rank 的 op 只有作为该 rank 的 frontier 事件才能进入这条路径。跨 key 的比较只用 `orderedRankStreams`，流不等长时按对应调用比序 | 整图 `HBGraph::reaches` 不是这条顺序证据。lowering 之后重算出来的 frontier 也不是。各 key 内部对齐不能代替跨 key 顺序。流更长本身不是 call order |

上表是五项：Completeness、Uniqueness、No-extra、Anchor fidelity、Order fidelity。

`collective instance is missing a rank` 的条件是：这次 membershipKey 的 `observedParticipants` 里没有某个 `0 .. N-1` 的 rank，因为该 rank 没有 collective 贡献。membershipKey 只有 signature 和输入逻辑对象，不包含结果 pack，也不包含程序顺序。插不进 `orderedSequences` 不是这个条件。`collective drops a participant` 的条件是：这个 collective op 还在，但它自己的 rank 没有 `isCollectiveImage` 的结果 pack。collective 还在、自己的结果 pack 不在时，用 `collective drops a participant`。缺结果 pack 不得先被要求完成 key 对齐，才允许报这句，也不得因此改记成 missing a rank，也不得把该 rank 移出 `observedParticipants`。某个 rank 根本没有 collective 时，仍然先报 missing a rank。

## 5. 诊断矩阵

| 情况 | 句子 | 现在有没有 |
| --- | --- | --- |
| collective 的操作数不是该 rank 的 `stor.unpack`，或 `ownerRank` 读不出 | `collective operand is not this rank's local tensor` | 有。源检查和 fidelity 的 `checkContribution` 会发 |
| `observedParticipants` 里没有某个 `0 .. N-1` 的 rank：该 rank 没有这次 membershipKey 的 collective 贡献。结果 pack 和程序顺序都不参加这个集合 | `collective instance is missing a rank` | 有。源检查会发。fidelity 的 anchor 路径今天不发 |
| 每个 rank 的 `observedContributions` 都非空，但 `|observedContributions|` 不同。无序贡献仍算一次。跨 key 流对应前缀相同、只是更长，也是这一句 | `collective instance has an extra participant` | 没有。今天长短不齐一律报 missing |
| 同一 localize 组里 rank 重复 | `duplicate mesh rank` | 有。只在源检查的 `checkLocalizeGroups` |
| rank 下标不在该网格内 | `rank is outside the mesh` | 有 |
| collective grid 和 localize mesh 不是同一个符号 | `collective mesh does not match localize mesh` | 没有 |
| 同 key 定不了序，或 `orderedRankStreams` 跨 key 的对应调用 key 不同或先后相反，或两个 key 之间没有 lowering 之前的 rank-local 顺序证据。无 anchor 且缺少这道证据、又需要比序时，也是这一句。次数和 `observedParticipants` 不因此改变 | `collective instance call order does not match` | 有。这是顺序，不是成员资格。这句包括「没有程序顺序」和跨 key 顺序。不得改记成 missing 或 extra。不得静默接受 |
| collective 还在，自己的 rank 没有 `isCollectiveImage` 的结果 pack。不先要求结果对象 key 对齐 | `collective drops a participant` | 有。设计上只保留这个意思 |
| 结果 pack 都在，但回到的 global object 不一致 | `collective instance result identity does not match` | 有。源检查的 `matchCollectiveInstances` 会发 |
| 记下的 collective anchor 解不开、重复，或不是双射。每个 rank 仍可能有贡献 | `collective instance anchor does not resolve` | 没有。今天误用 missing a rank 或 `collective drops a participant` |
| 某个 `(global, sharding)` localize 组没有覆盖 `0 .. N-1`，或记下的 localize anchor 解不开 | `missing mesh rank` | 有。源检查的 `checkLocalizeGroups` 会发。localize anchor 解不开时，今天误用 `collective drops a participant` |

优先级与第 2 节相同，只报第一条：操作数不是本 rank 的 local tensor，然后 mesh 符号不一致，然后 rank 越界，然后 missing（`collective instance is missing a rank`），然后 localize 缺失（`missing mesh rank`），然后 `duplicate mesh rank`，然后调用顺序，然后 extra（`collective instance has an extra participant`），然后结果 pack 缺失，然后结果身份不一致（`collective instance result identity does not match`），最后是 `collective instance anchor does not resolve`。不得先报 `duplicate mesh rank`、调用顺序或 extra，从而盖住操作数、mesh 符号、rank 越界或 missing。调用顺序先于 extra，不得用次数差盖住 `collective instance call order does not match`。调用顺序无法确定，不得变成假的 missing 或假的 extra。missing 只在 `observedParticipants` 真的少一个有贡献的 rank 时成立。extra 只在 `|observedContributions|` 不同时成立。缺 rank 优先于多一次调用，也优先于结果 pack 缺失、结果身份和 anchor 对应失败，因为验收的是不完整。真实缺贡献优先于 `missing mesh rank`。collective 还在而结果 pack 不在时，用 `collective drops a participant`。结果 pack 都在且对象不一致时，才用 `collective instance result identity does not match`。anchor 解不开不占用 missing 这一句。

`missing mesh rank` 可以独立成为首报，条件是没有更高优先级的已记下故障，并且下面至少一条成立：某个 `(global, sharding)` localize 组没有覆盖该网格的 `0 .. N-1`；或者有 anchor 时记下的 localize anchor 解不开。函数里没有任何 v0 collective 时，重建不发明 missing a rank，localize 组缺 rank 就可以报 `missing mesh rank`。每个已出现的 membershipKey 的 `observedParticipants` 都已经等于 `P_required`，而另一个对象的 localize 组仍缺 rank 时，也可以报 `missing mesh rank`。某个 rank 真的没有这次 membershipKey 的 collective 贡献时，即使同一 rank 的 localize 也缺，仍先报 `collective instance is missing a rank`。

Runtime 不在矩阵里。`s2c2-dist-runtime` 的 `MPI_Comm_size` 仍然只和它手里那份 IR 的匹配结果比较。

## 6. 两个现有函数的职责

`checkRecorded` 继续负责 localize 和 collective 的 anchor 还能解析，以及 `s2c2.hb_d_edges` 仍然成立。sync 用 `textuallyBefore` 只校验 lowering 之前记下的边是否仍向前；它不重算 frontier，文本平局也不变成新的 happens-before 边。async 里同一 participant 的顺序不使用整图 `HBGraph::reaches`。调用顺序的载体是 lowering 之前的 rank-local frontier，不是这份整图边表。解析失败时改用矩阵里的句子。它不再把「anchor 都还在」写成 completeness。完整性只分类 `observedParticipants`。次数只分类 `observedContributions`。调用顺序只分类 `orderedSequences` 和 `orderedRankStreams`。anchor 对应只分类记下的 id 是否双射。四件事不互相改写。某个 rank 没有 collective 贡献时，先报 `collective instance is missing a rank`。collective 还在、只是自己的结果 pack 不在时，报 `collective drops a participant`；这个判定不要求结果对象先完成 key 对齐。membershipKey 不含 `resultLogicalObject`，缺 pack 不阻止观察 participant，也不变成 missing a rank。结果身份只在相关 pack 都在时另查，句子仍是 `collective instance result identity does not match`。lowering 之前的 rank-local 顺序证据不够，或跨 key 的对应调用不一致、或两个 key 之间没有顺序证据时，报 `collective instance call order does not match`。该 rank 留在 `observedParticipants`，该 collective 留在 `observedContributions`，仍算一次。跨 key 流对应前缀相同、只是次数不同时，报 extra，不报 call order。anchor 解不开报 `collective instance anchor does not resolve`，不报 missing a rank。`checkContribution` 仍然是 `collective drops a participant` 的来源，它不负责把缺 pack、无序或 anchor 失败提升成缺 rank。

`checkLoweredShape` 是今天无 anchor 路径的现状：它按 `0 .. mesh-1` 查 localize、同类型输入 pack 和结果 pack，缺一项就报 `collective drops a participant`。`@f07_dropped_rank` 走的就是这条路径，今天的句子不是 `collective instance is missing a rank`。设计上，无 anchor 时改为调用同一个 `revalidateParticipants`，手写的不完整 IR 才得到同一句 missing 诊断。无 anchor 且缺少 lowering 前 rank-local 顺序证据时，需要比序就报 `collective instance call order does not match`，不得用文本顺序补证。这条路径仍然只证明「这份 IR 自己不完整」。测试正常 lowering 时必须先跑 lower，让 `s2c2.hb_d_edges` 存在，从而走 `checkRecorded` 加重建，而不是走今天的 `checkLoweredShape`。

`checkContribution` 保留，并且是 `collective drops a participant` 的唯一来源。

## 7. 不新增 IR 类型

重建用到的都已经在 IR 里：

- `shard.grid` 的 shape 给出 `P_required`。Lowering 不改它。
- collective 的 `grid`、`grid_axes`、reduction、`gather_axis`、`scatter_axis` 和类型给出 signature。
- `stor.unpack` 和 `stor.localize` 的 `rank` 给出 participant 下标。
- `shard.sharding` 的 grid 符号给出 localize 所属的 mesh。
- `stor.pack` 加上 `isCollectiveImage` 给出结果对象。
- `s2c2.hb_anchor` 和 `s2c2.hb_d_collectives` 只做 op 双射。它们是 lowering 和 fidelity 之间已有的属性，fidelity 结束时 `stripRelation` 会删掉，不是新的 dialect 类型。
- lowering 之前的 rank-local 顺序证据也不是新的 dialect 类型。它是改写前 `buildRankOrder` 的同 rank frontier。现有 `s2c2.hb_d_edges` 是整图 `reaches` 对，不是这份载体。

缺一个 rank 时不需要给它补一个 anchor。网格已经把这个整数列出来了。

不增加 `dist.mesh`、participant 列表属性、新的 collective op，也不把源检查的 `CollectiveParticipant` 向量写进 IR。

## 8. 验收例子

这些例子说明设计，这次不写成测试，也不跑。

1. `shard.grid @tp(shape = 2)`，rank 0 和 rank 1 都有 localize，只有 rank 0 有 `shard.all_reduce` 和它的结果 pack。不跑源检查。`--lower-s2c2-hb-d=async` 然后 `--check-s2c2-hb-d-fidelity=mode=async` 必须失败，句子是 `collective instance is missing a rank`。函数上有 `s2c2.hb_d_edges`，所以失败点不是 `checkLoweredShape`。`mode=sync` 同样失败，同一句。
2. 两个 rank 的 all-reduce、all-gather、reduce-scatter 都在。async 和 sync 都通过。集合是 `{0,1}`。
3. 同一 mesh 上两个对象各有一次完整调用。重建出两个 instance，不能把对象 B 的 rank 1 填进对象 A。
4. collective 在 `@tp` 上，操作数 localize 的 sharding 在 `@dp` 上，两边 shape 都是 2，rank 0 和 1 的整数都出现。必须失败，句子是 `collective mesh does not match localize mesh`。
5. 直接把例子 1 交给 fidelity，不先 lower。今天走 `checkLoweredShape`，失败句子是 `collective drops a participant`，不是 missing a rank。设计上这条无 anchor 路径改走重建后，才应报 `collective instance is missing a rank`。无论现状还是设计，这个结果都不算验收 1 已经成立。
6. `MPI_Comm_size` 等于 2 不能让例子 1 通过。
7. 场景 A。mesh 为 2。rank 0 上同一 membershipKey 有两次 collective，lowering 之前无法定序。rank 1 上同一 key 有两次，且已有程序顺序。两边的 `observedContributions` 都是两次。`observedParticipants` 是 `{0,1}`。报 `collective instance call order does not match`。不得报 missing，也不得报 extra。
8. 场景 B。某个 rank 真的没有这次 membershipKey 的 collective。`observedParticipants` 少这个 rank。`observedContributions` 对这个 rank 为空。报 `collective instance is missing a rank`。
9. 场景 C。每个 rank 都有贡献，但一个 rank 的 `observedContributions` 多一次。按实际观察到的次数报 `collective instance has an extra participant`。这不是 missing，也不是无序。若同时还有调用顺序不清，先报 `collective instance call order does not match`，不让次数差盖住它。
10. 跨 key。rank 0 的 `orderedRankStreams` 先 A 后 B，rank 1 先 B 后 A。A 自己的序列和 B 自己的序列都可以对齐。仍报 `collective instance call order does not match`。不得静默接受。两个 rank 若都有 A 和 B，`observedParticipants` 仍含这两个 rank。
11. 每个 rank 仍有同 key 贡献，但一条记下的 collective anchor 解不开，或同一个 anchor 落在两个 collective 上。报 `collective instance anchor does not resolve`。不得报 `collective instance is missing a rank`。
12. 复审第 1 项。同一 rank 两次 collective 在 lowering 之前没有同 rank frontier 边。整图 `reaches` 或 sync 文本平局为真。报 `collective instance call order does not match`。
13. 复审第 2 项。无 `s2c2.hb_d_edges`，同一 rank 同一 key 两次 collective。报 `collective instance call order does not match`。不得用文本顺序配对。
14. 复审第 3 项。rank 0 的流是 A 然后 B，rank 1 是 A、B、B，对应前缀相同。报 `collective instance has an extra participant`。若 rank 1 是 B、A、B，先报 `collective instance call order does not match`。
15. 复审第 4 项。操作数不是本 rank 的 local tensor，同时另有缺贡献。先报 `collective operand is not this rank's local tensor`。结果 pack 都在但对象不一致，报 `collective instance result identity does not match`。
16. 复审第 5 项。没有 v0 collective，localize 组缺一个 rank。报 `missing mesh rank`。localize 组缺 rank 且该 rank 没有 collective 贡献。先报 `collective instance is missing a rank`。

## 核对

对照基线 `a9ef8a7` 的 lowering、fidelity，以及 #421 的 rank-local HB 审计。该审计不在本仓库。只核下面四项。

**A. Anchor 唯一性：需要补一句约束。** `assignAnchors` 给每个 op 一个互异的整数。`wrapCollective` 和 `inlineWrapper` 移动 collective，不复制它，所以当前 lowering 里一个 source collective 的 anchor 仍在那一个 op 上。上面的双射已经要求每个记下的 id 对应一个 collective，每个 collective 有一个记下的 anchor。共用同一个 id 的两个 collective 不能当成同一个 participant 的两份写法；这句原先没有。现有 `anchorsOf` 是 `byId[id] = op`，后遇到的 op 盖住前一个，查找仍像「一个 id 一个 op」。

**B. Rank-local 调用顺序：已由当前设计覆盖。** 同一 rank 上 signature 和逻辑对象 key 相同的两次调用，用该 rank 自己的程序顺序区分。`buildRankOrder` 把同一 rank 的 op 串在 `front[rank]` 上，sync 的 `linearExtension` 保留这些边。另一 rank 在 sync 里插到中间，只改变全局文本位置；全局第 i 个 collective 不是 callsite。

**C. reaches 的 rank 边界：需要补一句约束。** 原设计把 async 的顺序证据写成 `reaches`，没有排除跨 rank 边。设计要求是：这条可达只证明同一 participant 的顺序。现有实现不是这条要求。`HBGraph::reaches` 沿全部后继走，fidelity 的 `checkRecorded` 在 async 用的就是它。`addCollectiveDependencies` 会加上另一 rank 的输入到本 rank collective 的边，整图可达可以因此为真。`reachesOnRank` 在 `CheckS2C2HbD.cpp` 里，下一步的 `rankOf` 不是目标 rank 时不入栈；调用它的前提是 wait token 的 rank 已经等于该 collective 操作数的 rank。#421 的审计写明 `reaches(wait, rank 1 collective)` 仍可经跨 rank 边为真，嵌套 rank 的测试在 must-valid 处返回，没有调用 `reachesOnRank`。那次审计不是 `reachesOnRank` 的专项覆盖。

**D. Mesh 符号一致：已由当前设计覆盖。** collective 的 grid 和 localize 的 sharding grid 必须是同一个符号。`@tp(shape = 2)` 不是 `@dp(shape = 2)`。shape 相同不建立 rank 映射。代码没有做符号比较：`ownerRank` 只读 localize 上的整数，`signatureOf` 只记下 collective 自己的 grid。

## 不做的事

不把这份设计写成 pass，不改 `CheckS2C2HbD.cpp` 和 `LowerS2C2HbD.cpp`，不改 RFC 页面，不打开 `next_cut`。实现与否等这次设计被接受后再决定。
