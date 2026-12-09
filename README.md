# harness-maze

简体中文 | [繁體中文](README.zh-TW.md) | [English](README.en.md) | [日本語](README.ja.md)

书《Harness 工程：Codex 智能游戏开发入门》（xr-know-022）配套仓——合法幽灵竞速迷宫（React + TypeScript H5）。

```bash
npm install --registry=https://registry.npmmirror.com
npm run build    # tsc strict + vite 构建门
npm test         # vitest 断言门
```

工程纪律见 [CLAUDE.md](CLAUDE.md)。

## 配套书籍及章节映射

> 同一案例仓后续接入其他书籍时，在此节下新增书籍小节。

### 书一《Harness 工程：Codex 智能游戏开发入门》

- 书稿定位：xr-know-022，第 9、16 章正文代码块挂本仓 `source=` 锚点
- 配套版本：`v0.1.2-20261120`（registry 冻结 tag，代码以此为准）

| 章 | 章题 | 对应源文件 |
| :--- | :--- | :--- |
| 9 | 迷宫探险 | `src/lib/map.ts` + `src/lib/engine.ts` + `src/lib/walk.ts` + `src/lib/storage.ts` + `src/lib/ghosts.ts` + `src/App.tsx` + `src/ui/PackSelect.tsx` + `src/ui/MazeSelect.tsx` + `src/ui/BoardView.tsx` + `src/ui/Hud.tsx` + `src/ui/TouchPad.tsx` + `src/ui/FinishPanel.tsx` + `src/ui/GhostPanel.tsx` |
| 16 | 程序化关卡生成 | `src/lib/generator.ts` + `src/lib/map.ts` |

