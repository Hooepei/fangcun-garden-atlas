# 方寸造园 · 源码与投影备份

这是私有备份，不是网站的部署仓库。当前公开网站仍运行 [v8.6](https://fangcun-garden-atlas.naturalbride4.chatgpt.site/)。

## 下载

[v8](./fangcun-garden-atlas-v8.zip) · [v8.1](./fangcun-garden-atlas-v8.1.zip) · [v8.2](./fangcun-garden-atlas-v8.2.zip) · [v8.3](./fangcun-garden-atlas-v8.3.zip) · [v8.4](./fangcun-garden-atlas-v8.4.zip) · [v8.5](./fangcun-garden-atlas-v8.5.zip) · [v8.6](./fangcun-garden-atlas-v8.6.zip) · [v17](./fangcun-garden-atlas-v17.zip) · [v18.1](./fangcun-garden-atlas-v18.1.zip) · [v18.2](./fangcun-garden-atlas-v18.2.zip) · [v18.3](./fangcun-garden-atlas-v18.3.zip) · [v18.4](./fangcun-garden-atlas-v18.4.zip) · [v19](./fangcun-garden-atlas-v19.zip) · [v20](./fangcun-garden-atlas-v20.zip)

每个 ZIP 都包含该代源码及 Litematica 投影。解压后在 `dist/projections/` 找 `.litematic`。v8.6 共 115 个投影文件。

## 在本地恢复 Git 版本

下载 [Git 历史包](./fangcun-garden-atlas-history.bundle)，它包含 14 个快照标签和历史归档分支。GitHub 上的 `main` 只存放备份文件，不等于历史包内的源码分支。

```bash
git clone fangcun-garden-atlas-history.bundle fangcun-garden-atlas-source
cd fangcun-garden-atlas-source
git tag -l
git switch --detach v8.6
```

[版本清单](./versions.json) 列有每代来源、投影数量和 ZIP 的 SHA-256。备份未包含游戏 JAR、原版资源、烘焙材质场景或预览图；不能直接还原线上纹理效果。原始站点未改动。
