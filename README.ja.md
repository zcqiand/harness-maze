# harness-maze

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語

書籍『Harnessエンジニアリング：Codex AIゲーム開発入門』（xr-know-022）の連動リポジトリ——ルール遵守のゴーストと競走する迷路ゲーム（React + TypeScript H5）です。

```bash
npm install --registry=https://registry.npmmirror.com
npm run build    # tsc strict + vite 构建门
npm test         # vitest 断言门
```

エンジニアリング規律は [CLAUDE.md](CLAUDE.md) を参照してください。

## 連動書籍と章対応マップ

> 同一ケースリポジトリを今後他の書籍でも利用する場合は、この節の下に書籍小節を追加してください。

### 書籍1『Harnessエンジニアリング：Codex AIゲーム開発入門』

- 書籍位置づけ：xr-know-022。第9・16章の本文コードブロックに本リポジトリの `source=` アンカーを付けています
- 対応バージョン：`v0.1.2-20261120`（registry凍結タグ。コードはこのタグを基準とします）

| 章 | 章題 | 対応ソースファイル |
| :--- | :--- | :--- |
| 9 | 迷宮探検 | `src/lib/map.ts` + `src/lib/engine.ts` + `src/lib/walk.ts` + `src/lib/storage.ts` + `src/lib/ghosts.ts` + `src/App.tsx` + `src/ui/PackSelect.tsx` + `src/ui/MazeSelect.tsx` + `src/ui/BoardView.tsx` + `src/ui/Hud.tsx` + `src/ui/TouchPad.tsx` + `src/ui/FinishPanel.tsx` + `src/ui/GhostPanel.tsx` |
| 16 | 手続き的ステージ生成 | `src/lib/generator.ts` + `src/lib/map.ts` |
