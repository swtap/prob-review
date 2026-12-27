# 概率论与数理统计 · 知识点复习（多页站点）

在线：<https://swtap.github.io/prob-review/>　仓库：<https://github.com/swtap/prob-review>

- `index.html`：首页，选章节 / 看收藏
- `ch1.html`–`ch4.html`：四章章页（主线 + 知识点列表）
- `card-c1-1.html` … `card-c4-6.html`：22 个知识点
- `favorites.html`：收藏夹（浏览器 localStorage，按设备保存、换设备不同步）
- 顶部两个下拉框可随时切换「章节 / 知识点」；知识点页左上角 ☆ 可收藏
- 公式在构建时由 headless Chrome + MathJax 预渲染为静态 SVG，客户端不再加载 MathJax
- 全站 28 页 / 22 个知识点 / 43 道例题

本目录是 `02_工程/prob-review-refactor/build/make_site.py` 的生成物；内容源在工程 `content/`，不要手改生成物。

本地预览：`python -m http.server 8793` 后访问 `http://127.0.0.1:8793/`。

GitHub Pages：把本目录作为仓库根，推送到 `main`，在仓库 Settings → Pages 选择 `main` / root；`.nojekyll` 已包含。
