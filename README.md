# 方寸造园 · v8.6

Minecraft Java 26.3 建筑组件图鉴。线上版本为 [v8.6](https://fangcun-garden-atlas.naturalbride4.chatgpt.site/)；历史版本是独立源码快照，不用于覆盖网站。

- `dist/index.html` 和 `dist/assets/`：前端源文件。
- `tools/`：原源码中的构建与检查工具（不同版本各有差异）。
- `dist/projections/`：原创建筑的 Litematica 投影。
- 源版本标识：`fa124e06aba97d626b5eb9c4128911cd0007fae5`。

在项目根目录运行 `python -m http.server 8080 --directory dist`，浏览器打开 http://localhost:8080/。此备份不包含 Minecraft JAR、原版资源、烘焙材质场景和预览图，因此静态页面的图片、纹理 3D 等无法直接完整重现。恢复时使用自己合法安装的 Minecraft Java 26.3 客户端资源及相应 `tools/` 脚本；旧版不保证可用同一命令重建。投影文件可独立下载，不需要网页材质。

`main` 跟进 v8 系列；v17–v20 使用各自的归档分支和版本标签。不含私密红石工程或站点配置。
