# 交接说明 · Handoff

> 读者：未来的自己 / 接手同学 / 需要继续完善本项目的协作者。

## 1. 当前状态

网站 v2.0 功能、素材、响应式、离线单文件与全部课程文档均已完成并通过无头浏览器回归验证。**可直接部署 GitHub Pages 的文件夹已生成在项目根目录 `Assignment5/`**（101 个文件，约 5.32MB），包含 `index.html`、`index01.html`、`index02.html`、`assets/`、`.nojekyll`、全部项目文档、`info.md` 与 `photo.jpg` 占位图。

尚未推送到 GitHub（本机没有 git 命令），`photo.jpg` 为明确标注的占位图，待本人替换为真实照片；个人记忆照片墙仍有占位条目待补充真实内容。

## 2. 快速开始

本机 Node 不在 PATH，需使用完整路径（下文用 `$NODE` 代指）：

```powershell
$NODE = "C:\Users\30209\AppData\Roaming\360se6\Application\components\Node\node.exe"
$NPM  = "C:\Users\30209\AppData\Roaming\360se6\Application\components\Node\npm.cmd"
```

| 目的 | 命令 |
| --- | --- |
| 安装依赖 | `& $NPM install` |
| 开发预览（推荐 5188 端口） | `& $NODE node_modules/vite/bin/vite.js --host 127.0.0.1 --port 5188 --strictPort` |
| 生产构建 | `& $NODE node_modules/vite/bin/vite.js build` → 输出 `dist/` |
| 打包离线单文件 | `& $NODE tools/build-single-html.mjs` → `FINs-Art-Shop.html` |
| 生成 GitHub 部署文件夹 | `& $NODE tools/build-github-folder.mjs` → 输出 `Assignment5/` |
| 本地预览构建产物 | `& $NODE node_modules/vite/bin/vite.js preview --host 127.0.0.1 --port 5188 --strictPort` |

> 可选：在 PowerShell 中临时把 Node 目录加入 PATH：`$env:PATH = "C:\Users\30209\AppData\Roaming\360se6\Application\components\Node;$env:PATH"`，之后可直接 `npm run dev`、`npm run build`、`npm run single`、`npm run github`。

## 3. 目录导航

```
├─ index.html                 Vite 入口
├─ vite.config.js             base: './'，React 插件
├─ package.json               依赖与脚本（dev / build / preview / single / github / assets）
├─ src/
│   ├─ App.jsx                全局状态 + 二级页面入口（window.__FIN_ENTRY__ / ?page=）
│   ├─ assets.js              asset(path)：在线走相对路径，离线查 window.__ASSET_MAP__
│   ├─ data/
│   │   ├─ projects.js        4 个作品数据
│   │   ├─ wardrobe.js        6 套服装、发饰/配件与按服装对齐的 anchor/adjust
│   │   ├─ rooms.js           五个房间与成长时间线
│   │   ├─ photos.js          日常记录照片配置
│   │   ├─ anime.js           B 站追番精选与详情链接
│   │   ├─ mailbox.js         邮箱服务配置、校验与频率限制
│   │   └─ environment.js     天气与昼夜状态
│   ├─ hooks/useDialog.js     弹窗焦点管理 / Esc / 滚动锁定
│   ├─ components/            见 README 目录说明
│   └─ styles*.css            设计令牌、场景、弹窗、响应式、邮箱、电视机样式
├─ public/assets/             83 个 WebP 素材（scenes / sprites / props / rooms / photos / memory / anime / art）
├─ tools/
│   ├─ build-single-html.mjs  打包离线单文件
│   ├─ build-github-folder.mjs 生成 Assignment5/ 部署文件夹
│   └─ ...                    素材处理与对齐脚本
├─ dist/                      最新生产构建（87 个文件）
├─ Assignment5/               可直接上传 GitHub Pages 的完整文件夹（含文档与二级页面）
├─ FINs-Art-Shop.html         离线单文件（约 6.62MB）
├─ FINs-Art-Shop-上传包.zip   dist 上传包（约 4.73MB）
└─ *.md                       课程要求的全部文档
```

## 4. 常见修改手册

| 想改什么 | 改哪里 |
| --- | --- |
| 个人资料 / 简介文案 / 专业技能 | `src/components/AboutMe.jsx` |
| 联系方式（电话 / 邮箱 / 抖音 / GitHub） | `src/components/AboutMe.jsx`、`StoreFront.jsx`、`Mailbox.jsx`、`info.md` |
| 作品标题、简介、外链 | `src/data/projects.js` |
| 服装、发饰与配件 | `src/data/wardrobe.js`（`wardrobeOutfits`、`accessoryGroups`、`adjust` 对齐表） |
| 配件对齐微调 | `wardrobe.js` 对应配件的 `anchor`（缩放中心）与 `adjust[outfitId] = { dx, dy, scale }`（480×600 画布像素偏移） |
| 复古电视机番剧与链接 | `src/data/anime.js`；封面在 `public/assets/anime/`；素材清单在 `tools/build-single-html.mjs` |
| 店内 / 店外热点位置 | `src/styles-scenes.css` 对应 `*-hotspot`；提示文案在同名元素的 `data-hint` |
| 日常记录照片与文案 | 照片放 `public/assets/photos/`；分类、标题、日期、描述在 `src/data/photos.js` |
| 个人记忆照片墙 | 数据配置在 `src/data/memoryPhotos.js`；占位素材在 `public/assets/memory/` |
| 成长时间线 | `src/data/rooms.js` 的 `timelineEntries` |
| 邮箱表单服务 | `src/data/mailbox.js`（推荐 Formspree）或 `.env.local` 的 `VITE_MAILBOX_ENDPOINT` |
| 房间目录与房间背景 | `src/data/rooms.js`、`src/data/roomLayouts.json`、`public/assets/rooms/` |
| 天气 / 昼夜 | `src/data/environment.js`、`EnvironmentLayer.jsx` |
| 飞行小游戏 | `src/components/FlightGame.jsx`、`public/assets/sprites/flight/` |
| 颜色 / 字体 / 阴影令牌 | `src/styles.css` 的 `:root` |
| 响应式 | `src/styles-responsive.css`、`src/styles-tv.css` 等 |
| 欢迎弹窗文案 / 按钮顺序 | `src/App.jsx` 的 `welcome &&` 区块；样式在 `styles-modals.css` / `styles-responsive.css` |

> 修改任何前端文件后，依次运行 `vite build`、`tools/build-single-html.mjs`、`tools/build-github-folder.mjs`，保持 `dist/`、离线单文件与 `Assignment5/` 同步。

## 5. 素材重建顺序（重要）

| 想做什么 | 说明 |
| --- | --- |
| 重新打包离线 HTML | `tools/build-single-html.mjs`（内联 83 个 WebP） |
| 重新生成部署文件夹 | `tools/build-github-folder.mjs`（复制 `dist/`、生成 `index01/02.html`、复制文档与照片占位图） |
| 换装分层素材 | 位于 `public/assets/sprites/layers/`；统一 480×600 透明 WebP，替换同名文件即可，位置在 `wardrobe.js` 调整 |
| 复古电视机 / 番剧封面 | `public/assets/props/tv.webp`、`public/assets/anime/*.webp`；修改后需重跑单文件与部署文件夹构建 |
| 旧版参考素材处理 | `tools/` 中保留历史素材脚本；覆盖任何 `public/assets/` 文件前先备份到系统临时目录 |

## 6. 部署到 GitHub Pages

### 方式 A：网页上传 `Assignment5/` 文件夹（推荐，无需 Git）

1. 在项目根目录运行 `& $NODE tools/build-github-folder.mjs` 刷新 `Assignment5/`。
2. 打开 GitHub 仓库 `fin0007/Assignment5`（没有则新建同名仓库）。
3. 把 `Assignment5/` **文件夹内部的所有文件**上传到仓库根目录（包括 `index.html`、`index01.html`、`index02.html`、`assets/`、`.nojekyll`、全部 `.md` 文档、`info.md`、`photo.jpg`）。注意不是上传 `Assignment5` 外层文件夹本身，而是其内容直接位于仓库根目录。
4. 仓库 `Settings → Pages → Build and deployment`：Source 选 **Deploy from a branch**，分支 `main`、目录 `/ (root)`，保存。
5. 等待约 1 分钟，访问 `https://fin0007.github.io/Assignment5/`、`https://fin0007.github.io/Assignment5/index01.html`、`https://fin0007.github.io/Assignment5/index02.html`。
6. 若图片全部 404、页面只剩框架，检查 `vite.config.js` 的 `base: './'` 与 `src/assets.js` 的相对路径逻辑。

### 方式 B：命令行推送（需先安装 Git）

在项目根目录（或直接把 `Assignment5/` 作为仓库根目录）初始化并推送：

```bash
cd Assignment5
git init
git add .
git commit -m "Assignment5: FIN's Art Shop"
git branch -M main
git remote add origin https://github.com/fin0007/Assignment5.git
git push -u origin main
```

然后在仓库 `Settings → Pages` 选择 `main` 分支 `/ (root)` 即可。

> 注：`Assignment5/` 是纯静态产物，无需 GitHub Actions 构建；修改源码后重新运行 `tools/build-github-folder.mjs` 再上传即可。

## 7. 待办与后续改进

| 优先级 | 事项 | 说明 |
| --- | --- | --- |
| 高 | 上传 `Assignment5/` 到 GitHub Pages | 见第 6 节；上传后把线上链接补进 `info.md` / `Readme.md` |
| 高 | 替换 `photo.jpg` | 当前为带 `PHOTO PLACEHOLDER` 标注的占位图，请替换为本人真实照片 |
| 中 | 补充照片墙真实内容 | 个人记忆照片墙仍有 6 个占位条目 |
| 中 | 配置正式邮件服务 | 默认 Formsubmit.co 首次需激活；推荐 Formspree 并填入 `src/data/mailbox.js` |
| 低 | 眨眼帧 | `blink` 目前复用 `idle` |
| 低 | 清理旧素材 | `archive/` 中旧版素材不参与部署，可保留或另行备份 |

## 8. 排障

| 现象 | 排查 |
| --- | --- |
| 页面打不开 | dev server 后台进程可能已退出，按第 2 节重启；或直接打开 `FINs-Art-Shop.html` |
| 二级页面打开后没有弹窗 | 确认 `index01.html / index02.html` 由 `tools/build-github-folder.mjs` 生成，且内联 `window.__FIN_ENTRY__` 脚本位于 module 脚本之前 |
| 换装不生效 | 检查 `localStorage['fin-look']` 是否为合法 JSON（`outfit / accessory / special`）；旧 `fin-outfit` 仍兼容 |
| 配件错位 | 在 `src/data/wardrobe.js` 调整对应配件的 `adjust[outfitId]` 与 `anchor`，重新构建验证 |
| 电视机封面不显示 | 确认 `public/assets/props/tv.webp` 与 `public/assets/anime/*.webp` 存在，且已加入 `tools/build-single-html.mjs` 素材清单 |
| `sharp` 报错找不到模块 | 确认在项目根目录运行脚本且已 `npm install` |
| 单文件图片不显示 | 确认 `window.__ASSET_MAP__` 注入成功，`src/assets.js` 的 `asset()` 未被改坏 |
| GitHub Pages 子路径 404 | 检查是否使用相对路径（`base: './'`、`asset()` 基于 `BASE_URL`），不要写成 `/assets/...` 根绝对路径 |
