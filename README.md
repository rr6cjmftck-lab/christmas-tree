# christmas-tree v17.6

一棵会慢慢旋转、会下雪、能点亮的圣诞树 —— 单文件 HTML，零依赖。

**在线预览：** https://rr6cjmftck-lab.github.io/christmas-tree/

## 用法

下载 `index.html`，双击用浏览器打开即可；也可以放到任意静态托管上。

## 特点

- 纯 Canvas 2D 绘制，不引入任何第三方库、不加载外部图片或字体
- 分层枝叶 + 沿圆锥盘旋的灯带，缓慢旋转，灯光明暗呼吸
- 背景星空、飘雪、点击绽放的金色火花
- 支持拖动旋转、点击点亮，移动端与桌面端都自适应
- 尊重系统「减少动态效果」偏好（`prefers-reduced-motion`）

## 说明

页面采用简化写法（`var` + 字符串拼接）以保证在各种浏览器里都能直接运行；如需扩展，核心绘制逻辑在 `drawTreeBody` / `drawLights` / `drawStar` 三个函数里。
