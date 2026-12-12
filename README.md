# harness-maze

English | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

Companion repo for the book *Harness Engineering: Getting Started with Codex AI Game Development* (xr-know-022) — a racing maze with rule-compliant ghosts (React + TypeScript H5).

```bash
npm install --registry=https://registry.npmmirror.com
npm run build    # tsc strict + vite 构建门
npm test         # vitest 断言门
```

See [CLAUDE.md](CLAUDE.md) for engineering discipline.

## Companion Books and Chapter Mapping

> When this case repo is later adopted by other books, add a new book subsection under this section.

### Book 1: *Harness Engineering: Getting Started with Codex AI Game Development*

- Book: xr-know-022; code blocks in the body text of chapters 9 and 16 carry `source=` anchors bound to this repo
- Companion version: `v0.1.2-20261120` (frozen tag in the registry; the code follows this tag)

| Ch | Chapter title | Source files |
| :--- | :--- | :--- |
| 9 | Maze exploration | `src/lib/map.ts` + `src/lib/engine.ts` + `src/lib/walk.ts` + `src/lib/storage.ts` + `src/lib/ghosts.ts` + `src/App.tsx` + `src/ui/PackSelect.tsx` + `src/ui/MazeSelect.tsx` + `src/ui/BoardView.tsx` + `src/ui/Hud.tsx` + `src/ui/TouchPad.tsx` + `src/ui/FinishPanel.tsx` + `src/ui/GhostPanel.tsx` |
| 16 | Procedural level generation | `src/lib/generator.ts` + `src/lib/map.ts` |
