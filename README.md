# 暮色疾驰 · ALPINE DUSK

单文件 HTML 3D 驾驶小游戏，可直接用浏览器打开，也可部署到 GitHub Pages 后把链接发给微信好友。

## 操作

- 手机：点「开始比赛」或「自由驾驶」进入游戏后，屏幕左下角 `◀` `▶` 转向，右下角「刹车」「油门」。
- 电脑：`W`/`↑` 油门，`S`/`↓` 刹车，`A`/`D` 转向，空格手刹，`X` 车辆复位，`R` 重新开始。

## 部署到 GitHub Pages

1. 登录 GitHub，新建公开仓库，仓库名填 `helai1020.github.io`（这样链接最短）。
2. 在仓库首页点击 **uploading an existing file**，把本目录的 `index.html` 和 `.nojekyll` 拖进去，点击 **Commit changes**。
3. 打开仓库 **Settings → Pages**，**Build and deployment** 的 Source 选 **Deploy from a branch**，Branch 选 **main**、目录选 **/(root)**，点击 **Save**。
4. 等 1~3 分钟，访问 `https://helai1020.github.io/`。之后在微信里把这个链接发给好友即可。

> 如果仓库名不是 `helai1020.github.io`（例如 `alpine-dusk`），链接是 `https://helai1020.github.io/alpine-dusk/`。

## 说明

- 页面完全自包含：五张内嵌贴图已由 PNG 转为 WebP（质量 85），文件从约 19 MB 降到约 3.3 MB，首屏加载更快。
- 运行时不请求任何外部资源，加载完成后离线也能玩。
- GitHub Pages 服务器在境外，国内部分网络下首次打开可能偏慢或偶尔打不开；如果好友反馈打不开，可再换国内静态托管。
