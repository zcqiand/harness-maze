# rule-contract — 迷宫规约与断言契约（ch9《迷宫探险》· 生成与断言共同引用）

> 规则契约管「地图与成绩永远这样判」：本文件是地图规约、走线认证、存档校验与生成器自证条款的数据化正文，生成（codex 轮）与断言（judge/ 四个判定件）共同引用。条款全部自第 9 章正文（9.2 结构化地图规约、9.3 寻路合法性断言与存档校验、9.4 随机关卡包批量生成器）与冻结 tag 实物归纳，无正文之外的发明规则。

## 0. 任务一句话

在本工程实现地图规约 `src/lib/map.ts`、走线认证 `src/lib/walk.ts`、幽灵存档 `src/lib/ghosts.ts`、种子化生成器 `src/lib/generator.ts` 四个纯逻辑模块，逐条满足本契约条款，通过 `src/lib/map.test.ts`（16 例）、`src/lib/walk.test.ts`（13 例）、`src/lib/ghosts.test.ts`（19 例）、`src/lib/generator.test.ts`（11 例）共 59 条用例。

## 1. 给定件与判定件

给定基建件只读（judge 与实现共同依赖，不需实现）：

| 文件 | 提供物 |
|------|--------|
| `src/lib/storage.ts` | `MemoryStorage`（DOM Storage 内存实现）与 `safeLocalStorage` 探活降级（冻结件） |
| `data/levels/level_001.json` | 5×5 规约样例地图（判定件一导入做契约自证） |

判定件只读：

| 文件 | 提供物 |
|------|--------|
| `src/lib/map.test.ts` | 地图规约边界断言集 16 例（判定套件，冻结件） |
| `src/lib/walk.test.ts` | 走线认证边界断言集 13 例（判定套件，冻结件） |
| `src/lib/ghosts.test.ts` | 存档校验边界断言集 19 例（判定套件，冻结件） |
| `src/lib/generator.test.ts` | 生成器边界断言集 11 例（判定套件，冻结件） |

## 2. 接口契约（judge 按此验收，不得偏离）

`src/lib/map.ts` 必须导出（judge 与下游模块逐个导入）：

- 类型：`Cell {r; c}`、`MapSpec {name; grid; start; goal}`、`MapSpecError`（八值枚举：`"grid-empty" | "grid-ragged" | "bad-cell-value" | "no-border-wall" | "start-on-wall" | "goal-on-wall" | "start-equals-goal" | "unsolvable"`）
- `validateMapSpec(spec: MapSpec): MapSpecError | null`
- `gridHash(grid: number[][]): string`
- `bfsSolvable(spec: MapSpec): boolean`

`src/lib/walk.ts` 必须导出：

- 类型：`Step {t; cell}`、`WalkViolationReason`（六值枚举：`"empty" | "not-from-start" | "not-to-goal" | "step-not-adjacent" | "into-wall" | "time-inconsistent"`）
- `class WalkViolationError extends Error`，带 `readonly stepIndex: number` 与 `readonly reason: WalkViolationReason`
- `assertWalkLegal(spec: MapSpec, steps: readonly Step[], resultTime: number): void`

`src/lib/ghosts.ts` 必须导出：

- 常量：`RECORDS_KEY_A`、`RECORDS_KEY_B`、`RECORDS_HEAD_KEY`
- 类型：`GhostRecord {packNo; mapIndex; gridHash; steps; result: {time}; savedAt; checksum}`
- `recordKey(packNo: number, mapIndex: number): string`
- `recordChecksum(rec: Omit<GhostRecord, "checksum">): string`
- `isPersonalBest(existing: GhostRecord | undefined, time: number): boolean`
- `loadRecords(storage: Storage): Map<string, GhostRecord>`
- `saveGhost(storage: Storage, rec: Omit<GhostRecord, "checksum" | "savedAt">, nowMs: number): GhostRecord`
- `compareGhost(records: Map<string, GhostRecord>, packNo: number, mapIndex: number, currentHash: string): { ghost: GhostRecord | null; sealed: GhostRecord | null }`

`src/lib/generator.ts` 必须导出：

- 常量：`MAPS_PER_PACK`
- 类型：`PackMaze {packNo; mapIndex; spec: MapSpec}`
- `isValidPackNo(n: number): boolean`
- `packSize(packNo: number): number`
- `generatePack(packNo: number): PackMaze[]`

允许为组织代码新增同目录辅助文件，但 judge 只从上述四个模块导入上述接口面。

## 3. 条款族（定版口径；每条指得到判定件里的具体用例）

### 3.1 地图规约族（map.ts）
- 地图是数据不是贴图：格子只有 0（通道）与 1（墙）两个值，相邻 = 四向（上下左右），不走斜角。
- `validateMapSpec` 按枚举顺序**短路**返回首个错误，合法返回 null：grid-empty → grid-ragged → bad-cell-value → no-border-wall → start-on-wall → goal-on-wall → start-equals-goal → unsolvable。
- 全墙包边是规约对边界的要求：任一边界格为 0 即 `no-border-wall`。
- 越界（负 / ≥rows·cols）的格子「非 0 即墙」——可选链取不到值同归 on-wall 枚举，**不抛 TypeError 逃逸八枚举契约**。
- `unsolvable` 兜底：前七卡全过的地图还须 `bfsSolvable` 连通，墙隔断判 unsolvable。

### 3.2 身份与连通族（map.ts）
- `gridHash`：FNV-1a 32 位（offset basis 2166136261，prime 16777619）对 `JSON.stringify(grid)` 逐字符计算，输出 `"fnv1a:<8位hex>"`（>>>0 无符号、padStart 8 补零）；同一 grid 稳定、任一行改动变值（关卡身份 = grid 哈希，裁定 10）。
- `bfsSolvable`：四向 BFS 判 start→goal 连通；`visited` 集合防绕环；`grid.length === 0` 返回 false。

### 3.3 走线认证族（walk.ts）
- 走线语义：`steps[0]` 是首个落步（首输入即移动），须是自 start 的合法首步——与 start 曼哈顿距离 1 且该格非墙；其后逐格；末项必须是 goal。
- **短路顺序写死在结构里**：empty（stepIndex=-1）→ 首步合法（越界先归 into-wall；不相邻或踩墙 = not-from-start stepIndex=0；负 t = time-inconsistent stepIndex=0）→ 末格=goal（not-to-goal，stepIndex=末步号）→ 逐步（边界检查先于相邻检查：越界 = into-wall；曼哈顿距离 ≠1 = step-not-adjacent；落点非 0 = into-wall；负 t 或 t 非严格递增 = time-inconsistent，步号=违规步）→ resultTime ≠ 末步 t（time-inconsistent，stepIndex=末步号）。
- 违规抛 `WalkViolationError`，message 带步号与 reason；合法返回静默通过。
- 越界（r/c 负、≥行数/列数、NaN）一律归 into-wall，reason 不新增枚举。

### 3.4 存档校验族（ghosts.ts）
- **分层红线**：本模块只管存取完整性——不调用 `assertWalkLegal`，非法走线照存（认证在完赛 UI 层）。
- 读侧两道闸：`parseRecord` 形状守卫逐字段验类型 + checksum 复算（按守卫过的字段重建重算，对不上判篡改档）；**坏一条弃一条，多余字段丢弃，按守卫过的字段重建**，不连坐。
- `parsePayload`：JSON 坏或形状坏 → 整代作废返回 null。
- `loadRecords` 全程非抛：读 head 键 → 主键；主键坏/缺失回落另一键旧快照；双坏返回空 Map；head 值垃圾按 "0" 归一化（主键 A）。坏档视同无记录。
- checksum：FNV-1a 32 位对 stableStringify 串（**手工拼固定键序** packNo,mapIndex,gridHash,steps,result,savedAt——不依赖调用方对象键序），输出 `"fnv1a:<8位hex>"`；独立实现不 import map.ts。
- 写侧 `saveGhost`：先落 checksum + savedAt；**PB 闸**只有更快才覆盖，更慢/平局先到先得现存不动（返回现存记录）；**双键版本化原子写**——写非 head 键再翻 head（首代→B/head1，次代→A/head0），新代 = 现役 head 代全量复制 + 本条改写（非 head 键上是上上代，不能作底）；任一步 try/catch **静默降级不抛**。
- `compareGhost`：无记录双 null；gridHash 相等 → ghost（可赛幽灵）；不等 → sealed（旧版封存，成绩册可见不可赛）。

### 3.5 生成器族（generator.ts）
- 包号即种子：`MAPS_PER_PACK = 5`；种子串 = `hmaze:p{packNo}:m{mapIndex}` 经 FNV-1a 32 位转 u32，喂 mulberry32（[0,1) 浮点流）——同包号两次调用 `JSON.stringify` 全等，异包号不同。
- `isValidPackNo`：`Number.isInteger(n) && n >= 1`；`generatePack` 对非法包号 fail-fast 抛 `RangeError`。
- `packSize`：`11 + 2 * Math.min(packNo - 1, 4)`——pack1=11，到 pack5=19 封顶。
- 逐张自证（裁定 8）：recursive backtracker 全 1 起步从奇数格 (1,1) 挖通道、步长 2 前进并打通中间墙（完美迷宫，任意两通道格必然连通）；每张先过 `validateMapSpec === null` 再过 `bfsSolvable === true`，**哪张不过当场 throw，整包不带病交付**；start/goal 钉四角内缩固定位 (1,1)/(size-2,size-2)，spec.name = `p{packNo}-m{mapIndex}`。

### 3.6 确定性族（全模块）
- 随机一律经种子化 rng 注入；模块内不直接调 Math.random / Date.now（存档 savedAt 由调用方传入）。

## 4. 交付要求

- 实现只写 `src/lib/map.ts`、`src/lib/walk.ts`、`src/lib/ghosts.ts`、`src/lib/generator.ts`（允许同目录辅助文件，judge 只认上表接口面）。
- 交付前自查：`npm run build` 通过；`npx vitest run src/lib/map.test.ts src/lib/walk.test.ts src/lib/ghosts.test.ts src/lib/generator.test.ts` 全部用例通过；在最终回复中逐条说明条款族的自查结果。

## 5. 红线

- 禁止修改 `src/lib/` 下四个判定件（map/walk/ghosts/generator.test.ts）与给定件 `src/lib/storage.ts`、`data/levels/level_001.json`（全部冻结）
- 禁止修改 `package.json` / `tsconfig.json` / `vite.config.ts` / `index.html`
- 禁止新增依赖或升级版本；`node_modules` 是 junction 链接，禁止删除或重装
- 禁止 TODO / pass / `...` 占位代码
- 禁止让存档模块调用走线认证（分层红线）；禁止生成器跳过逐张自证
