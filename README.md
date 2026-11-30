# trip-template

摄影旅行路书模板：一个仓库一趟旅行，发布为独立的 GitHub Pages 站点。基于它创建新旅行：

```sh
gh repo create <name> --template real-jacket/trip-template --public --clone
```

- `site/`：发布内容（`index.html`、`trip.json`、`cover.webp`、`vendor/map/`、`map/`），Pages 原样发布
- `map.json`、`scripts/`：地图数据制作（`pnpm map:build`）与本地预览（`pnpm preview`）
- `tests/`：零依赖检查（`pnpm check`）
- `docs/`：[文档索引](docs/README.md)，流程见 [制作一份旅行路书](docs/add-a-trip.md)
- `skills/travel-journal/`：给 Claude Code / Codex 用的技能；协作约定见 `AGENTS.md`

旅行首页（`travel-journal`）读取各旅行站点的 `trip.json`；上线后向它提 PR，把站点网址加入其 `trips.json`。模板仓库自身不部署。
