# harness-maze

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [日本語](README.ja.md)

書《Harness 工程：Codex 智慧遊戲開發入門》（xr-know-022）配套倉——合法幽靈競速迷宮（React + TypeScript H5）。

```bash
npm install --registry=https://registry.npmmirror.com
npm run build    # tsc strict + vite 构建门
npm test         # vitest 断言门
```

工程紀律見 [CLAUDE.md](CLAUDE.md)。

## 配套書籍及章節對映

> 同一案例倉後續接入其他書籍時，在此節下新增書籍小節。

### 書一《Harness 工程：Codex 智慧遊戲開發入門》

- 書稿定位：xr-know-022，第 9、16 章正文程式碼塊掛本倉 `source=` 錨點
- 配套版本：`v0.1.2-20261120`（registry 凍結 tag，程式碼以此為準）

| 章 | 章題 | 對應原始檔 |
| :--- | :--- | :--- |
| 9 | 迷宮探險 | `src/lib/map.ts` + `src/lib/engine.ts` + `src/lib/walk.ts` + `src/lib/storage.ts` + `src/lib/ghosts.ts` + `src/App.tsx` + `src/ui/PackSelect.tsx` + `src/ui/MazeSelect.tsx` + `src/ui/BoardView.tsx` + `src/ui/Hud.tsx` + `src/ui/TouchPad.tsx` + `src/ui/FinishPanel.tsx` + `src/ui/GhostPanel.tsx` |
| 16 | 程式化關卡生成 | `src/lib/generator.ts` + `src/lib/map.ts` |

