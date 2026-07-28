# jwt-decoder — 项目约定

纯前端、单文件的 JWT 解码查看工具。面向人类的说明见 `README.md`；本文件记录**改代码时必须知道的红线与约定**。项目与同级目录 `../json-viewer`、`../xml-viewer` 保持同一套设计与代码风格。

## 红线（不要破坏）

- **单文件、零构建、零依赖**：全部 HTML / CSS / JS 都在 `index.html` 一个文件里。**禁止**引入打包器（Vite/Webpack 等）、框架（React/Vue 等）、npm 依赖或构建步骤。新增能力用原生 JS 实现。
- **纯前端、无后端**：所有解码与渲染在浏览器本地完成，不上传任何数据。**不做签名验证**，签名段仅作展示。
- 主题用根元素 `html.dark` 类切换，配色全部走 `:root` / `html.dark` 里的 CSS 变量。新增颜色请复用已有变量，不要硬编码。
- 主题 localStorage key 固定为 `jwt-theme`。
- 页头 GitHub 图标链接固定指向 `https://github.com/wangruofeng/jwt-decoder`。

## 文件结构

- `index.html` — 全部代码（结构 + 样式 + 脚本）。
- `favicon.svg` — 蓝紫渐变圆角方块 + 白色 "JWT" 图标。
- `.github/workflows/deploy.yml` — GitHub Pages 部署：仓库根即站点根，push 到 `main` 自动部署。
- `README.md` — 面向用户的功能说明与在线访问地址。
- `CLAUDE.md` — 本文件，记录项目红线与约定。

## 解码与渲染约定

- 输入框大 `textarea`，等宽字体，实时监听 `input` 事件并防抖 150ms 触发解码。
- 解码逻辑：按 `.` 拆三段；base64url 解码时 `-` 替换 `+`、` _` 替换 `/`、补 `=`，再用 `atob` 取 Latin1 字节，最终经 `TextDecoder` 转 UTF-8 以支持中文。
- 第 1 段 header、第 2 段 payload 必须能 `JSON.parse`；第 3 段 signature 不解码，仅显示原始串并提示需在服务端验签。
- header / payload 使用与 `json-viewer` 同款的树形渲染函数，支持折叠展开、复制键/值/路径/对象。
- payload 中 `exp` / `iat` / `nbf` / `auth_time` 等键对应的数值旁追加时间徽章，显示日期与相对状态（有效 / 已过期 / 未生效）。

## UI 约定

- **按钮文案保持极简**：每个按钮都带 SVG 图标，图标已承担表意，文字尽量短（如「粘贴」「示例」「复制全部」「下载」）。
- 工具栏按钮：粘贴 / 示例 / 复制全部 / 下载 + 层级分段控件（展开 / 仅根 / 1–3 层 / 折叠）。**不需要 URL 导入按钮**。
- 页头右侧两个图标按钮：GitHub 源码链接、深浅色主题切换。
- 主界面顶部为 JWT 输入区，下方固定安全提示小字；解码成功后显示 Header / Payload / Signature 三栏卡片。
- 统计区位于工具栏右侧，显示有效状态点、算法（`header.alg`）、过期状态。

## 在线地址

已部署到 GitHub Pages：https://blog.wangruofeng007.com/jwt-decoder/
