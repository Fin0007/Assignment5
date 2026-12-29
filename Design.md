# 设计规范 · Design

## 1. 设计理念

**「可以走进去的小店」**：把个人作品集包装成一家蓝色夜色里的像素艺术小店。

- **空间隐喻**：店外 = 第一印象（名片 + 门面）；店内 = 工作室（作品墙、画架、电脑、衣柜）。访客像玩游戏一样"逛"，每件物品都是一个内容入口。
- **角色即导航**：FIN、小幽灵、白猫既是装饰，也是可点击的互动对象，让页面有"活着的"陪伴感。
- **像素但不粗糙**：所有边框、阴影、动效都用硬边（`steps()`、无模糊阴影）表达像素感；同时保证正文使用清晰的中文无衬线字体，兼顾可读性。
- **温柔的反馈**：每次点击都有可见回应——角色动作、对话气泡、点击粒子、Toast、转场擦除。

## 2. 色彩令牌

定义在 `src/styles.css` 的 `:root`：

| 令牌 | 色值 | 用途 |
| --- | --- | --- |
| `--sky` | `#5279c9` | 主色、主按钮、链接强调、导航激活文字 |
| `--sky-light` | `#a9cbf5` | 浅蓝高光、副标题、导航图标、内边框 |
| `--mist` | `#7899d0` | 次级阴影、虚线边框、装饰 |
| `--cream` | `#fff5e8` | 奶油底色、卡片背景、浅色文字 |
| `--lavender` | `#c8bdeb` | 香芋紫点缀、头像渐变、星空风 |
| `--gold` | `#f8d58a` | 星星、焦点高亮、Toast、分隔线 |
| `--ink` | `#263b6a` | 深蓝墨色：正文文字、3px 像素边框、硬阴影 |
| `--deep` | `#182c58` | 深色背景、状态栏、深阴影 |
| `--night` | `#101f43` | 页面最深底色 |
| `--white` | `#fffdf7` | 卡片白 |
| 页面底色 | `#395b9c` + 网格 | `.app` 蓝色渐变底 + 20px 透明度 5% 网格线 |

服装强调色（`src/data/projects.js` 的 `outfits` 与作品 `accent`）：`#f8d58a`、`#a9cbf5`、`#c8bdeb`、`#7899d0`。

## 3. 字体与排版

| 场景 | 字体栈 |
| --- | --- |
| 正文 | `'Noto Sans SC', 'Microsoft YaHei', sans-serif` |
| 像素标签 / 按钮 / 小标题 | `'DotGothic16', 'Noto Sans SC', sans-serif`（离线回退系统字体） |
| 品牌小标 | `'Press Start 2P', monospace` |
| 英文 eyebrow | `DotGothic16`，字号 10–11px，字距 1.2–1.4px，全大写 |

- 标题层级：名片 H1 30px → 弹窗 H2 21–24px → 卡片 H3 16–21px → 正文 11–14px → 辅助说明 7–10px。
- 行高：正文 1.6–1.75；按钮与标签 1.2–1.5。

## 4. 像素组件规范

| 元素 | 规范 |
| --- | --- |
| 像素边框 | `border: 3px solid var(--ink)`（小元素 2px） |
| 硬阴影 | `box-shadow: 4px 4px 0 var(--ink)` / `3px 3px 0 var(--mist)`，**不使用模糊半径** |
| 主按钮 `.primary-pixel-button` | 蓝底奶油字、48px 最小高度、悬停 `translate(-2px,-2px)` + 阴影增大、按下 `translate(2px,2px)` + 阴影收缩 |
| 次按钮 `.secondary-pixel-button` | 奶油底、`--mist` 阴影 |
| 卡片 `.player-card` | 奶油底 + 3px 墨边 + 内嵌 3px 浅蓝内框 + 外投影 |
| 弹窗 `.pixel-modal` | 奶油底、3px 边框、双层错位硬阴影、标题栏 + 关闭按钮、内容区可滚动 |
| 热点 | 透明按钮覆盖在原画物品上，`:hover / :focus-visible` 时显示金色虚线描边与光晕 |
| 气泡 `.speech-bubble` | 奶油底、墨边、像素小尾巴、`steps()` 弹出 |
| Toast `.pixel-toast` | 金色底墨字、底部居中、3.2s 自动消失 |

## 5. 动效规范

- 帧动画统一使用 `steps()` 模拟逐帧：漂浮 `ghost-float`、星星旋转 `star-turn`、闪烁 `twinkle`、状态点脉冲 `status-pulse`、转场擦除等。
- 只对 `transform / opacity` 做过渡，时长 0.15–0.25s。
- 页面转场：`pixel-transition` 约 0.65s 完成，场景在 0.22s 时切换。
- `@media (prefers-reduced-motion: reduce)` 关闭非必要动画。

## 6. 场景与坐标规范

| 场景 | 原画 | 比例 | CSS 类 |
| --- | --- | --- | --- |
| 店外 | `public/assets/scenes/storefront-hd.webp` 1550×846（2x，原画 775×423） | 775 / 423 | `.storefront-stage` |
| 店内 | `public/assets/scenes/interior-hd.webp` 1374×846（2x，原画 687×423） | 687 / 423 | `.interior-stage` |

> 场景背景与店门悬停图层 `door.png`（174×424）由 `tools/enhance-scenes.mjs` 使用 Scale2x 从 1x 原画放大得到，画幅比例不变，所有百分比热点无需改动；`.scene-art` 使用 `image-rendering: auto` 让 2x 素材在舞台上平滑缩放，比 1x 原始像素更清晰。

- `.scene-stage` 设置 `container-type: size`，热点与角色全部使用**百分比坐标**，因此舞台缩放时自动对齐。
- 角色高度、猫尺寸使用容器查询单位 `cqh`（随舞台高度缩放）。
- 店门热点：`left 68.75% / top 37.1% / width 11.25% / height 50.1%`。
- 邮箱热点：`left 86.2% / top 61.8% / width 9.8% / height 26.5%`（按原画邮箱 bbox 重新标定）。
- 电脑模块：`public/assets/props/computer.png`（160×150，对应 1x 原画区域 x83–163、y259–334），热点 `.hotspot-computer { left 12.08%; top 61.23%; width 11.64% }`；静止时与背景无缝重合，悬停上移 6px、放大 1.05 倍并发出金色光晕，点击打开文件夹式简介弹窗。
- 店外 FIN：`left 33.3% / top 54% / height 38.5%`；店内 FIN：`left 43% / top 56.5% / height 37%`。
- 小幽灵按钮：叠在 FIN 顶部 `left 50% / top -5% / width 31% / aspect-ratio 68/58`。
- 白猫：`mood-sit` 高 19.4cqh、比例 1.026；`mood-happy` 高 19.1cqh、比例 .917；`mood-sleep` 高 15.5cqh、比例 1.342。

## 7. 素材规范

| 素材 | 尺寸 | 格式 | 说明 |
| --- | --- | --- | --- |
| 场景背景 | 775×423 / 687×423 | WebP | 像素原画，`image-rendering: pixelated`，`object-fit: fill` 保持比例 |
| FIN 造型精灵 | 480×600（4:5） | 透明 PNG，RGBA | `public/assets/sprites/outfits/<id>/<pose>.png`，`id ∈ {daily, academy, starlight, gaming, cosplay}`，`pose ∈ {idle, blink, wave, happy, walk}`；脚底基线 y=590，身高 560，左右居中 x=240 |
| 小幽灵 | 272×232 | 透明 PNG | `ghost.png`（常态）、`ghost-happy.png`（欢呼 + 金色星光），内容底边对齐，留 6px 边距 |
| 白猫 | 359×350 / 321×350 / 443×330 | 透明 PNG | `cat-sit.png`、`cat-happy.png`（含粉色爱心）、`cat-sleep.png`（Z 字由 CSS 动画绘制） |
| 电脑抠图 | 160×150 | 透明 PNG | `public/assets/props/computer.png`，显示器 + 支架 + 底座轮廓，背景对应区域已修补 |
| 像素光标 | 20×32 / 32×32 | 内联 PNG data URI | 默认箭头与带金色四角星的指针（`src/styles.css` 末尾），热点 `0 0`；支持离线单文件 |
| 作品封面 | 16:9 左右 | WebP | `public/assets/art/*.webp`，4 个作品各一张 |

**素材处理流程规范**

1. 参考图导入：`tools/import-reference-assets.mjs`（含场景与旧版精灵）。
2. 店面背景修补：`tools/clean-storefront.mjs` 去除原画中画死的猫（原图备份在系统临时目录）。
3. 旧版精灵增强：`tools/enhance-sprites.mjs` 去除外部白边并 4x 最近邻放大（仅适用于旧版导入素材）。
4. 换装生成图处理：`tools/process-generated-outfits.mjs` —— 洋红底（`#FF00FF`）键控 → 去横向地线 → 去水印 → 连通域取 4 个角色 → 边缘去洋红反锯齿 → 以 idle 身高统一缩放 → 居中对齐到 480×600。
5. 幽灵 / 白猫处理：`tools/process-generated-companions.mjs` —— 同样的去底、去水印、连通域分组、去边，按固定画布 / 目标高度输出。
6. 场景背景与电脑：`tools/enhance-scenes.mjs` —— 对 1x 场景做 Scale2x 平滑放大；按圆角矩形轮廓抠出电脑并输出透明 PNG；对背景被挖区域做邻域扩散 + 平滑修补；输出到 `%TEMP%\scene-out` 后复制回 `public/assets/scenes`（规避 OneDrive 覆盖锁）。
7. 高清精灵（FIN、幽灵、白猫、电脑抠图、道具、弹窗内角色图与作品封面）统一使用 `image-rendering: auto` 从高分辨率平滑降采样，保证边缘干净、无锯齿、无白边、无洋红残边；角色额外加 `saturate(1.06) contrast(1.03)` 与 2x 背景的饱和度和对比度对齐。仅绘图画布等低分辨率像素内容保留 `pixelated`。

## 8. 响应式断点

| 断点 | 布局变化 |
| --- | --- |
| ≥1600px | 内容最大宽度 1640px，顶栏左右留白自动居中 |
| ≤1180px | 店外双栏收窄（244px + 1fr），隐藏导航副标题，快捷按钮 46px |
| ≤920px | 店外改为单栏：场景在上、名片在下；名片两列网格；快捷入口四列 |
| ≤760px | 底部固定导航（65px）；顶栏精简；场景舞台固定宽 900 / 860px + 横向滚动；弹窗缩小 |
| ≤540px | 名片头像 110px；作品/换装单列或两列；欢迎卡片收紧 |
| ≤380px | 进一步缩小品牌与按钮文字 |

## 9. v2.0 视觉补充规范

- **换装分层与配件对齐**：所有服装 / 发饰 / 特殊配件层统一为 480×600 透明 WebP；配件使用 `anchor`（缩放锚点百分比）与 `adjust[outfitId] = { dx, dy, scale }` 按每套服装的头型、眼位、胸口位置微调，避免切换服装后错位。
- **复古电视机**：`public/assets/props/tv.webp`（80×66 像素网格）沿用蓝 / 奶油 / 浅紫 / 星光金配色；位于店内右上墙面、书架上方，悬停显示金色虚线框、提示与轻微晃动。
- **番剧封面**：6 张 60×80 像素网格原创封面，统一使用网站色板与硬边像素块，不直接使用官方版权图；弹窗沿用奶油底、3px 墨边与硬阴影的像素卡片规范，带 ON AIR 指示与 CH.01–06 频道标签。
- **邮箱与信纸**：复古信封 / 信纸 / 邮票视觉，沿用同一套边框、阴影与 DotGothic16 像素字体。
- **房间与照片**：房间背景按独立场景原比例展示；日常记录与照片墙使用拍立得相框与真实照片，不对真实照片添加像素化滤镜。
- **部署产物**：`Assignment5/` 中的 `index01.html`（作品集）与 `index02.html`（个人简介）与首页共享同一套设计令牌与组件，不引入第二套视觉风格。

## 10. 无障碍规范

- 首屏提供「跳至主要内容」`.skip-link`。
- 所有可点击元素为原生 `button` / `a`，图标按钮带 `aria-label`。
- 全局 `:focus-visible` 金色 3px 外描边。
- 弹窗：`role="dialog"`、`aria-modal="true"`、`aria-labelledby`，Esc 关闭，打开时锁定页面滚动，关闭后恢复焦点。
- 个人简介的专业技能区使用 `role="list" / listitem` 的四个图标卡片（剪辑、设计、策划、拍摄），只做展示不做详情展开。
- 尊重 `prefers-reduced-motion`；正文对比度满足深蓝字 + 奶油底。
- 鼠标：全站默认使用像素箭头（`html { cursor: url(data:image/png...) 0 0, auto }`）；按钮、链接、热点使用带金色四角星的像素指针（`!important` 覆盖组件内 `cursor: pointer`）；拖拽 FIN 时沿用像素指针；绘图画布保留十字准星、文本输入保留文本光标；触屏设备不依赖光标样式。
