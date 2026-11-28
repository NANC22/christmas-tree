# 🎄 星光圣诞树 · 手势版

单文件 HTML，把「金色粒子圣诞树」的外观保留下来，再把 [gesture-christmas-tree](https://github.com/Mzying022/christmas-tree) 的手势交互能力搬了进来：摄像头看手，握拳聚树、张开舒展、旋掌转动、OK 许愿；照片可以直接挂到树上。

全部逻辑写在一个 `index.html` 里，不需要 Node、不需要构建、不需要本地服务器代码，丢到 GitHub Pages 就能用。

## 手势

| 手势 | 效果 |
| --- | --- |
| ✊ 握拳 | 粒子聚拢成树 |
| 🖐️ 张开手掌 | 星光四散、树身舒展放大 |
| 🔄 旋动手掌 | 树顺 / 逆时针转动 |
| 👌 OK | 星光炸开，浮出一句心愿文案 |

摄像头画面只在本机识别，不上传、不保存。

## 按钮与快捷键

| 操作 | 功能 |
| --- | --- |
| 开启手势 / `C` | 打开摄像头并加载手势模型（首次约 7.5MB） |
| 回忆相片 | 上传图片，挂到树上；也支持把图片拖进窗口、直接粘贴图片或图片链接 |
| 全屏观赏 / `F` | 进入 / 退出全屏 |
| 净屏观赏 / `P` | 隐藏所有按钮与提示，只留树；`Esc` 退出 |
| `R` | 复位识别状态并回到树形态 |
| 点相片 | 放大观赏，3 秒后自动收起 |

`To:` 后面的名字可以直接点开改，存在本机浏览器里，刷新不丢。

## 部署到 GitHub Pages

1. 打开 `https://github.com/新仓库`，点 **Add file → Upload files**，把本目录的 `index.html`（可选再传 `README.md`、`preview.png`）拖进去，Commit。
2. 仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，分支 `main`、目录 `/ (root)`，Save。
3. 等十几秒到一分钟，访问 `https://你的用户名.github.io/仓库名/`。

手势需要浏览器授予摄像头权限，`https://` 和 `http://localhost` 都可以；直接双击 `index.html`（`file://`）时部分浏览器会拦摄像头或拦模型加载，那就用 Pages 链接打开。

## 本地快速预览

- 只看外观：直接双击 `index.html`。
- 想试手势：在目录里跑 `npx serve .` 或 `python -m http.server 5173`，然后开 `http://127.0.0.1:5173`。

## 小参数

- `?demo=1` 先挂三张占位相片，用来看挂点布局。
- `?cam=1` 打开页面就直接请求摄像头。
- `?freeze=1&settle=1` 直出终态（截图、嵌入用）。

## 许可

外观与交互代码为本项目自写；手势方案参考 MIT 许可的 gesture-christmas-tree，MediaPipe 与模型文件由其官方 CDN 提供，运行时会联网加载。
