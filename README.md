# 星布谷地 · 花卉杂交助手

[在线使用](https://lucun66.github.io/petit-planet-flowers/) · [查看高清路线长图](https://lucun66.github.io/petit-planet-flowers/routes.png) · [下载离线版 HTML](https://raw.githubusercontent.com/lucun66/petit-planet-flowers/main/index.html)

从 14 种花的 93 个花色中选择目标，查看 52 条配方。输入现有亲本的数量，就能生成可放大、可保存的花圃摆放图。

![花卉杂交助手首页](preview.png)

## 使用方法

1. 选择花种，在路线图上点选目标花色。「路线总览」可以搜索花名、花色或产地。
2. 填入每种亲本的株数。同色自交填总数。未填写时，每种花色默认用 4 株演示。
3. 在「摆放设置」里选择是否计算斜角，或按两株一组隔离摆放。点花圃里的花能查看相邻配对。
4. 按图留出可种植的空地，每天给亲本浇水。点击「保存摆放图」可导出 PNG。

网页把数量和偏好保存在当前浏览器。在线版和本地文件各自保存。离线使用时，只需保存 `index.html` 并用浏览器打开。

## 如何理解摆放结果

助手先保证每株只用一次时的最多配对数，再增加相邻组合。默认含斜角，每株在上下左右至少留一格。候选亲本不超过 12 株时使用枚举结果，更多时比较多个候选布局。相邻组合可以共用亲本，无法直接换算为游戏内的成功率。

## 数据与素材

资料核对至 2026 年 12 月 15 日。星漫风铃草收录两种配法。矮牵牛的国服获取途径与配方仍待实测。

- [星布谷地 BWIKI](https://wiki.biligame.com/xbgd/杂交) 提供 13 种花的配方及 87 个花色图标。背景来自 [BWIKI 首页](https://wiki.biligame.com/xbgd/首页)。
- [GameWith](https://gamewith.ai/petitplanet/zh-hans/articles/flower-guide) 用于核对配方和补充矮牵牛路线。[Ask Petit Planet](https://askpetitplanet.com/zh-hans/wiki/crops/flower-breeding/petunia) 提供 6 个矮牵牛图标。
- 留空条件参考 [Petit Planet DB](https://petitplanetdb.wiki/flower-breeding)。其他种植资料和图源见页面底部。
- 网页内嵌 [霞鹜 975 圆体](https://github.com/lxgw/975Yuan) 字体子集和 SIL OFL 1.1 许可全文。

本项目为非官方玩家工具，游戏名称和游戏图像归相应权利人所有。

## 网站更新

GitHub Pages 从 `main` 分支根目录发布。更新 `index.html` 并推送后，GitHub 会自动部署，无需安装依赖。
