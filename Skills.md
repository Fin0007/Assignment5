# 项目技能 · Skills

本文件记录本项目沉淀下来的可复用技能（流程 / 方法 / 脚本）。每个技能说明**解决什么问题、输入输出、步骤、对应文件**，方便后续项目或交接时直接复用。

---

## S1 · 洋红底生成图 → 透明高清精灵

**问题**：AI 生成的角色 / 宠物 / 幽灵图带纯洋红 `#FF00FF` 背景、横向地线、右下角水印，且一张图里横排多个姿态。

**输入**：2560×1440 JPG（洋红底，多姿态横排）。
**输出**：按姿态切好的透明 PNG，统一画布、基线对齐。

**步骤**（`tools/process-generated-outfits.mjs`、`tools/process-generated-companions.mjs`）：

1. **键控去底**：判定 `g < 120 && r > 175 && b > 140 && (r-g) > 80 && (b-g) > 70` 为洋红底（包含偏暗的洋红地线）。
2. **去水印 / 画底**：清空 `y > 0.86H` 区域。
3. **去地线**：统计每行前景像素，`> 42%W` 且位于画面下方 28% 的行判定为地线，沿地线上沿整行裁掉（避免鞋底残留横线）。
4. **连通域分组**：4 邻域 BFS 标记连通块；保留面积最大的 3–4 个主体，把爱心、星光等装饰按"水平中心最近"归属到对应主体；按 x 排序对应姿态。
5. **去洋红反锯齿边**：对紧邻背景的边缘像素，满足 `g < 178 && r > 158 && b > 150 && r-g > 70 && b-g > 60` 的剥离（最多 2 轮）；阈值特意保留粉色腮红 / 爱心（其 `b-g` 较小）。
6. **归一化**：
   - FIN：以 idle 高度为基准统一缩放（身高 560），脚底对齐 y=590，水平居中 x=240，输出 480×600；`blink.png` 复制 idle。
   - 白猫：按目标高度缩放（350 / 350 / 330），画布即内容 bbox。
   - 小幽灵：绘制到 272×232 画布，留 6px 边距，底部对齐。
7. **输出**：`sharp(raw RGBA).resize(..., { kernel: 'lanczos3' }).png()`，写入 `public/assets/sprites/`。
8. **可视化验收**：脚本同时输出拼在深蓝底上的预览图，检查描边、残边、对齐。

**复用要点**：处理任何"纯色底 + 横排多姿态 + 水印"的生成图都适用；如底色不是洋红，只需改 `isMagentaBg`。

---

## S2 · 原画背景修补（去除画死在背景里的元素）

**问题**：参考场景图里已经烘焙了一只猫，与可互动猫咪重叠。

**方法**（`tools/clean-storefront.mjs`）：

1. 先备份原图到临时目录；
2. 按区域取样周围纹理（花台石面镜像平铺、门柱纵向延续、台阶 / 人行道横向延续），生成 11 块补丁覆盖目标区域；
3. 输出调试图并在真实显示尺度下验收：补丁区域应被前景互动对象 / 角色自然遮挡，无明显重复纹理。

**经验**：先在真实渲染尺寸判断"看不看得出来"，而不是只看原图 100%。

---

## S3 · 单文件离线 HTML 打包

**问题**：答辩现场可能没有网络，需要双击即可打开的单文件。

**方法**（`tools/build-single-html.mjs`）：

1. 先 `vite build` 得到 `dist/`；
2. 读取 `dist/index.html`，把外链 CSS / JS 内联；
3. 收集 `public/assets` 中用到的图片，转 data URL 写入 `window.__ASSET_MAP__` 并注入到 `<head>`；
4. `src/assets.js` 的 `asset(path)` 优先查 `window.__ASSET_MAP__`，否则返回原路径 —— 一套代码同时支持在线与离线；
5. 生成 `FINs-Art-Shop.html`（约 12.3MB）。
6. 注意：字符串替换时用函数式 `.replace(pattern, () => value)`，避免 `$&` 等被当成替换模板展开。

**验收**：无头浏览器打开 `file:///.../FINs-Art-Shop.html`，检查 `document.images` 的 `naturalWidth` 全部 > 0、控制台 0 报错。

---

## S4 · 无头浏览器 CDP 截图与交互冒烟

**问题**：没有图形界面也要验证真实渲染效果与点击流程。

**方法**：

1. 启动 `msedge.exe --headless=new --remote-debugging-port=<port> --user-data-dir=<临时目录> --window-size=1440,900 about:blank`；
2. 通过 `http://127.0.0.1:<port>/json/version` 拿到 WebSocket 地址，用 Node 22 内置 `WebSocket` 与 `fetch` 直连 CDP；
3. `Target.createTarget → attachToTarget(flatten)` 后即可 `Page.navigate`、`Runtime.evaluate`、`Emulation.setDeviceMetricsOverride`（切 390×844 移动端）、`Page.captureScreenshot`；
4. 通过 `localStorage.setItem('fin-shop-welcomed','1')` 跳过欢迎弹窗；
5. 监听 `Runtime.exceptionThrown` 与 `Runtime.consoleAPICalled(type=error)` 收集报错；
6. 用 `sharp.extract + resize(nearest)` 放大截图局部，逐像素检查角色边缘、热点对齐。

**注意**：`msedge --screenshot` 直接参数在本机不稳定，CDP 方式更可靠。

---

## S5 · 容器查询驱动的响应式像素舞台

**问题**：不同屏宽下场景舞台尺寸变化，热点与角色必须始终贴合原画。

**方法**：

- 舞台 `.scene-stage` 使用 `aspect-ratio: 原画宽高比` + `container-type: size`；
- 热点与角色用百分比定位；尺寸用 `cqw / cqh`（随舞台高度缩放）；
- 移动端（≤760px）给舞台固定宽 900 / 860px，外层 `.scene-scroll` 横向滚动，百分比坐标完全复用；
- 用无头浏览器读取 `getBoundingClientRect()` 换算成舞台百分比，和原画 bbox 对照验证。

---

## S6 · Canvas 像素绘画工作台

实现要点（`src/components/DrawingStudio.jsx`）：

- 固定内部分辨率画布 + CSS 放大，`image-rendering: pixelated` 保持像素颗粒；
- Pointer Events 统一鼠标 / 触控 / 手写笔；
- 撤销栈保存每一笔的快照（上限 30 步）；
- 橡皮用 `destination-out` 或背景色；清空前二次确认；`toDataURL('image/png')` 下载。

---

## S7 · 拖拽换装（Pointer Events）

实现要点：

- 场景内衣柜按钮与 FIN 都是拖拽目标；`pointerdown` 记录起点，移动超过阈值进入拖拽状态，`pointerup` 判断是否命中衣柜（矩形碰撞）；
- 拖拽过程中禁用文本选择与系统手势（`touch-action: none`、`user-select: none`）；
- 选中服装后写入 `localStorage('fin-outfit')` 并映射到场景精灵；旧值 `starry` 自动迁移到 `starlight`。

---

## S8 · 像素风 UI 设计系统

- 设计令牌集中在 `:root`（见 `Design.md`）；
- 所有"像素感"来自：3px 墨色边框、无模糊硬阴影、`steps()` 逐帧动画、`image-rendering: pixelated`；
- 可读性交给系统无衬线中文字体，像素字体只用于英文标签 / 按钮点缀；
- 交互反馈四件套：角色动作 + 气泡 + 粒子 + Toast。

---

## S9 · 元技能：与 AI Agent 协作开发

- 用"可验证的小步"提需求：每次只改一类问题，改完立刻截图验证；
- 用真实测量代替目测：热点位置先算百分比再写 CSS；
- 保留备份：覆盖任何素材前先复制到系统临时目录；
- 最终以构建产物 + 离线单文件 + 截图证据收尾（见 `Agent.md`、`Handoff.md`）。

---

## S10 · 生成可直接部署 GitHub Pages 的多页面文件夹

**问题**：课程要求提交 `assignment5/` 结构（`index.html` 首页 + `index01.html / index02.html` 二级页面）以及完整项目文档，而项目是单页 React 应用，`dist/` 只有 `index.html`。

**方法**（`tools/build-github-folder.mjs`）：

1. 先 `vite build` 生成 `dist/`；
2. 清空并重建 `Assignment5/`，复制 `dist/` 全部内容（`index.html`、`assets/`、`.nojekyll`）；
3. 读取构建后的 `index.html`，为 `index01.html`（作品集）与 `index02.html`（个人简介）替换标题 / 描述，并在 module 脚本前注入 `window.__FIN_ENTRY__ = { modal: 'portfolio' | 'about' }`；
4. 主应用 `App.jsx` 在初始化时读取 `window.__FIN_ENTRY__` 或 `?page=works|about|interior`，直接打开对应弹窗 / 场景；关闭弹窗后仍可浏览首页；
5. 复制 `README.md → Readme.md` 及 Brief / PRD / Plan / Design / Skills / Agent / Handoff / Testing / info 等文档；
6. 若不存在 `photo.jpg`，用 sharp 生成带 `PHOTO PLACEHOLDER` 标注的占位图（不冒充真实照片）；
7. 输出文件数与体积统计；用本地静态服务挂载到 `/Assignment5/` 验证三个页面与全部资源 200。

**复用要点**：纯静态 SPA 也能通过「构建产物复制 + 入口标记注入」满足多页面提交结构，无需引入路由库或重写应用。

---

## S11 · 分层精灵按服装对齐配件

**问题**：统一画布上的发饰 / 眼镜 / 胸针 / 翅膀在不同服装角色上因头型、眼位、胸口位置差异而错位。

**方法**（`src/data/wardrobe.js` + `src/components/FinSprite.jsx`）：

1. 为每个配件配置 `anchor`（缩放中心，相对 480×600 画布的百分比）与 `adjust: { [outfitId]: { dx, dy, scale } }`；
2. `layerStyle(item)` 将像素偏移换算为百分比：`translate(dx / 4.8 %, dy / 6 %) scale(scale)`，并设置 `transform-origin: anchor`；
3. 绘制顺序保持「后层配件（翅膀）→ 基础 / 服装层 → 服装覆盖层（围裙）→ 前层配件（胸针）→ 发饰 / 眼镜」；
4. 用 sharp 合成各服装 × 各配件 × 多姿态的对照表先做像素级检查，再在真实浏览器衣帽间逐套截图确认 CSS transform 渲染效果。

**复用要点**：换装、角色皮肤、头像挂件等分层叠加场景都可用「统一画布 + 锚点 + 按皮肤配置偏移 / 缩放」避免硬编码多套素材。

---
