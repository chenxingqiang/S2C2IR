---
cursor:
  subagentId: "bc-3e1a2a39-111e-5e33-a726-d418e70ccb27"
---

# Collective Participant Completeness — 设计审计

基线 `main@a9ef8a7f0740264169bb5745a01ca60a16db8ecc`。本文只改设计文档，不改源码或测试，不实现重建。`can-run-plan` 仍是 `no`，`next_cut` 仍是 `NOT OPENED`。

结论：**DESIGN-GAP**。源检查能从 `shard.grid` 推出完整 participant 集合。Lowering 本身不删 collective。Lowering 之后的 fidelity 只证明「源里已经出现的 collective 和 localize 还在」，不会重新对照 mesh。因此不能单靠 lowered IR 证明 \(P_{\mathrm{lowered}} = P_{\mathrm{source}}\)。

这个结论已冻结。下一步只做设计，见 `docs/design/post-lowering-participant-revalidation.md`。不实现，不开 `next_cut`。

## 冻结的验证层

| 验证层 | 状态 |
| --- | --- |
| Source participant discovery | 已有。`matchCollectiveInstances` |
| Source participant completeness | 已有。网格 rank 必须齐 |
| Lowering 保留 collective op | 已有。async 只包 task，sync 只内联和重排 |
| Lowered participant reconstruction | 缺失。fidelity 不重新推导 rank |
| Lowered participant completeness | 缺失。有 `s2c2.hb_d_edges` 时不对照网格 |
| Runtime participant correspondence | 不属于这次静态证明 |

两条边界一起冻结：

- `collective drops a participant` 在 `a9ef8a7` 的实现里不是精确的 participant-loss 诊断。它同时表示 anchor 丢失、结果 pack 丢失，以及无 anchor 时某个网格 rank 不齐。revalidation 设计把这句收成：collective 还在，但自己的结果 pack 不在。少一个 rank 用 `collective instance is missing a rank`。缺结果 pack 不先做 key 对齐，也不改记成 missing a rank。
- `checkLoweredShape` 只在没有 `s2c2.hb_d_edges` 时运行。它不能代替正常 lower 然后 fidelity 的验证。

## 现有实现

v0 collective 只有三个：`shard.all_reduce`、`shard.all_gather`、`shard.reduce_scatter`（`isV0Collective`）。`shard.all_to_all` 报 `all-to-all is v0.1`。`shard.send`、`recv`、`reduce`、`broadcast`、`gather`、`scatter`、`shift`、`update_halo`、`all_slice` 报 `collective is outside distributed semantics v0`。

| 角色 | 符号 | 位置 |
| --- | --- | --- |
| 源匹配 | `matchCollectiveInstances` | `lib/Analysis/ExecutionModel/CollectiveDependency.cpp` |
| 一个 rank 的贡献 | `CollectiveParticipant` | `include/s2c2/ExecutionModel/CollectiveDependency.h` |
| 一次调用 | `CollectiveInstance`，键是 mesh、callsite、rank | 同上 |
| 签名 | `signatureOf`：op 名、grid、`grid_axes`、reduction 或 gather/scatter axis、操作数和结果类型 | `CollectiveDependency.cpp` |
| rank | `ownerRank`：操作数 buffer 的 `stor.localize` rank，不是 collective 上的 rank 属性 | `RankContext.cpp` |
| mesh 大小 | `meshSizeOf`：`shard.grid` shape 的乘积。动态或空 shape 不算 mesh | 同上，以及 `CheckS2C2HbD.cpp`、`LowerS2C2HbD.cpp` |
| localize 组 | `checkLocalizeGroups` | `lib/Storage/IR/DistributionCoverage.cpp` |
| 源检查 | `CheckS2C2HbD::checkFunction` | `lib/Analysis/CheckS2C2HbD/CheckS2C2HbD.cpp` |
| lowering | `wrapCollective`、`flattenSchedules` | `lib/Analysis/CheckS2C2HbD/LowerS2C2HbD.cpp` |
| 记下的关系 | `assignAnchors`、`recordEdges`：`s2c2.hb_anchor`、`s2c2.hb_d_localizes`、`s2c2.hb_d_collectives`、`s2c2.hb_d_edges`。拟议的 `s2c2.hb_d_rank_order` 今天还没有 | 同上 |
| fidelity | 有 `s2c2.hb_d_edges` 时走 `checkRecorded`，末尾再走 `checkContribution`。没有该属性时只走 `checkLoweredShape`，今天不另调 `checkContribution` | 同上 |
| host witness | `runModule`：`MPI_Comm_size` 对比 `matchCollectiveInstances` | `tools/s2c2-dist-runtime/s2c2-dist-runtime.cpp` |

Lowering 不改 `grid`、`grid_axes`、`gather_axis`、`scatter_axis`。`mesh > 1` 且 collective 还不在 task 里时，async 用 `wrapCollective` 包一层 `sched.task`。sync 再把 task 内联回原 block。两种路径都不删除 collective op。

## 三个集合

\(P_{\mathrm{source}}(I)\)：网格 \(I\) 的 shape 乘积为 \(N\) 时，每个 membershipKey 要求 \(\{0,\ldots,N-1\}\)。这是完整性要求的 rank 集合，不是调用顺序。一个 participant 是 `(mesh, membershipKey, rank)`，并带同一签名、同一输入逻辑对象。结果逻辑对象在结果 pack 都在时必须一致；结果 pack 不在不把这个 rank 从集合里拿掉。这个集合不是 IR 属性，只在 `matchCollectiveInstances` 成功时存在。

\(P_{\mathrm{lowered}}\) 在 revalidation 设计里分成四件记录，与 `docs/design/post-lowering-participant-revalidation.md` 相同。`observedParticipants(membershipKey)` 是至少有一次贡献的 rank。participant completeness 只看它是否等于 \(P_{\mathrm{source}}\)。`observedContributions(membershipKey, rank)` 是该 rank 上实际看到的全部 collective，包括定不了序的；次数只用它的长度，无序贡献仍算一次。`orderedSequences` 只含 lowering 之前已定序的同 key 贡献，包括该 key 的第一次，只做重复调用消歧。它按记下的先后关系排列，不按 lowered IR 的 `func.walk` 次序追加。序列长短不同不是顺序对不齐；次数不同用 `observedContributions` 报 extra。`orderedRankStreams[grid][rank]` 保留 membershipKey 和 collective 身份，比较跨 key 的顺序，只用 lowering 之前的 rank-local 顺序证据。这份证据的载体是仅拟议的函数级元数据 `s2c2.hb_d_rank_order`。它按 grid 和 rank 分组，记下 lowering 之前 `buildRankOrder` 已证明的 anchor 对和偏序。边界不含整图 `HBGraph::reaches`、跨 rank collective 边、`s2c2.hb_d_edges`、文本 walk 和 `linearExtension` 平局。frontier 没有排出先后的两次调用保持不可比。写入在改写之前，sync flatten 和 async wrap 之后都要留到 fidelity，`stripRelation` 时清除。缺失且需要比序报 call order。损坏报 `collective instance rank-order evidence is invalid`。对里的 anchor 解不开报 `collective instance anchor does not resolve`。跨 key 流不等长时，不按下标截断，也不只比前缀。两边某个 key 的已定序次数相同，该 key 的第 i 次互相对应。次数不同时，证据唯一指出对应项就用这一项；没有唯一指出时，枚举同 key 候选对应，每一种候选下先后结论相同就采用这个共同结论，有的一致、有的相反则报 call order。对应调用先后相反报 call order。对应一致、只是某个 key 多出未对应贡献，报 extra。A、B 对 A、A、B 报 extra。A、B 对 B、A、B 时，对应后一个 B 报 extra，对应前一个 B 或定不出对应哪一个 B 报 call order。无 anchor 且缺少这道证据时，需要比序就报 call order，不得用文本顺序补上。顺序定不了，或两个 rank 的跨 key 先后相反，报 `collective instance call order does not match`，不得静默接受，也不得把该 rank 从 `observedParticipants` 删除。当时的 fidelity 实际检查的是记下的 anchor 还在，以及每个还在的 collective 自己的 rank 有结果 pack。它不把网格重新展开成 \(\{0,\ldots,N-1\}\)。

\(P_{\mathrm{runtime}}\)：只在跑 `s2c2-dist-runtime` 时存在，等于当时的 `MPI_Comm_size`。它对比的是手里这份 IR 的 participant 数，不是一份单独保存的源集合。没有 NCCL、HCCL、GPU 或 NPU 参与者。

要证明的等式是：对每个 membershipKey，`observedParticipants = P_source`。次数是 `size(observedContributions)`，不进入这个等式。调用顺序是否确定也不进入这个等式。anchor 是否解开同样不进入这个等式。\(P_{\mathrm{runtime}} = P_{\mathrm{source}}\) 不是这条证明。

## 现在能静态证明什么

源检查可以证明：每个 `(global, sharding)` 的 localize 组恰好覆盖 `0 .. mesh-1`，没有重复（`missing mesh rank`、`duplicate mesh rank`）。每个 mesh 上各 rank 的 collective 序列等长、签名和逻辑对象按调用顺序一致（`collective instance is missing a rank`、`collective instance call order does not match`、`collective instance mixes logical objects`）。`grid_axes` 必须非空，并且是网格每个轴的一个排列，否则报 `empty grid_axes is not a collective` 或 `rank is outside the mesh`。

Lowering 今天不删这些 op。fidelity 在有 `s2c2.hb_d_edges` 时走 `checkRecorded`：记下的 localize 和 collective id 必须还能找到，源图上的边在 async 用 `reaches`、在 sync 用 `textuallyBefore` 仍然成立。`checkContribution` 只要求每个还在的 collective 自己的 rank 有排在它后面的结果 pack。

因此，源检查通过之后再 lowering，现有实现会把当时存在的 participant op 留住。这不是 lowered IR 自己重新证明了网格完整性。

## 缺口

`CheckS2C2HbDFidelity` 看到 `s2c2.hb_d_edges` 就只用 `checkRecorded`。`checkLoweredShape` 才会按 `0 .. mesh-1` 要求每个 rank 都有 localize、同类型输入 pack、以及这个 collective 的结果 pack。正常的 lower 然后 fidelity 不会走它。

所以：源程序 mesh 为 2，但只有 rank 0 有 `shard.all_reduce`。`--check-s2c2-hb-d` 会报 `collective instance is missing a rank`。若跳过源检查，直接 lower 再 fidelity，rank 1 从未被记成 collective，`checkRecorded` 不会再找它。async 和 sync 都是这样。

另一个映射缺口：participant 的 rank 来自操作数 buffer 的 localize，签名里的 grid 来自 collective 自己的 `grid`。两者没有被要求是同一个 mesh。数值上的 rank 0 可以对上错误的网格。

`collective drops a participant` 在当时的实现里同时表示三件不同的事：fidelity 找不到记下的 anchor、某个还在的 collective 没有自己的结果 pack、以及无 anchor 时 `checkLoweredShape` 发现某个网格 rank 不齐。不能把这句诊断当成「源要求的 rank 丢失」的专用结论。无 anchor 路径的现状是：没有 `s2c2.hb_d_edges` 时 fidelity 走 `checkLoweredShape`，`hb-d-lower-invalid.mlir` 的 `@f07_dropped_rank` 今天报 `collective drops a participant`。设计上的 missing 句子还没有接到这条路径。revalidation 设计与第 5 节同一优先级：操作数不是本 rank 的 local tensor 用 `collective operand is not this rank's local tensor`；少一个有贡献的 rank 用 `collective instance is missing a rank`；真实缺贡献优先于 `missing mesh rank`；调用顺序不清或跨 key 对应调用不一致，不从这个集合删除，报 `collective instance call order does not match`；次数不同才用 `collective instance has an extra participant`，而且不得盖住调用顺序；collective 还在而结果 pack 不在，才用 `collective drops a participant`；结果 pack 都在但对象不一致，用 `collective instance result identity does not match`；`s2c2.hb_d_rank_order` 损坏用 `collective instance rank-order evidence is invalid`；anchor 解不开用 `collective instance anchor does not resolve`，不写成 missing a rank。`missing mesh rank` 只在情形甲独立成为首报：localize 组缺 rank，且这个组没有对应的 membershipKey，或者函数里没有 v0 collective。情形乙已有 membershipKey 且某个 rank 没有这次 key 的贡献，先报 missing a rank。

## 场景

| # | 场景 | 现有结果 | 对完整性的意义 |
| --- | --- | --- | --- |
| 1 | mesh 2 的 all-reduce，两个 rank 都在 | 源检查和 async/sync fidelity 通过 | \(P_{\mathrm{source}} = P_{\mathrm{lowered}} = \{0,1\}\) 在这条管道上成立 |
| 2 | all-gather，两个 rank，`gather_axis = 0` | `hb-d-fidelity-collectives.mlir` | 同上，且属性留在原 op 上 |
| 3 | reduce-scatter，两个 rank，`scatter_axis = 0` | 同文件 | 同上 |
| 4 | mesh size 1 | lowering 不包 task | 集合是 \(\{0\}\)，不是空集 |
| 5 | 两个 mesh 各一次完整 all-reduce | `hb-d-fidelity-multi.mlir`、`hb-d-spmd.mlir` | 集合按 mesh 分开 |
| 6 | 同一 mesh 上两次调用，两个 rank 顺序一致 | `matchCollectiveInstances` 收成两个 instance | 完整性是按 callsite，不是把两次并成一次 |
| 7 | rank 1 没有自己的 all-reduce，另一个对象的 rank 1 不能填上 | `hb-d-instance-invalid.mlir`，`collective instance is missing a rank` | 源检查能发现缺失 |
| 8 | localize 组缺一个 rank | `hb-d-invalid.mlir` `@f07`、`hb-d-spmd-invalid.mlir`，`missing mesh rank` | 这是 residency 组，不是 collective op 组。没有对应 membershipKey 或没有 v0 collective 时，这是情形甲，可独立报 `missing mesh rank`。已有 key 且该 rank 没有 collective 贡献时，是情形乙，先报 missing a rank |
| 9 | 同一组里 rank 重复 | `hb-d-spmd-invalid.mlir`，`duplicate mesh rank` | 源检查拒绝重复 |
| 10 | 只留下一个 collective，且 fidelity 不先 lowering | `hb-d-lower-invalid.mlir` `@f07_dropped_rank`，走 `checkLoweredShape` | 这是无 anchor 路径的现状：今天报 `collective drops a participant`，不是 `collective instance is missing a rank`。设计要求以后改走重建，才改用 missing 句子 |
| 11 | rank 1 的结果 pack 被拿掉，先 lower 再 fidelity | `hb-d-fidelity-collectives-invalid.mlir` | 证明的是结果 pack 还在，不是网格被重新展开 |
| 12 | 源里缺 rank 1 的 collective，跳过源检查，lower 后再 fidelity | 当前会通过 | 这是缺口。async 和 sync 一样 |

## 建议的静态规则，不在这次实现

1. Lowering 前用 `matchCollectiveInstances` 得到 \(P_{\mathrm{source}}\)。失败就停，不进入 fidelity。
2. Lowering 后对同一函数再跑一次匹配。`observedParticipants(membershipKey)` 是至少有一次 collective 贡献的 rank，participant completeness 只要求它等于 \(\{0,\ldots,N-1\}\)。签名和输入逻辑对象不变，`membershipKey` 不含 `resultLogicalObject`。`observedContributions` 记下该 rank 的每一次贡献，包括定不了序的；次数用这个长度，不用 `orderedSequences` 的长度。`orderedSequences` 只做同 key 重复调用消歧。`orderedRankStreams[grid][rank]` 做跨 key 顺序，只读拟议的 `s2c2.hb_d_rank_order`。这份元数据按 grid 和 rank 记下 lowering 之前已证明的 anchor 对。边界不含整图 `reaches`、跨 rank collective 边、`s2c2.hb_d_edges`、文本 walk 和线性扩展平局。跨 key 流不等长时不按下标截断。两边某个 key 的已定序次数相同，该 key 的第 i 次互相对应。次数不同时，证据唯一指出则用该项；否则枚举候选，结论相同则采用，结论不同则报 call order。不得默认取较长一侧的前几次，也不得只比混合流前缀。无 anchor 且缺少这道证据时，需要比序就报 call order。顺序定不了，或 rank 0 先 A 后 B 而 rank 1 先 B 后 A，都报 `collective instance call order does not match`，不得静默接受，也不得把该 rank 从 `observedParticipants` 删除。async 与 sync 用同一条集合检查。sync 的顺序证据必须在 lowering 之前记下。lowering 之后的 participant revalidation 不得重算 sync frontier。lowered IR 里的文本平局不得变成新的程序顺序或 happens-before 边。lowering 可以保留并校验已经记下的顺序证据，不能靠重新分析造出额外的顺序证据。async 的顺序仍不使用整图 `reaches`。
3. collective 的 `grid` 必须等于操作数 localize 的 mesh。这一条现在没有。
4. `P_runtime` 不参与 2。host MPI 只说明进程数和这份 IR 的匹配结果一致。

诊断与 `docs/design/post-lowering-participant-revalidation.md` 第 5 节使用同一优先级，只报第一条：操作数不是本 rank 的 local tensor，然后 mesh 符号不一致，然后 rank 越界，然后 missing，然后 localize 缺失（`missing mesh rank`），然后 `duplicate mesh rank`，然后调用顺序，然后 extra，然后结果 pack 缺失，然后结果身份不一致，然后 `collective instance rank-order evidence is invalid`，最后是 `collective instance anchor does not resolve`。不得先报 `duplicate mesh rank`、调用顺序或 extra，从而盖住操作数、mesh 符号、rank 越界或 missing。调用顺序先于 extra。调用顺序无法确定，不得变成假的 missing 或假的 extra。真实缺贡献优先于 `missing mesh rank`。

- 操作数不是该 rank 的 `stor.unpack`，或 `ownerRank` 读不出：`collective operand is not this rank's local tensor`。这个 collective 不进入 `observedParticipants`。
- `observedParticipants` 里没有某个 rank，因为该 rank 的 `observedContributions` 为空：`collective instance is missing a rank`。这个键只有签名和输入逻辑对象，不包含结果 pack，也不包含程序顺序。
- 同 key 定不了序，或 `orderedRankStreams` 跨 key 对应调用的 key 不同或先后相反，或两个 key 之间没有 lowering 之前的 rank-local 顺序证据：`collective instance call order does not match`。不得静默接受。该 rank 仍留在 `observedParticipants`，该 collective 仍留在 `observedContributions` 并计一次。场景 A：rank 0 同一 key 两次无序，rank 1 两次有序。两边都是两次 observed，`observedParticipants` 是 `{0,1}`。报 call order，不得报 missing 或 extra。场景 B：某 rank 真没有贡献。报 missing a rank。场景 C：每个 rank 都有贡献，但一个 rank 的 `observedContributions` 多一次。按实际次数报 extra。若同时还有调用顺序不清，先报 call order。跨 key 例：rank 0 先 A 后 B，rank 1 先 B 后 A，各 key 内部仍可对齐，仍报 call order。跨 key 流不等长，不按下标截断：rank 0 为 A 然后 B、rank 1 为 A、A、B，对应调用先后一致，报 extra。rank 1 为 B、A、B 时，对应后一个 B 且先后一致报 extra，对应前一个 B 且先后相反报 call order，定不出对应哪一个 B 也报 call order。两边等长且为 A、B 对 B、A，报 call order。无 anchor 且同一 rank 同一 key 两次、又没有 `s2c2.hb_d_rank_order`：报 call order。
- collective 还在、自己的结果 pack 不在：`collective drops a participant`。缺结果 pack 不得先被要求完成 key 对齐才允许报这句，也不得改记成 missing a rank，也不得把该 rank 移出 `observedParticipants`。结果 pack 都在但对象不一致：`collective instance result identity does not match`。某个 rank 没有 collective 时，仍然先报 missing a rank。
- 记下的 collective anchor 解不开、重复，或不是双射：`collective instance anchor does not resolve`。`s2c2.hb_d_rank_order` 里的 anchor 对解不开，也用这一句，不得改记成 call order。每个 rank 仍有贡献时也用这一句。解不开不证明该 rank 没有贡献。完整性、调用顺序、anchor fidelity 是三件分开的证明。
- `s2c2.hb_d_rank_order` 在但损坏：`collective instance rank-order evidence is invalid`。损坏不得改记成 call order。缺失且需要比序仍用 call order。
- localize 缺失或重复：沿用 `missing mesh rank`、`duplicate mesh rank`。情形甲：localize 组缺 rank，且这个组没有对应的 membershipKey，或者函数里没有 v0 collective。没有更高优先级故障时，报 `missing mesh rank`。情形乙：已有 membershipKey，某个 rank 没有这次 key 的 collective 贡献。先报 `collective instance is missing a rank`，即使 localize 也缺。
- 网格和 localize mesh 不一致：`collective mesh does not match localize mesh`

IR 不缺网格和 collective op。缺口是 lowering 之后没有强制再匹配，不是缺一种新类型。拟议的 `s2c2.hb_d_rank_order` 只保存 lowering 前的 rank-local 顺序证据，不保存 participant 集合。只有以后的 pass 会改写 `shard.grid` 时，才需要在 lowering 前把预期 rank 集合单独记成属性。

## 不声称的事

- 不声称 fidelity 单独证明了 participant 完整。
- 不声称 `reachesOnRank` 或 host OpenMPI 参与了这个证明。
- 不声称非 0 的 gather/scatter axis、多轴 grid 的设备行为已被证明。axis 只留在 op 上，签名能比较两个 rank 是否一致。
- 不声称 \(P_{\mathrm{runtime}} = P_{\mathrm{source}}\)。
- 不打开 `next_cut`，不把这项算进 `a9ef8a7` 的未完成工作。它是下一阶段的设计缺口。
