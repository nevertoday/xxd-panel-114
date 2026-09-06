# Panel 114 runtime adapter

规范中文原始提示词位于 `references/original-prompt/zh-CN.md`。本适配器只记录交付变量，绝不替代原始审美指令。

- 模式：`top-bottom`、`left-right`、`design-only`、`wallpaper-pack`
- 对比模式严格 50:50：`top-bottom` 保留原图在上，`left-right` 保留原图在左。
- 文字：`prompt`、`exact` 或 `none`；必须明确目标语言或地区。
- 尺寸：`auto`、`source`、常用比例、自定义比例或准确像素。
- 输入：单张图片或相互隔离的目录批处理。
