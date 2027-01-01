# 暮色疾驰 · ALPINE DUSK

WebGL 3D 驾驶小游戏。`index.html` 是入口，`assets/` 是 5 张内嵌贴图拆出来的 WebP 文件，加载更快。

## 在线地址

- GitHub Pages：https://helai1020.github.io/
- jsDelivr 镜像（国内有时比 GitHub Pages 快）：https://gcore.jsdelivr.net/gh/helai1020/helai1020.github.io@main/index.html

## 操作

- 手机：点「计时挑战」或「自由驾驶」进入游戏后，屏幕左下角 `◀` `▶` 转向，右下角「刹车」「油门」。
- 电脑：`W`/`↑` 油门，`S`/`↓` 刹车，`A`/`D` 转向，空格手刹，`X` 车辆复位，`R` 重新开始。

## 更新方法

把新的 `index.html` 和 `assets/` 整体替换后提交到 `main` 分支，GitHub Pages 会自动重新发布（约 1 分钟）。

## 说明

- 5 张贴图从 PNG 转为 WebP（质量 85），HTML 从约 19 MB 降到约 110 KB，资源合计约 2.4 MB。
- 加载时每个贴图单独请求、显示进度；失败会显示原因和「重新加载」按钮，不会无限转圈。
- 页面不请求任何外部资源（除本仓库的 `assets/`），加载完成后离线也能玩。
