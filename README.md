# christmas-tree · v17.6

单文件圣诞树网页：Canvas 2D 手写伪 3D 投影，**无任何外部依赖**（不加载 CDN、不用框架），双击 `index.html` 就能运行。

**在线预览**：<https://nanc22.github.io/christmas-tree/>

![preview](./preview.png)

## 特性

- 数千粒子组成锥形树体，按深度排序 + 加色混合，带景深衰减
- 6 条螺旋灯带，每颗灯独立闪烁
- 树顶星芒、树内闪光、飘雪、底部光池、背景星空
- 鼠标拖拽旋转，双击或空格暂停自转
- 自适应窗口尺寸与设备像素比，窄屏自动降低粒子数量

## 文件

- `index.html` —— 全部内容（HTML + CSS + JS）
- `preview.png` —— 效果截图

## 使用

直接用浏览器打开 `index.html`，或把该文件放到任意静态托管（GitHub Pages / Vercel / 对象存储）。
