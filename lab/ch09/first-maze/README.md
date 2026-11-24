# ch9 闭环工程（first-maze）

书 xr-know-022 第 9 章《迷宫探险》的实测工程：读者亲手跑通 地图规约→生成→断言→证据 全闭环。被测对象 = 地图规约 `src/lib/map.ts` + 走线认证 `src/lib/walk.ts` + 幽灵存档 `src/lib/ghosts.ts` + 种子化生成器 `src/lib/generator.ts`（纯逻辑四模块；给定基建件 `src/lib/storage.ts` 与 `data/levels/level_001.json` 冻结只读；版本以本仓 `version-lock.json` 为唯一口径，仓侧冻结 tag `v0.1.2-20261120`）。

## 目录

```
first-maze/
├── README.md                    本文件
├── run_closedloop.py            闭环生成轮 runner（沿第 8/7/6 章同一条链，语义零新增）
├── spec/rule-contract.md        规则契约（地图规约八枚举+走线短路+存档双闸+生成器自证；生成与断言共同引用）
├── spec/AGENTS.round.md         生成轮 AGENTS.md 模板（五节骨架与第 5-8 章一致）
├── judge/map.test.ts            判定件一 = 地图规约边界断言集 16 例（冻结 tag 逐字拷贝，不得修改）
├── judge/walk.test.ts           判定件二 = 走线认证边界断言集 13 例（同上）
├── judge/ghosts.test.ts         判定件三 = 存档校验边界断言集 19 例（同上）
├── judge/generator.test.ts      判定件四 = 生成器边界断言集 11 例（同上）
├── judge/level_001.json         判定数据件（判定件一导入的规约样例，冻结 tag 逐字）
├── fixture/lib/                 手写达标实现（= 冻结 tag 逐字拷贝，判绿自测专用，不冒充 codex 生成物）
├── template-min/lib/map.ts      判红自测模板（可构建；带注释改坏点=unsolvable 通路检查移除）
├── template-min/lib/walk.ts     判红自测模板（可构建；带注释改坏点=走线踩墙检查移除）
├── template-min/lib/ghosts.ts + generator.ts  冻结 tag 逐字拷贝（判红向只坏 map.ts+walk.ts，隔离变量）
├── impl/                        被测模块运行槽位（生成轮产出落这里）
├── evidence/                    生成轮回执（run-rN.json）
└── _work/selftest/              判红绿两向自测回执 + 仓根清障句验证证据
```

## judge 冻结契约

`judge/` 四件 + 判定数据件是冻结 tag `v0.1.2-20261120` 的 `src/lib/{map,walk,ghosts,generator}.test.ts` 与 `data/levels/level_001.json` **逐字拷贝**，实验冻结件，被测方不得修改。生成轮工作目录把它们拷到 `src/lib/` 与 `data/levels/` 同名位，相对导入 `./map`/`./walk`/`./ghosts`/`./generator`/`./storage` 与 `../../data/levels/level_001.json` 即指向轮实现位与给定件。

## 三级判定映射（ch9 与 ch8 的判定差异仅判定的范围，口径同源）

三级与第 8 章同口径，判定件从两件扩为四件（59 例）：

1. ①构建/渲染：`npm run build` 通过 且 断言套件可收集（无 collection error）
2. ②接口/结构：断言套件可收集（模块导入与导出面成立——缺导出会在收集期红）
3. ③行为断言：59 条用例全绿；轮次通过 = ③全绿

classify 口径与第 6/7/8 章同源：③全绿=通过；收集失败=②接口/结构不匹配；构建失败=①；其余=③未全绿。

## 清单9-7 回归跑法（src 范围）

本章工程开在仓的 lab/ch09/ 下：仓根裸跑测试器不加范围限定会把 lab/ 过程件扫进来（收集期失败假象，用例本身无一红）。回归一律以 src 范围为准：`npx vitest run src`（或单件 `npx vitest run src/lib/walk.test.ts`）；构建检查 `npm run build`。

## 先红后绿两向自测（dry-run，零 codex，回执在 _work/selftest/）

```
# 判红向：template-min（unsolvable 卡+走线踩墙卡被移除的判红模板）入槽 → build 过、按条款逐条转红
python run_closedloop.py -n 1 --dry-run
# 判绿向：fixture（冻结达标实现）入槽 → build 过、59/59 全绿
# （绿向由 _work/selftest/ 内自测脚本组装独立轮目录实测，不走 runner 起点模板位）
```
