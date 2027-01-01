# 暮色疾驰 · 双人对决

WebGL 3D 驾驶 / 同屏双人竞速小游戏。`index.html` 是入口，`assets/` 是 5 张贴图拆出来的 WebP 文件，加载更快。

## 在线地址

- GitHub Pages：https://helai1020.github.io/
- jsDelivr 镜像：https://cdn.jsdelivr.net/gh/helai1020/helai1020.github.io@v3/index.html
- jsDelivr 备用节点：https://gcore.jsdelivr.net/gh/helai1020/helai1020.github.io@v3/index.html

## 操作

- 手机单人：进入比赛后，左下角 `◀` `▶` 转向，右下角「刹车」「油门」。
- 手机双人：主菜单选「双人对决」，两人各选一辆车后开始；每半屏各有自己的转向、刹车、油门和复位按键。
- 电脑：P1 用 `W` `A` `S` `D` + 空格，P2 用方向键 + `/`；P1 `X` 复位，P2 `.` 复位。
- 横屏：横屏为左右分屏，竖屏为上下分屏。网页不能强制旋转手机，请打开手机「自动旋转」后横放；右上角的全屏按钮在支持的浏览器里会尝试锁定横屏。

## 更新方法

把新的 `index.html` 和 `assets/` 整体替换并提交到 `main` 分支，GitHub Pages 会自动重新发布（约 1 分钟）。

## 说明

- 贴图已从原文件拆成独立 WebP 文件（质量 85），HTML 约 150 KB，资源合计约 2.5 MB。
- 每张贴图单独加载并显示进度；失败会显示具体原因和「重新加载」按钮，不会无限转圈。
- 页面只请求本仓库的 `assets/`，加载完成后离线也能玩。
