# sprites — 社区工具图标整图

`community-1.png` / `community-2.png` / `community-3.png` 每张最多 20 个图标，按 `plugins-index.json` 中 `tools` 的顺序排列。

- 画布：480×384，透明底
- 网格：5 列 × 4 行，每格 96×96，图标等比缩放居中放在 88×88 的可见区域内
- 映射：每份 `plugin.json` 的 `iconSheet` / `iconCell` 指明该工具落在哪张图、第几格（`iconCell` 从 0 开始，行优先）
- 新增工具可以不写这两个字段，客户端会自动回退到单个 `icon` 文件

改图标后需要重新生成整图，并同步更新对应 `plugin.json` 的 `iconSheet` / `iconCell`。