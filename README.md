# 方寸造园 · 源码与投影备份

## v8.12 · 冬星圣诞城堡

[打开冬星城堡 3D](https://hooepei.github.io/fangcun-garden-atlas/?v=8.12#christmas/build/christmas-winterstar) · [下载投影](https://hooepei.github.io/fangcun-garden-atlas/projections/christmas-winterstar.litematic) · [施工定位图](https://hooepei.github.io/fangcun-garden-atlas/assets/models/christmas-winterstar-blueprint.svg) · [源码与投影备份](./fangcun-garden-atlas-v8.12.zip)

圣诞栏新增冬星城堡，原雪铃堡保留。宽 99 格、高 108 格、深 87 格，共 90,323 个非空气方块、82 种材料。打开详情后点「点亮雪夜」可在同一视角切换日景与灯光。图集收录全堡剖视、礼堂、金钟层和双层定位图。

## v8.11 · 樱缎城堡与翠冠城堡

[Hello Kitty · 樱缎城堡 3D](https://hooepei.github.io/fangcun-garden-atlas/?v=8.11#kitty/build/kitty-ribbon-palace) · [中世纪 · 赤旌翠冠城堡 3D](https://hooepei.github.io/fangcun-garden-atlas/?v=8.11#medieval/build/medieval-verdigris-crown) · [源码与投影备份](./fangcun-garden-atlas-v8.11.zip)

樱缎城堡有七座粉色尖塔、白猫浮雕和心形水庭，宽 77 格、高 73 格、深 66 格。沿主殿双折梯可以登上二层寝宫。翠冠城堡以双塔门楼和铜顶钟楼为中心，宽 79 格、高 71 格、深 71 格。

两座建筑均适用 Java 26.3。详情页提供立体预览、室内剖视图、施工定位图与单体投影。此版备份包含两座新增城堡的预览和场景，完整站点沿用 Pages 分支的历史资源。Hello Kitty 主题建筑为非官方同人设计。

## v8.10 · 圣诞雪铃堡

[原站城堡 3D](https://fangcun-garden-atlas.naturalbride4.chatgpt.site/#christmas/build/christmas-snowbell-castle) · [GitHub Pages](https://hooepei.github.io/fangcun-garden-atlas/?v=8.10#christmas/build/christmas-snowbell-castle) · [源码与投影备份](./fangcun-garden-atlas-v8.10.zip)

五座覆雪铜顶塔楼、彩窗礼堂、工坊与双层图纸。Java 26.3，81 × 46 × 73 格。

## v8.9 · 七套旧图翻新与现代建筑扩充

[源码、投影和七张 SVG 草图](./fangcun-garden-atlas-v8.9.zip) · [方寸造园原站](https://fangcun-garden-atlas.naturalbride4.chatgpt.site/) · [GitHub Pages 镜像](https://hooepei.github.io/fangcun-garden-atlas/)

现代栏前两件保持原样，三座现代别墅重建，另添十个组件。七套草图按实际路网重排并配现实布局讲解。原站与镜像的浏览器本地收藏和互动计数不互通。

## v8.8 六主题造景研习集

[源码、单体投影和六张教学草图](./fangcun-garden-atlas-v8.8.zip) · [v8.7.1 回滚备份](./fangcun-garden-atlas-v8.7.1.zip)

现代栏 15 件、徽派主建筑改建 5 座、中世纪四个可搭配的街巷小件。互动计数在线上仍是本机记录；共享统计服务为独立验收源码，不在生产启用。

## v8.7 五主题建筑集

[正式源码、投影和草图](./fangcun-garden-atlas-v8.7.zip) · [第一轮样品](./fangcun-garden-atlas-v8.7-pilot.zip) · [第二轮样品](./fangcun-garden-atlas-v8.7-pilot-r2.zip)

正式包保留旧版内容，本批园林、中世纪、圣诞、徽派、Hello Kitty 风格各 20 件。`site-plans/` 含新增的 5 张总图；徽派半月湖场地 320×194 格，湖弧半径 64 格。单件投影在 `dist/projections/`；不含整场投影。

## 旧版下载

[v8](./fangcun-garden-atlas-v8.zip) · [v8.1](./fangcun-garden-atlas-v8.1.zip) · [v8.2](./fangcun-garden-atlas-v8.2.zip) · [v8.3](./fangcun-garden-atlas-v8.3.zip) · [v8.4](./fangcun-garden-atlas-v8.4.zip) · [v8.5](./fangcun-garden-atlas-v8.5.zip) · [v8.6](./fangcun-garden-atlas-v8.6.zip) · [v17](./fangcun-garden-atlas-v17.zip) · [v18.1](./fangcun-garden-atlas-v18.1.zip) · [v18.2](./fangcun-garden-atlas-v18.2.zip) · [v18.3](./fangcun-garden-atlas-v18.3.zip) · [v18.4](./fangcun-garden-atlas-v18.4.zip) · [v19](./fangcun-garden-atlas-v19.zip) · [v20](./fangcun-garden-atlas-v20.zip)

## 本地恢复旧 Git 快照

[旧版 Git 历史包](./fangcun-garden-atlas-history.bundle) 内含 14 个历史快照标签（截至 v8.6 系列以及相关归档分支），不含 v8.7。GitHub `main` 用来存放备份，不等于历史包内的源码分支。

```bash
git clone fangcun-garden-atlas-history.bundle fangcun-garden-atlas-source
cd fangcun-garden-atlas-source
git tag -l
git switch --detach v8.6
```

[旧版清单](./versions.json) 有对应来源、投影数量和 ZIP 的 SHA-256。所有备份都不含游戏 JAR、原版资源、烘焙材质场景或预览图。
