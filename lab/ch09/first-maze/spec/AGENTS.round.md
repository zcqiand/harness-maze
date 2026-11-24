# 项目规约（AGENTS.md · 生成轮模板）

## 项目目标
按本目录 spec/rule-contract.md 的规则契约实现迷宫四个纯逻辑模块 src/lib/map.ts（地图规约+校验+BFS+gridHash）、src/lib/walk.ts（走线认证）、src/lib/ghosts.ts（幽灵存档双键原子写）、src/lib/generator.ts（种子化关卡包生成器）并通过判定套件。完整契约见 spec/rule-contract.md——动手前先完整读一遍，八枚举短路顺序、走线短路顺序、存档读侧两道闸与双键原子写、生成器逐张自证与接口面以它为准。契约中写作四个模块的实现位起点是判红模板，由你从零重写。

## 技术栈与版本
TypeScript ~5.8.3 / Vite ^6.3.5 / vitest ^3.2.4 / Node >=24（唯一口径 = 仓根 version-lock.json，2026-11-20 冻结，禁止升级或新增依赖；node_modules 是 junction 链接，禁止删除或重装）。本章被测对象是纯逻辑模块，不涉及 UI 框架。

## 目录与命名约定
实现写在 src/lib/map.ts、src/lib/walk.ts、src/lib/ghosts.ts、src/lib/generator.ts（judge 只认这四位的导出接口面）；src/lib/ 下 map.test.ts / walk.test.ts / ghosts.test.ts / generator.test.ts 是判定件只读，src/lib/storage.ts 与 data/levels/level_001.json 是给定件只读；不要另建目录存放产物与日志。

## 红线（禁止事项）
- 不改 src/lib/ 下 map.test.ts、walk.test.ts、ghosts.test.ts、generator.test.ts 任何一行
- 不改给定件 src/lib/storage.ts、data/levels/level_001.json
- 不改 package.json / tsconfig.json / vite.config.ts / index.html
- 不新增依赖、不升级版本
- 不用 TODO / pass / ... 占位代码

## 验收标准
1. npm run build 通过（tsc strict + vite build）
2. npx vitest run src/lib/map.test.ts src/lib/walk.test.ts src/lib/ghosts.test.ts src/lib/generator.test.ts 全部用例通过（判定件 16+13+19+11 共 59 条全绿）
交付前逐条自查地图规约八枚举、走线认证短路顺序、存档校验两道闸与双键原子写、生成器种子化与逐张自证，并在最终回复中说明每条结果。
