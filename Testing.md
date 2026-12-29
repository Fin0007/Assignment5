# 测试与迭代记录 · Testing

> 记录时间：2026-12-28　测试对象：FIN's Art Shop（v2.0）
> 方法：无头 Microsoft Edge（Chromium）+ Chrome DevTools Protocol 自动截图 / 点击冒烟 + 图片局部放大检查 + 人工查看截图；辅以本地 HTTP 探测外链部署状态。

## 1. 测试环境

| 项目 | 配置 |
| --- | --- |
| 浏览器 | Microsoft Edge 无头模式（`--headless=new`），CDP 端口 9238–9240（本轮） |
| 视口 | 桌面 1440×900；移动端 390×844（`mobile: true`） |
| 运行地址 | Vite dev server `http://127.0.0.1:5188/`；本地静态服务模拟 `http://127.0.0.1:5191/Assignment5/`；离线文件 `file:///…/FINs-Art-Shop.html` |
| 状态预设 | `localStorage['fin-shop-welcomed']='1'` 跳过欢迎弹窗；测试前清空 `fin-look` / `fin-environment` |
| 放大检查 | 截图用 `sharp.extract + resize(nearest, 2~3x)` 放大角色、猫、邮箱区域逐像素查看 |
| 控制台监控 | 监听 CDP `Runtime.exceptionThrown` 与 `Runtime.consoleAPICalled(type=error)` |

## 2. 功能用例与结果

| 编号 | 用例 | 步骤 | 预期 | 结果 |
| --- | --- | --- | --- | --- |
| T01 | 店外首屏 | 1440×900 打开首页 | 场景比例正常、名片在左、作品条可见、无报错 | ✅ 通过（截图 desk-front） |
| T02 | 欢迎弹窗跳过 | 预设 `fin-shop-welcomed=1` 刷新 | 不再弹欢迎框 | ✅ 通过 |
| T03 | 推门进店 | 点击 `.shop-door` 等 1.5s | 擦除转场后进入店内，角色与家具可见 | ✅ 通过（截图 desk-interior） |
| T04 | 幽灵互动 | 点击 `.fin-ghost-button` | 幽灵切换到欢呼姿态 + 气泡，FIN 有反馈 | ✅ 通过（截图 c-front-ghost，控制台 0 报错） |
| T05 | 白猫互动 | 点击 `.storefront-cat .cat-button` | 猫切换开心招手 + 爱心 + Meow 气泡 | ✅ 通过（截图 c-front-happy） |
| T06 | 白猫打盹 | 无操作等待约 9 秒 | 猫切换蜷睡姿态，显示 zzz 动画文字 | ✅ 通过（截图 c-front-sleep） |
| T07 | 邮箱热区 | 给 `.mailbox-hotspot` 加调试描边截图 | 高亮框完整套住原画中的蓝色邮箱 | ✅ 通过（截图 desk-front-mailbox + 放大 zoom-mailbox） |
| T08 | 鼠标操作 | 切换场景后用 `el.click()` 触发各入口 | 事件正常触发、无异常 | ✅ 通过（注：拖拽换装在此前迭代中已用 Pointer 事件实测可用） |
| T09 | 衣柜换装 | 点击 `.hotspot-wardrobe` → 选第 5 套 → 确认 | 预览切换为 Cosplay，确认后店内 FIN 换装并出现 Toast | ✅ 通过（截图 desk-wardrobe、desk-wardrobe-cosplay、desk-interior-cosplay） |
| T10 | 移动端店外 | 390×844 打开首页 | 无横向溢出，底部导航固定，场景可横向滑动 | ✅ 通过（截图 m-front） |
| T11 | 移动端进店与衣柜 | 点击 Enter Shop → 打开衣柜 | 布局正常、5 套服装网格可点 | ✅ 通过（截图 m-interior、m-wardrobe） |
| T12 | 离线单文件 | CDP 打开桌面 `FINs-Art-Shop-新版.html` | 所有图片 `naturalWidth > 0`，控制台 0 报错，页面可交互 | ✅ 通过（ghost 272×232、cat 359×350、fin 480×600 等全部加载） |
| T13 | 外链状态 | `Invoke-WebRequest` 探测 | Assignment1 正常 200；Assignment5 待部署 | ⚠️ Assignment1 = 200；Assignment5 = 404（未部署，已在文档中标注） |
| T14 | 店主像素换装系统 | 店内点击 WARDROBE 衣帽间 → 切换 5 个分类 → 点击服装/发饰/配件 → 保存/取消/恢复默认/返回 | 5 个分类与全部服装、发饰、特殊配件可预览；保存后场景与本地存储同步；取消预览与返回不保存；恢复默认可生效 | ✅ 通过（截图 wardrobe-default / preview-academy / preview-work-full / reopen-saved） |
| T15 | 换装持久化与分层兼容 | 保存工作围裙装 + 蝴蝶结发带 + 小幽灵胸针后刷新；测试点击 FIN、幽灵、拖拽换装、Sky Hop、欢迎弹窗、个人简介、离线单文件 | 刷新后造型保持；各场景同一形象；姿势动画与拖拽正常；小游戏无 404；旧 `fin-outfit` 记录兼容 | ✅ 通过（0 控制台报错、0 资源失败；移动端 390×844 无横向溢出） |
| T16 | 动态天气与昼夜系统 | 顶部环境面板手动切换 4 个时间 × 4 种天气；检查店外/店内光照、粒子、猫咪与文案 | 早晨/白天/黄昏/夜晚色调正确；夜晚暖光、雨天/雪天粒子与积雪；雨雪天猫在店内；手动状态刷新后保持；简化特效与自动时间可用 | ✅ 通过（截图 20–26；声音开关不受天气切换影响） |
| T17 | 房间入口移除与回归 | 检查店内房间门牌条与布局；验证换装入口、离线单文件天气持久化 | 房间入口不再显示；店内场景放大铺满首屏；换装入口仍可用；离线单文件分层与天气正常 | ✅ 通过（0 控制台报错、0 资源失败） |
| T18 | 整体整合全链路（桌面 + 移动端） | 门口进店 → 书架弹窗 → ROOMS 目录 → 作品展览室/画框详情 → 照片室/放大/切图 → 衣帽间换装保存 → 返回店铺确认造型 → 夜晚+雨天 → 成长档案室/时间线详情 → 返回首页 → 刷新 | 全流程无功能冲突；造型、天气、场景状态保持；桌面与 390×844 均无横向溢出、弹窗完整、0 报错 | ✅ 通过（截图 i01–i21；0 控制台报错、0 失败请求、0 404） |
| T19 | 性能与部署兼容 | 统计首屏与分房间资源；检查 WebP/懒加载/Base64/监听；本地静态服务模拟 `/Assignment5/` 全部文件；离线单文件全流程 | 首屏不预载房间/小游戏资源；75 个素材全为 WebP；子路径 0 404、无根绝对路径；离线单文件 75 素材全部内联可用 | ✅ 通过（首屏 4 张图约 616KB；`/Assignment5/` 121 请求全部 200；离线 0 报错） |
| T20 | GitHub Pages 部署包压缩 | 对 25 个精灵/飞行图集做 WebP q92（alpha 无损）重编码，归档原无损文件，添加 `.nojekyll`，重建 dist / 单文件 / zip 并回归 | 体积明显下降且精灵清晰度无可见劣化；子路径与离线全流程通过 | ✅ 通过（public/assets 4.58MB；dist 5.05MB；zip 4.72MB；单文件 6.58MB；0 报错 / 0 404） |
| T21 | 门口邮箱 MAILBOX 交互与邮件流程 | 桌面/移动端检查邮箱外观、悬停晃动、点击打开动画、信封提示；验证封面 → 信纸 → 校验/格式/蜜罐 → 失败保留 → 双击防重 → 服务端确认后成功动画 → 频率限制 | 邮箱像素风与 MAIL 标注清晰；仅在服务端确认后显示 `Your letter has been delivered!`；失败保留内容；移动端弹窗完整、无横向溢出 | ✅ 通过（CDP 拦截 mock 端点验证，未真实发信；生产预览 + 离线单文件均通过，0 报错） |
| T22 | 邮箱接入后的全站回归与部署兼容 | 重新构建 dist / 单文件 / zip；回归五房间、换装、天气、时间线；`/Assignment5/` 子路径与离线单文件验证 | 原有功能无冲突；80 个部署文件全部 200；离线 76 个素材全部内联 | ✅ 通过（127 个请求全部 200、0 404；离线 0 报错；邮箱精灵正常加载） |
| T23 | 联系方式展示 | 在首页名片、个人简介弹窗、简介页脚、邮箱封面与 info.md 加入电话 17729480826 与邮箱 3020920354@qq.com；检查 tel:/mailto: 链接、桌面/移动端布局与横向溢出 | 所有入口可点击且链接正确；桌面与 390×844 均无溢出、文字不遮挡；重新构建后子路径与离线单文件 0 报错 | ✅ 通过（桌面/移动端截图与 DOM 校验；135 个子路径请求全部 200，0 404） |
| T24 | 换装配件按服装对齐 | 在衣帽间逐套切换蓝白制服 / 学院风 / 游戏风 / 工作围裙 / 星空风 / Cosplay，搭配圆框眼镜、蝴蝶结发带、星光发箍、小幽灵胸针、星光小翅膀，检查预览与多姿态（idle/wave/happy/walk） | 眼镜贴合各服装眼位、胸针对齐胸口/围裙/礼服、发箍按头宽缩放、蝴蝶结与翅膀不偏移；保存与刷新保持 | ✅ 通过（浏览器预览截图 w01–w06 + 多姿态对照图；保存后各场景同步，0 报错） |
| T25 | 复古电视机与 B 站追番 | 店内点击墙上电视机，检查悬停提示/晃动、弹窗 6 部番剧像素封面、每张卡片「进入 B 站详情页」与「全部追番」入口；真实鼠标点击卡片；桌面与 390×844 布局 | 电视与书架/作品墙热点不重叠；6 张封面加载正常且为统一像素风；点击卡片在当前页直接进入对应 B 站番剧详情页，底部入口进入空间追番列表；移动端两列无横向溢出 | ✅ 通过（真实点击后当前页跳转至 `ss1733` 罗小黑战记 B 站详情页；6 个 `ss` 链接与空间链接均为 200；生产构建与离线单文件均通过，0 报错） |
| T26 | GitHub Pages 部署文件夹 | 运行 `tools/build-github-folder.mjs` 生成 `Assignment5/`；本地静态服务挂载 `/Assignment5/` 访问 `index.html`、`index01.html`、`index02.html` 与全部 101 个文件；桌面与 390×844 检查 | 首页正常；`index01.html` 直接打开作品集、`index02.html` 直接打开个人简介，关闭后回到首页；移动端无横向溢出；101 个文件全部 200，0 报错、0 404 | ✅ 通过（101 个文件全部 200；index01 作品集 4 张封面加载、index02 含姓名/技能/电话/邮箱；桌面与 390×844 均正常，0 控制台报错） |

## 3. 迭代记录（问题 → 原因 → 修改 → 验证）

### 迭代 1 · 按参考版重构布局

- **问题**：初版信息分区零散，场景一角有文字框，需按参考版重新组织。
- **修改**：改为左侧 FIN 名片 + 横向顶部导航 + 右侧场景舞台 + 店外作品条；去掉框区文字，场景物品直接点击互动。
- **验证**：桌面 1440 与 390 移动端截图；390px 无横向溢出、导航按钮高度约 46–49px。

### 迭代 2 · 角色白边与脸部模糊

- **问题**：角色精灵放大后轮廓外有白边（检测到边缘纯白像素，alpha=255、亮度≈250），脸部糊在一起。
- **修改（第一版）**：`tools/enhance-sprites.mjs` 外部白边剥离（亮度 ≥226 且饱和度 ≤42，最多剥离 3 轮）并 4x 最近邻放大；去除白边像素 3663 个。
- **修改（第二版，最终）**：按 5 种风格重新生成角色初稿，`tools/process-generated-outfits.mjs` 去洋红底、去地线、去水印、切 4 姿态并输出 480×600 透明 PNG；最后统一把角色画布调整为 480×600 并更新场景定位。
- **验证**：放大截图 `zoom-fin` / `zoom2-fin` 显示轮廓为干净的深蓝描边、脸部线条清晰、无白边或粉边。

### 迭代 3 · 邮箱热区偏移

- **问题**：邮箱高亮选框位置偏右 / 偏上，没有套住邮箱。
- **原因**：`.mailbox-hotspot` 原坐标 `left 90% / top 58.5% / width 9.4% / height 33%` 未对齐原画。
- **修改**：按原画（775×423）邮箱实测 bbox x 672–740、y 264–369 换算并略留余量，改为 `left 86.2% / top 61.8% / width 9.8% / height 26.5%`。
- **验证**：调试描边截图 `zoom-mailbox` 确认选框完整覆盖邮箱。

### 迭代 4 · 门口背景中的猫重叠

- **问题**：参考店面原画里已画死一只猫，叠加可互动白猫后出现两只猫重叠。
- **原因**：原画素材烘焙了猫，仅靠前景覆盖无法消除。
- **修改**：`tools/clean-storefront.mjs` 备份原图后，用 11 块来自花台、门柱、台阶、人行道的纹理补丁覆盖原画中的猫；后续替换为 `storefront-hd.webp`。
- **验证**：放大截图 `zoom-cat` 显示门垫上只有一只可互动白猫，周围花台 / 台阶纹理自然，无重影。

### 迭代 5 · 换装改为按风格生成

- **问题**：原换装是配色变体，角色图来自同一套参考精灵，差异不够大；第一批生成把幽灵画进了角色图，与独立幽灵层冲突。
- **修改**：重新生成无幽灵的第二批四姿态角色图；处理时发现 academy / gaming 带深蓝地线、academy 姿态较高、starlight「开心」姿态较宽，于是：沿地线整行裁切、以 idle 身高为基准统一缩放、画布加宽到 480×600、同步更新 `.pixel-character` 比例与场景固定位、幽灵叠加层改为 `width 31% / top -5%`。
- **验证**：`outfits-preview.png` 拼图 20 个姿态全部干净；衣柜与场景截图确认 5 套均可预览、选择、应用。

### 迭代 6 · 小幽灵与白猫重做

- **问题**：幽灵与白猫还是低分辨率参考素材，和新的高清 FIN 风格不一致，幽灵叠在头顶偏小。
- **修改**：生成两姿态幽灵（常态、欢呼 + 金色星光）和三姿态白猫（趴卧、开心招手 + 爱心、蜷睡）；`tools/process-generated-companions.mjs` 抠底切分，输出 272×232、359×350、321×350、443×330 透明 PNG；同步更新 `.cat-wrap` 三种 mood 的 `--cat-ratio / --cat-h` 与幽灵宽度。
- **验证**：`companions-preview.png` 与放大截图 `zoom2-fin` / `zoom2-cat` 确认边缘干净、比例协调；交互截图确认开心与打盹状态正常。

### 迭代 38 · 生成可直接部署 GitHub Pages 的 Assignment5 文件夹

- **需求**：按课程项目文档要求生成可直接部署 GitHub 的文件夹：`assignment5/` 包含 `index.html`（首页）、`index01.html` / `index02.html`（二级页面），以及 Readme.md / Brief.md / PRD.md / Plan.md / Design.md / Skills.md / Agent.md / Handoff.md、简历信息 `info.md + photo`、4 个代表作链接等。
- **修改**：
  - `src/App.jsx`：新增二级页面入口支持 `getInitialEntry()`，读取 `window.__FIN_ENTRY__` 或 URL 参数 `?page=works|about|interior`，初始化时直接打开作品集 / 个人简介弹窗或店内场景，并跳过欢迎弹窗；关闭弹窗后继续浏览首页。
  - 新增 `tools/build-github-folder.mjs`：先复制 `dist/`（`index.html`、`assets/`、`.nojekyll`），再由构建后的 `index.html` 派生 `index01.html`（作品集）与 `index02.html`（个人简介），注入入口脚本与独立标题 / 描述；复制全部课程文档（`README.md → Readme.md`），并生成带 `PHOTO PLACEHOLDER` 标注的 `photo.jpg` 占位图（不冒充真实照片）。
  - `package.json` 新增 `npm run github` 脚本；同步更新 `README.md`、`Handoff.md`、`Brief.md`、`PRD.md`、`Plan.md`、`Design.md`、`Skills.md`、`Agent.md` 以反映 v2.0 功能与部署文件夹结构。
- **验证**：`Assignment5/` 共 101 个文件、5.32MB（含 83 个 WebP）；本地静态服务挂载 `/Assignment5/` 后 101 个文件全部 200；`index.html` 首页正常，`index01.html` 直接打开作品墙（4 张作品封面加载、关闭后回到店外），`index02.html` 直接打开个人简介（姓名 / 技能 / 电话 / 邮箱齐全）；桌面 1440×900 与移动端 390×844 均无横向溢出，控制台 0 报错、0 404。

### 迭代 37 · 换装配件按服装对齐 + 店内复古电视机与 B 站追番

- **问题**：
  1. 发饰与特殊配件统一叠在 480×600 画布固定位置，但 6 套服装角色的头型、眼位、肩线与胸口位置不同，切换服装后眼镜、胸针、发箍、蝴蝶结与翅膀出现错位。
  2. 店内缺少追番展示入口，希望增加一台与网站风格统一的电视机，挑选 B 站追番的若干部番剧，点击可进入对应 B 站详情页。
- **修改**：
  - `src/data/wardrobe.js`：为 `ribbon`、`star-band`、`glasses`、`ghost-pin`、`star-wings` 增加 `anchor`（配件层缩放锚点）与 `adjust`（按服装 id 配置 `dx/dy/scale`）；`work` 围裙装按 `work` 单独配置胸针位置。
  - `src/components/FinSprite.jsx`：新增 `layerStyle()`，将 480×600 画布像素偏移换算为百分比 `translate`，以配件 `anchor` 为 `transform-origin` 应用 `scale`；后层翅膀、前层胸针、发饰/眼镜层均接入。
  - 新增 `src/data/anime.js`：从用户 B 站追番列表（`vmid=400880890`）中挑选 6 部：罗小黑战记（ss1733）、间谍过家家（ss41410）、孤独摇滚！（ss43164）、魔女之旅（ss34412）、时光代理人 第三季（ss105212）、百变小樱（ss3756），并配置空间追番列表链接 `https://space.bilibili.com/400880890/bangumi`。
  - 新增像素素材：`public/assets/props/tv.webp`（80×66 像素网格复古电视，含天线、星空屏幕与控制面板）；`public/assets/anime/*.webp` 6 张 60×80 像素网格原创封面（无损 WebP，沿用网站蓝 / 奶油 / 浅紫 / 星光金配色，未使用官方版权图）。
  - 新增 `src/components/AnimeTV.jsx` 与 `src/styles-tv.css`：复古频道弹窗（ON AIR 指示、CH.01–06、3×2 桌面 / 2×3 移动网格），每张卡片带「进入 B 站详情页」标识，点击在当前页直接进入对应 B 站番剧详情页；底部提供「查看 FIN 的全部追番」入口（同样当前页跳转）；移动端无横向溢出、可纵向滚动。
  - `src/components/ShopInterior.jsx`：右上墙面书架上方新增 `.hotspot-tv` 按钮（悬停提示「追番 · TV」、轻微晃动），不与书架 / 作品墙热点重叠；`src/App.jsx` 注册 `tv` 弹窗；`src/styles.css` 引入 `styles-tv.css`；`tools/build-single-html.mjs` 追加 7 个内联素材。
- **验证**：
  - 衣帽间浏览器截图 `w01–w05`：学院风眼镜/胸针、游戏风眼镜/翅膀、工作围裙胸针/发箍、星空风蝴蝶结/胸针、Cosplay 眼镜/翅膀均对齐；多姿态对照图确认 idle / wave / happy / walk 下配件位置稳定。
  - 电视机：桌面截图 `t01` 显示位于右上墙面书架上方，与书架/作品墙无重叠；悬停动画 `tv-wiggle` 与提示正常；弹窗 6 张封面全部加载，6 个 `ss` 链接与空间链接正确且均为 200；真实鼠标点击首张卡片后当前页直接进入 `https://www.bilibili.com/bangumi/play/ss1733`（页面标题为「罗小黑战记」B 站详情页）；390×844 两列布局、无横向溢出。
  - 全链路回归：五房间、换装保存/刷新、天气昼夜、时间线、邮箱、联系方式全部通过；生产构建 0 报错、0 失败请求。
  - 部署验证：`/Assignment5/` 子路径 135 个请求全部 200、87 个文件全部 200、0 404；离线单文件内联 83 个 WebP，店内电视机与 6 张番剧封面加载正常、0 报错。

### 迭代 36 · 补充联系方式

- **需求**：将电话 `17729480826` 与邮箱 `3020920354@qq.com` 加入网站。
- **修改**：
  - `StoreFront.jsx`：首页左侧 FIN 名片新增 `.player-contact`，电话使用 `tel:17729480826`、邮箱使用 `mailto:3020920354@qq.com`，均为真实可点击链接。
  - `AboutMe.jsx`：个人简介资料卡新增 `.profile-contact` 电话/邮箱卡片；简介页脚 `.profile-links` 增加电话与邮箱链接。
  - `Mailbox.jsx`：信封封面底部新增「也可以直接联系 FIN」电话与邮箱链接。
  - `styles-scenes.css`、`styles-modals.css`、`styles-mailbox.css`、`styles-responsive.css`：新增联系方式样式与移动端两列/自适应布局。
  - `info.md`：联系方式补充电话与邮箱。
- **验证**：桌面 1440×900 与移动端 390×844 截图及 DOM 检查通过；所有 `tel:` / `mailto:` 链接正确；无横向溢出、无控制台报错；重新构建 dist / 单文件 / zip 后 `/Assignment5/` 子路径 135 个请求全部 200、0 404，离线单文件 0 报错。

### 迭代 35 · 门口邮箱 MAILBOX 邮件投递系统

- **需求**：在店铺门口增加可交互的复古像素邮箱，标注 MAIL，悬停轻微晃动、点击打开动画、小信封提示；点击后打开复古信纸/信封/邮票风格写信窗口（WRITE A LETTER / SEND LETTER / CANCEL），使用静态网站可用的邮件表单服务真实发送到 `3020920354@qq.com`。
- **实现**：
  - 新增像素邮箱精灵 `public/assets/props/mailbox.webp`（64×96 像素网格、无损 WebP，含 MAIL 铭牌、投信口信纸、金色星星），替换原背景邮箱位置并完整覆盖；悬停播放 `mailbox-shake`，点击播放 `mailbox-open` 后打开弹窗；右上角小信封提示带浮动动画；兼容 `prefers-reduced-motion`。
  - 新增 `src/components/Mailbox.jsx`：封面信封视图（WRITE A LETTER / CANCEL）、复古信纸表单（昵称、联系邮箱、主题、正文）、发送中状态、投递成功动画（`Your letter has been delivered!`）、错误提示与内容保留；成功动画只在服务端确认成功后挂载。
  - 新增 `src/data/mailbox.js`：邮件服务配置、字段校验、频率限制（60 秒冷却、10 分钟最多 3 封，仅保存时间戳）、蜜罐字段（`_gotcha` / `_honey`）、15 秒超时、Formspree / Formsubmit.co 双服务支持。默认使用免注册的 Formsubmit.co 端点；推荐注册 Formspree 后把 endpoint 填入 `formspreeEndpoint` 或 `.env.local` 的 `VITE_MAILBOX_ENDPOINT`。前端不包含任何邮箱密码、SMTP 密码或私密密钥。
  - `src/styles-mailbox.css`：邮箱交互、信纸/信封/邮票、移动端单列布局与完整弹窗适配；`StoreFront.jsx` 接入打开动画；`App.jsx` 注册 `mailbox` 弹窗；`tools/build-single-html.mjs` 内联 `props/mailbox.webp`。
- **验证**（通过 CDP 拦截 `formsubmit.co` 请求返回 mock 响应，未向真实邮箱发送测试信）：
  - 桌面：空表单校验（昵称/邮箱/正文）、邮箱格式错误、蜜罐拦截、服务端 500 失败保留全部输入、延迟 600ms 响应下双击只发 1 次请求、发送中按钮禁用且不提前出现成功动画、服务端确认后显示 `Your letter has been delivered!`、成功后再写触发 60 秒频率限制且不发请求。
  - 请求体检查：包含 `nickname / email / _replyto / subject / message / _subject / _template / _captcha / _honey`，URL 为 `https://formsubmit.co/ajax/3020920354@qq.com`。
  - 动画：悬停 `mailbox-shake` 与点击 `mailbox-open` / 信封飞出动画均实际运行；`prefers-reduced-motion: reduce` 下关闭。
  - 移动端 390×844：店铺横向滑动到右侧后邮箱 93×137px 可见可点；封面与信纸弹窗完整显示（信纸 `scrollHeight = clientHeight = 702`），SEND LETTER / CANCEL 均完整在视口内，无横向溢出。
  - 回归与部署：生产预览全站回归 0 报错；`/Assignment5/` 下 80 个文件全部 200、127 个请求 0 404；离线单文件 76 个素材全部为 WebP data URI，邮箱弹窗与发送流程 0 报错。
  - 构建体积：dist 5.07MB / 80 文件；zip 4.73MB；单文件 6.61MB（内联 76 个素材）。

### 迭代 34 · GitHub Pages 部署包二次压缩

- **需求**：把项目压缩优化成可直接部署 GitHub Pages 的文件。
- **修改**：
  - 对 `public/assets/sprites/flight/`（5 张）与 `public/assets/sprites/outfits/{daily,academy,starlight,gaming,cosplay}/`（20 张）共 25 个精灵图重新编码为 WebP `quality: 92`、`alphaQuality: 100`、`effort: 6`；透明通道保持无损，避免白边或锯齿；原无损 WebP 归档到 `archive/assets-webp-lossless/`（未删除）。背景、房间、插画、真实照片与占位图保持原样，确保清晰度不受影响。
  - 新增 `public/.nojekyll`，随构建复制到 `dist/`，避免 GitHub Pages 的 Jekyll 处理并加快部署。
- **体积结果**：
  - `public/assets`：7.47MB → **4.58MB**（75 个 WebP）。
  - `dist/`：7.94MB → **5.05MB**（79 个文件，含 `.nojekyll`）。
  - `FINs-Art-Shop-上传包.zip`：7.61MB → **4.72MB**。
  - `FINs-Art-Shop.html`：10.43MB → **6.58MB**（6738KB，内联 75 个素材）。
- **验证**：
  - 生产构建（`vite preview`）桌面 1440×900 与移动端 390×844 全链路回归通过，0 控制台报错、0 失败请求、0 404；截图检查 FIN 脸部、发丝、围裙、蝴蝶结发带边缘清晰，无可见压缩劣化。
  - 本地静态服务 `/Assignment5/`：`dist/` 79 个文件逐个请求全部 200；浏览器全流程 123 个请求全部在 `/Assignment5/` 下，0 404，无根绝对路径资源。
  - 离线单文件：75 个素材全部为 `data:image/webp;base64`，进店、房间目录、展览室、照片室、时间线全流程 0 报错。
  - 对比裁剪图（原始 vs q92/q90）确认精灵、场景与插画无可见差异；最终选用 q92 并在归档目录保留无损版本以便回退。

### 迭代 33 · 整体整合、视觉与移动端回归、性能与部署兼容（提示词 6）

- **需求**：不重做功能，检查房间探索、照片墙、换装、天气昼夜与成长时间线之间的协作；统一视觉与移动端体验；重点优化加载性能；确保 `/Assignment5/` 子路径部署与离线单文件可用。
- **房间入口折中方案**：此前按用户要求移除底部五扇房间门牌条，但本轮需验证五个房间入口。新增紧凑的 `.room-directory-button`（`ROOMS · 房间入口`）位于店内说明下方，点击打开 `RoomDirectory` 像素风目录弹窗（`modal='rooms'`），内含 5 个房间卡片，点击即进入对应房间；原有房间场景、返回按钮与数据未改动，不恢复拥挤的底部五门条。
- **新增/修改文件**：
  - 新增 `src/components/RoomDirectory.jsx`；`src/App.jsx` 注册 `modal === 'rooms'`；`src/components/ShopInterior.jsx` 增加房间入口按钮；`src/styles-rooms.css` 追加目录按钮/弹窗/卡片样式；`src/styles-scenes.css`、`src/styles-responsive.css` 调整 `.interior-stage` 高度公式为首屏说明与房间按钮留出空间。
  - `FinSprite.jsx`：`blink` 姿态映射到 `idle`（原 `blink.png` 与 `idle` 相同，去掉重复请求），装饰性精灵增加 `loading="lazy"`、`decoding="async"`；`Cat.jsx`、`PixelCharacter.jsx`、`StoreFront.jsx`、`ShopInterior.jsx`、`FlightGame.jsx`、`App.jsx`、`src/data/wardrobe.js` 全部素材路径改为 WebP；`tools/build-single-html.mjs` 内联清单改为 75 个 WebP；`tools/build-wardrobe-layers.mjs` 输出无损 WebP。
  - 资源整理：`public/assets` 从 24.90MB / 144 文件降至 **7.47MB / 75 文件且全部为 WebP**；61+ 个未被代码引用的旧素材归档至 `archive/assets-unused/`，转换前的 PNG 原图归档至 `archive/assets-png-originals/`（仅归档不删除）。
  - 性能细节：`index.html` 的 Google Fonts 改为 `media="print" onload="this.media='all'"` + `noscript` 异步加载，避免外部字体阻塞首屏，保留本地字体回退；源码中的 Base64 仅有 3 个像素鼠标光标与 1 个 SVG 噪点；离线单文件的内联 Base64 仅用于离线交付。
  - 检查确认：房间背景只在进入房间时挂载加载；MemoryWall / PhotoDiary / PortfolioGallery / 房间画框已有 `loading="lazy"`；`requestAnimationFrame` 仅 FlightGame 打开时运行；定时器仅 60s 自动时间、4.8s 眨眼、9s 猫咪打盹，均有 cleanup；依赖仅 `react`、`react-dom`、`lucide-react`。
- **验证结果**：
  - **桌面 1440×900 全链路**：门口进店 → 书架弹窗 → ROOMS 目录 → 作品展览室 → 点画框看 ProjectModal（标题、2 个外链）→ 返回 → 照片室 → 点拍立得放大（1/12 → 2/12）→ 关闭 → 返回 → 衣帽间 → 工作服装「工作围裙装」+ 发饰「蝴蝶结发带」→ 保存 → 返回店铺确认分层保留 → 切换「夜晚 + 雨天」→ 店外确认造型保留、猫咪在屋内避雨 → 成长档案室 → 点「好奇心收藏家」查看详情与标签 → 返回首页 → 刷新后造型与天气保持：**全部通过，0 控制台报错、0 失败请求、0 404**。
  - **移动端 390×844**：房间入口按钮 370×48px 完整可见；目录弹窗 374×684px 完整显示 5 张卡片；时间线房间横向滑动正常（scrollWidth 800 / clientWidth 370）；时间线详情弹窗、照片 lightbox、衣帽间弹窗均完整位于视口内；无横向溢出；换装保存按钮可点。
  - **性能实测**：生产构建 JS 356.70KB（gzip 111.70KB）、CSS 130.73KB（gzip 26.05KB）；首屏仅加载 4 张图片（约 616KB：店外背景 406KB、FIN 146KB、店门 35KB、幽灵 30KB），首屏 `rooms/*` 与 `flight/*` 加载数为 0；进入房间后才加载对应背景。
  - **部署兼容**：`dist/` 共 78 个文件（1 HTML + 1 JS + 1 CSS + 75 WebP），本地静态服务挂载 `/Assignment5/` 后逐个请求全部 200；浏览器全流程 121 个请求全部位于 `/Assignment5/` 下、0 404、无根绝对路径图片；页面引用均为 `./assets/...`。离线单文件 `FINs-Art-Shop.html`（10682KB）内联 75 个 WebP，`window.__ASSET_MAP__` 75 项全部为 `data:image/webp;base64`，全流程 0 报错。
  - **交付产物**：`dist/` 7.94MB；`FINs-Art-Shop-上传包.zip` 7.61MB（dist 根目录内容，可直接用于 GitHub Pages）；`FINs-Art-Shop.html` 10.68MB。

### 迭代 32 · 动态天气与昼夜系统 + 移除房间入口

- **需求**：增加像素风天气与昼夜系统（早晨 / 白天 / 黄昏 / 夜晚；晴天 / 阴天 / 雨天 / 雪天），根据本地时间自动切换并提供手动按钮；影响店外背景、天空、窗户光线、店内灯光、环境装饰与雨雪粒子；夜晚有温暖室内灯光；雨天猫咪待在屋内；轻量 CSS 动画、柔和过渡、低性能简化、手动状态持久化；不得影响原有声音/音乐逻辑。另按用户要求移除店内「房间入口」门牌条。
- **移除房间入口**：
  - `ShopInterior.jsx` 移除 `room-door-strip` 五扇房间门及 `rooms` / 图标依赖，说明文案改为「点击物品探索，拖动 FIN 到衣柜换装」；`styles-rooms.css` 与 `styles-responsive.css` 移除房间入口相关样式。
  - 店内舞台宽度从 `calc((100dvh - 278px) * 1.6241)` 调整为 `calc((100dvh - 205px) * 1.6241)`（≤920px 为 `-195px`），移除门牌后场景放大铺满首屏；`RoomScene` 等房间代码与数据保留但不再有可见入口。
- **新增/修改**：
  - 新增 `src/data/environment.js`：4 个时间阶段（早晨 05–11、白天 11–17、黄昏 17–20、夜晚 20–05）、4 种天气、`getAutoTime`、`getRandomWeather`、`loadEnvironment / saveEnvironment`；`localStorage` key `fin-environment` 保存 `{ timeOverride, weatherOverride, simplified }`，`null` 表示自动/随机。
  - 新增 `src/components/EnvironmentLayer.jsx`：纯 CSS 分层（4 个时间层 + 4 个天气层交叉淡入），渲染像素太阳/月亮、星空、像素云、室内窗外天空、暖光层、地面湿润/积雪与雨滴/雪花粒子；粒子使用 `transform` 动画与 CSS 变量，完整模式最多 46 个、简化模式 16 个；不加载任何视频或 GIF。
  - 新增 `src/components/EnvironmentControl.jsx`：顶栏环境按钮（显示当前时间 · 天气）与像素面板，包含 4 个时间按钮、恢复自动时间、4 个天气按钮、随机天气、简化特效开关；面板支持点击外部/Escape 关闭，移动端固定全宽浮层。
  - 新增 `src/styles-environment.css` 并接入 `styles.css`：时间段/天气段色调、场景滤镜、窗户光线、室内外暖光（夜晚/黄昏/阴雨天自动亮起，`mix-blend-mode: screen`）、云朵/星空/太阳月亮、雨雪粒子、地面积雪、简化与 `prefers-reduced-motion` 适配；所有切换使用 0.8–0.9s opacity/filter 过渡。
  - 修改 `src/App.jsx`：新增 `timeOverride / weatherOverride / simplified / autoTime / randomWeather` 状态；每分钟及页面回到前台时更新自动时间；手动选择持久化；根节点增加 `time-* weather-* env-simplified` 类；把环境参数传给 `Navigation / StoreFront / ShopInterior / RoomScene`；环境切换不调用 `playSound`，不触碰 `sound` 状态与 Web Audio 逻辑。
  - 修改 `StoreFront.jsx`：雨/雪天不渲染店外猫咪（猫咪在屋内），说明文案根据天气/时间变化；接入 `EnvironmentLayer`。
  - 修改 `ShopInterior.jsx`：接入 `EnvironmentLayer`，文案根据雨雪/夜晚/黄昏变化；猫咪始终在屋内。
  - 修改 `RoomScene.jsx`：接入 `EnvironmentLayer`（房间场景保留）。
  - 修改 `Navigation.jsx`：在 `top-actions` 中接入 `EnvironmentControl`。
- **验证**（无头 Edge 1440×900 / 390×844，dev 与离线单文件）：
  - 4 个时间阶段在店外与店内的色调、太阳/月亮、窗户光线、夜晚暖光均正常；夜晚不是简单压暗：店外橱窗、招牌、路灯、地面暖光与室内吊灯/书架/桌面暖光清晰可见。
  - 晴天/阴天/雨天/雪天可手动切换；雨天与雪天店外猫咪隐藏、店内猫咪保留，说明文案提示「小猫在屋里避雨/取暖」；雨滴、雪花、地面积雪、云层可见。
  - 手动选择「黄昏 + 雨天」刷新后保持；恢复自动时间与本地小时一致（本次测试环境为黄昏）；随机天气按钮可重新随机；简化特效开关可减少粒子（46→16）并持久化。
  - 开启声音后切换时间与天气，声音按钮状态保持不变，无音频报错；天气切换不调用声音逻辑。
  - 店内房间入口已完全移除（桌面与移动端 `roomEntry=false`），场景与说明在 1440×900 首屏内完整显示；换装热点仍正常。
  - 移动端 390×844 环境按钮为图标模式，面板宽 370px、无横向溢出；店内夜景与猫咪正常。
  - 离线单文件 `FINs-Art-Shop.html` 天气/昼夜与换装分层素材均正常，控制台 0 报错、0 资源失败。

### 迭代 31 · 店主像素换装系统（分层 Sprite + 像素 RPG 装备界面）

- **需求**：保留原店主 FIN 的形象、比例、发型与像素风格，增加 WARDROBE 衣帽间换装界面；分类为默认服装 / 日常服装 / 工作服装 / 特别主题服装 / 发饰和配件；支持点击预览、保存、恢复默认、取消预览、退出保持、重开读取；兼容现有动画与各场景形象；优先分层 Sprite（人物基础层、服装层、发饰层、特殊配件层）。
- **现有素材分析与适配方案**：
  - 现有 5 套 `public/assets/sprites/outfits/{daily,academy,starlight,gaming,cosplay}/{idle,blink,wave,happy,walk}.png` 均为 480×600 RGBA，但属于「人物基础 + 服装」合并立绘，无法直接无损拆分身体与服装。
  - 因此保留原有 25 张立绘与全部动画不动，作为「人物基础 / 服装合并层」；新增同画布 480×600、透明背景、统一左上角锚点的独立层，用绝对定位叠放在同一 4:5 容器中，避免位置偏移、比例变化或部件错位。后续如替换为真正拆分的基础身体层，只需按相同画布尺寸替换对应层文件。
- **修改**：
  - 新增 `src/data/wardrobe.js`：服装分类、服装列表、发饰/特殊配件分组、默认造型、`normalizeLook / loadLook / saveLook / getFlightOutfit`；`fin-look` 保存 `{ outfit, accessory, special }`，同时写入 `fin-outfit` 兼容旧版本（旧值 `starry → starlight`）。
  - 新增 `src/components/FinSprite.jsx`：分层渲染组件，统一叠放顺序为「后层配件（翅膀）→ 基础/服装合并层 → 服装覆盖层（围裙）→ 前层配件（胸针）→ 发饰/眼镜」。
  - 新增 `tools/build-wardrobe-layers.mjs`：用 sharp + 像素 SVG 生成 6 张 480×600 透明分层 PNG 到 `public/assets/sprites/layers/`：`work-apron.png`、`acc-ribbon.png`、`acc-star-band.png`、`acc-glasses.png`、`acc-ghost-pin.png`、`acc-star-wings.png`；可在脚本中调整坐标后重新生成，或直接替换同名文件。
  - 重写 `src/components/Wardrobe.jsx`：像素 RPG 装备界面，包含店主预览区（立绘、已装备服装/发饰/配件）、5 个分类标签、服装/配件选择区、保存状态提示、恢复默认造型、取消预览、返回、保存造型按钮；支持已保存标签与试穿中高亮。
  - 修改 `src/components/PixelCharacter.jsx`：接入 `FinSprite` 并传递 `accessory / special`；拆分动画计时器清理逻辑，修复点击后姿势与气泡计时器被 effect cleanup 清除、无法自动回到 idle 的问题。
  - 修改 `src/App.jsx`、`StoreFront.jsx`、`ShopInterior.jsx`、`RoomScene.jsx`、`AboutMe.jsx`：状态由单一 `outfit` 升级为 `look`；店外、店内、房间、欢迎弹窗、店长名片头像、个人简介头像同步当前造型；Sky Hop 通过 `getFlightOutfit` 将工作围裙装映射到 `daily` 飞行精灵表，避免 404；店内热点提示改为「衣帽间 · WARDROBE」。
  - `src/styles-scenes.css`、`src/styles-modals.css`、`src/styles-responsive.css`：新增分层容器、像素 RPG 装备界面与桌面/移动端适配；单文件离线清单 `tools/build-single-html.mjs` 加入 6 张分层素材（共 82 个内联素材）。
- **验证**（无头 Edge 1440×900 / 390×844，dev 与离线单文件）：
  - 5 个分类与全部服装/发饰/配件卡片可点击预览；预览层顺序、坐标与 480×600 尺寸正确；工作围裙、蝴蝶结发带、星光发箍、圆框眼镜、小幽灵胸针、星光小翅膀在 5 套服装与 wave/happy 姿势下均无错位。
  - 点击可爱学院风 → 取消预览恢复已保存造型；工作围裙装 + 蝴蝶结发带 + 小幽灵胸针 → 保存后弹窗关闭、Toast 提示、`fin-look` 与 `fin-outfit` 写入、店内 FIN 分层同步。
  - 刷新页面后店外 FIN、名片头像、欢迎弹窗、个人简介头像均保持已保存造型；重新打开衣帽间显示「已保存」标签与 `SAVED` 状态。
  - 恢复默认造型 → 预览回到蓝白制服/无配件 → 保存后写回默认；选择星空风后点「返回」不保存，店内造型不变。
  - 点击 FIN 姿势在约 1 秒后自动回到 idle、气泡约 3.2 秒后消失；幽灵互动、拖拽 FIN 到衣柜打开换装界面正常；工作围裙装下打开 Sky Hop 正常、无 404；旧 `fin-outfit=starry/academy` 兼容正常。
  - 移动端 390×844：衣帽间单列布局，预览区、5 个分类标签（3+2 且末项铺满）、选择区与 2×2 按钮无横向溢出；可切换发箍 + 翅膀并保存。
  - 离线单文件 `FINs-Art-Shop.html`（82 个素材）：分层素材全部以 data URI 加载（480×600），保存/刷新持久化正常，控制台 0 报错、0 资源失败。

### 迭代 30 · MEMORY ROOM 个人记忆照片墙系统

- **需求**：将 MEMORY ROOM 升级为完整的像素风个人记忆收藏室，支持 DAILY / PHOTOGRAPHY / COSPLAY / MEMORY 四个分类，拍立得照片墙、分类筛选、点击放大、上一张 / 下一张、关闭返回；建立独立照片数据结构，缺失照片使用清晰占位素材，不编造个人经历；独立 WebP 文件、缩略图懒加载、放大才加载原图。
- **修改**：
  - 新增 `src/data/memoryPhotos.js`：独立照片配置，每条包含 `id / category / title / date / description / src / thumb / placeholder`；DAILY 复用已有 6 张真实日常照片，PHOTOGRAPHY / COSPLAY / MEMORY 各 2 张明确标注的占位素材。
  - 新增 `src/components/MemoryWall.jsx`：像素分类标签（ALL + 4 分类）、拍立得照片墙、轻微旋转与悬停浮起、点击缩放动画、通过 Portal 渲染的全屏放大预览（完整照片、标题、日期、描述、上一张 / 下一张、键盘 ←/→/Esc、触摸滑动、点击空白处关闭、返回照片墙按钮、占位提示）。
  - 新增 `tools/build-memory-assets.mjs`：用 sharp 由现有日常照片生成 360px 宽 WebP 缩略图，并生成 6 张带清晰标注的占位 WebP（完整图 + 缩略图），全部输出到 `public/assets/memory/` 与 `public/assets/memory/thumbs/`。
  - `src/components/RoomScene.jsx`：MEMORY ROOM 渲染 `MemoryWall`；移动端照片墙初始滚动到左侧分类标签。
  - `src/data/rooms.js`：MEMORY ROOM 改为 `photoWall: true`，更新房间介绍与操作提示。
  - `tools/build-room-scenes.mjs`：重新绘制记忆室背景为「木轨分类栏 + 软木记忆板 + 沙发 / 相册桌 / 盆栽」，移除固定照片阴影，改由动态照片墙覆盖；`src/data/roomLayouts.json` 移除旧照片固定坐标。
  - `src/styles-rooms.css`、`src/styles-responsive.css`：照片墙、分类标签、拍立得、放大预览及移动端样式。
  - `tools/build-single-html.mjs`：单文件离线清单加入当前占位图与缩略图（后续新增大量真实照片不建议加入单文件清单，主站使用独立文件）。
- **验证**（无头 Edge 1440×900 / 390×844）：
  - 桌面端 MEMORY ROOM 默认显示 12 张拍立得（6 真实 + 6 占位），分类标签 5 个（ALL + 4 分类）；筛选结果：DAILY 6 张、PHOTOGRAPHY 2 张、COSPLAY 2 张、MEMORY 2 张、ALL 12 张。
  - 点击第 1 张打开放大预览，显示完整照片（1049px 原图）、标题、日期、描述、`1 / 12`；下一张与键盘 → 正常切换；Esc 关闭返回照片墙；分类筛选状态在关闭后保留。
  - 占位照片放大后显示「占位素材 · 待替换成你的照片」与替换路径提示。
  - 性能：进入照片墙仅请求 12 张 `assets/memory/thumbs/*.webp` 缩略图；点击放大后才按需请求对应 `assets/photos/daily-*.webp` 或 `assets/memory/placeholder-*.webp` 原图。
  - 移动端 390×844：照片墙 12 张显示、ALL / DAILY 分类标签可见、可横向滑动；放大预览卡片宽 370px，关闭 / 上一张 / 下一张按钮可见，返回照片墙正常；控制台 0 报错。

### 迭代 29 · 增加店铺房间探索系统（2.0）

- **需求**：在现有店铺结构上增加 5 个可进入的独立房间：PORTFOLIO GALLERY 作品展览室、MEMORY ROOM 个人记忆照片室、ART STUDIO 创作工作室、WARDROBE 店主衣帽间、TIMELINE ROOM 成长档案室；保持像素风、可返回主店铺、移动端可用、不一次性加载所有房间素材。
- **修改**：
  - 新增 `src/data/rooms.js`（房间元数据、房间热区与成长档案内容）和 `src/data/roomLayouts.json`（背景家具与点击热区共用的百分比坐标）；新增房间只需补一条配置与一张背景图。
  - 新增通用组件 `src/components/RoomScene.jsx`：复用现有 `scene-stage`、`Modal`、`PixelCharacter`、`GameHud` 与 `navigate` 转场逻辑；房间内分别复用现有作品详情、日常记录大图、绘画画板、换装、档案详情弹窗。
  - `src/App.jsx`：`scene` 支持 `room-*` 房间场景；新增 `modalPayload` 支持从照片室直接定位到指定照片；记录店内横向滚动比例，返回主店铺时恢复；页脚版本更新为 v2.0。
  - `src/components/Navigation.jsx`：房间场景下 Shop 保持激活，顶部 Back 按钮返回主店铺。
  - `src/components/ShopInterior.jsx`：在场景下方新增「ROOMS · 房间入口」五扇像素小门，点击后使用原有像素擦除转场进入对应房间；保留原有全部热点与 FIN 拖拽换装。
  - `src/components/PhotoDiary.jsx`：支持 `initialPhotoId`，从记忆照片室点击照片可直接放大对应照片。
  - 新增 `tools/build-room-scenes.mjs`，用 sharp 生成 5 张 1032×636 像素风房间背景到 `public/assets/rooms/`（gallery / memory / studio / wardrobe / timeline），总大小约 98 KB；`tools/build-single-html.mjs` 素材清单同步加入 5 张房间背景。
  - 新增 `src/styles-rooms.css` 并在 `styles.css` 引入，`styles-responsive.css` 增加房间与房间入口的移动端适配；`styles-scenes.css` 微调 `.interior-stage` 宽度，保证桌面端房间入口完整显示在首屏内。
- **验证**（无头 Edge 1440×900 / 390×844，dev 与离线单文件）：
  - 店内 5 个房间入口全部可点击，转场后分别进入 5 个独立房间；每个房间门牌、介绍、返回主店铺按钮正常，返回后回到店内且 5 个入口仍在。
  - 房间内交互：展览室点击画框打开作品详情；记忆照片室点击第 4 张照片直接放大显示 `4 / 6`；创作工作室点击画架打开像素画室并可关闭；衣帽间点击衣橱打开换装且 FIN 形象显示；成长档案室点击档案卡打开详情弹窗。
  - 资源加载：进入展览室只请求 `rooms/gallery.webp` 与 4 张作品封面；进入记忆照片室只请求 `rooms/memory.webp` 与 6 张照片；其余房间背景仅在进入时请求，未同时加载。
  - 移动端：390×844 店内 5 个房间门牌完整显示可点；进入房间后自动居中横向滚动（scrollLeft 215），返回主店铺正常；控制台 0 报错、0 资源失败。

### 迭代 28 · 修正画架热点边框范围

- **问题**：用户反馈店内画架悬停虚线框范围不对。原 `.hotspot-easel` 为 `left 34% / top 57.5% / width 8.8% / height 29.5%`，只覆盖画布左侧一部分，漏掉画框右侧与下方支腿；同时 FIN 的透明留白区域与画架热点范围相邻，直接放大热点会互相拦截点击。
- **修改**：
  - `src/styles-scenes.css`：`.hotspot-easel` 改为 `left 33.5% / top 55.6% / width 16.3% / height 40.6%`，按背景原画中画架实物范围（顶部木夹、画框、两侧支腿、底部支腿）重新对齐；与作品墙、相机热点无重叠。
  - `.interior-fin` 由 `left 43%` 微调到 `46.5%`，让 FIN 与画架自然分开；`.pixel-character` 设 `pointer-events: none`，`.fin-button / .fin-ghost-button` 设 `pointer-events: auto`，`.fin-button` 加 `clip-path: inset(3% 19% 0 19%)` 去掉精灵透明留白，使画架右下支腿区域可点击且不与 FIN 点击区重叠。
  - `src/components/PixelCharacter.jsx`：将 `setPointerCapture` 从 pointerdown 移到实际开始拖动（移动 >5px）时执行，修复普通点击被重定向到根节点导致 FIN 点击无响应的问题。
- **验证**（无头 Edge 1440×900）：画架热点范围 33.58%–49.8% / 55.55%–95.82%，与作品墙、相机、FIN 点击区均无重叠；悬停虚线框完整包住画架，提示「开始画画 · EASEL」正常；点击画架中心与右下支腿区域均可打开画板；点击 FIN 正常出现气泡与挥手动作；点击幽灵正常；拖 FIN 到衣柜可打开换装界面；控制台 0 报错；单文件与上传包已重建。

### 迭代 27 · 「摄影」改为「日常记录」并接入 6 张真实照片

- **需求**：用户表示「摄影换成日常记录，用前面这几张照片」。
- **修改**：
  - 新增 6 张用户上传照片，经 sharp 转正、限制长边 1400px、转 webp（质量 86）后放入 `public/assets/photos/`：`daily-christmas.webp`（圣诞树与礼物）、`daily-snow.webp`（落雪建筑与树）、`daily-roses.webp`（粉玫瑰花束）、`daily-gathering.webp`（聚会合照）、`daily-plush-keychain.webp`（毛绒挂件与盲盒）、`daily-plush-dorm.webp`（床梯上的黄色玩偶）；删除 4 张 `placeholder-*.svg` 占位图。
  - `src/data/photos.js` 重写为「日常记录」配置：4 个分类改为 Daily Life 日常生活 / Scenery 风景与季节 / Moments 相聚时刻 / Collection 小收藏，6 条照片填写对应标题、日期（季节/场景标签，未编造具体日期）、简短描述与图片路径。
  - `PhotoDiary.jsx` 标题改为「DAILY LOG · 日常记录」，eyebrow 改为「MY DAILY WALL · 日常照片墙」，底部提示改为继续添加照片的方法。
  - `InfoModal.jsx` 相机卡片改为日常记录主题（title `Daily Little Things`、eyebrow `DAILY LOG · 日常记录`、文案/标签更新、按钮「翻开日常记录 DAILY LOG」）；mail 卡片文案「摄影」→「日常记录」。
  - `AboutMe.jsx` 兴趣爱好「摄影 Photography」改为「日常记录 Daily Log」（图标改用 BookOpen），英文简介同步改为 daily records。
  - `ShopInterior.jsx` 相机热点提示改为「日常记录 · DAILY LOG」，aria-label 同步；`styles-modals.css` 胶带配色适配新分类；`tools/build-single-html.mjs` 素材清单替换为 6 张 webp。
- **验证**（无头 Edge，dev 与离线单文件）：相机卡片标题 `Daily Little Things`、按钮「翻开日常记录 DAILY LOG」；日常记录弹窗标题 `DAILY LOG · 日常记录`，6 张照片全部加载（webp，原图清晰度），4 个分类筛选结果分别为 日常生活 2 / 风景与季节 1 / 相聚时刻 1 / 小收藏 2；点击第一张放大显示标题「圣诞树下的礼物」、日期「冬日 · 圣诞季」、描述与 `1 / 6`；个人简介爱好显示「绘画 / 日常记录 / 游戏 / Cosplay」；移动端 390 照片墙可横滑（scrollWidth 1450 > 368）、无横向溢出；控制台 0 报错、0 资源失败；单文件 15.26 MB（53 个素材）、上传包 56 个文件已更新。

### 迭代 26 · 移除「我喜欢的游戏」图标墙

- **需求**：用户表示「不要我喜欢的游戏这个内容了」。移除游戏机卡片里的 FAVORITE GAMES 图标墙、相关样式、7 个游戏图标素材与生成脚本；保留游戏机卡片本身的文案、标签与「玩一局飞行小游戏 SKY HOP」入口。
- **修改**：
  - `src/components/InfoModal.jsx` 移除 `gaming.games` 数组、图标墙 JSX 与不再使用的 `asset` 引入。
  - `src/styles-modals.css` 移除 `.game-rail-title / .game-grid / .game-chip` 样式。
  - 删除 `public/assets/games/` 下 7 个 PNG 与 `tools/build-game-icons.mjs`。
  - `tools/build-single-html.mjs` 素材清单移除 7 个 `games/*.png`（单文件素材变为 51 个）；README、Handoff 同步移除相关条目。
- **验证**：游戏机卡片不再出现 FAVORITE GAMES 与 7 个游戏图标，文案/标签正常；「玩一局飞行小游戏」可正常打开；摄影日记、换装、画板等其余功能不受影响；控制台 0 报错、0 资源失败；移动端无横向溢出；离线单文件与上传包已重建。

### 迭代 25 · 移除游戏收藏室（GAMING ROOM）

- **需求**：用户明确表示「不要游戏收藏了」。移除游戏收藏室入口、组件、内容配置、专属样式与入口素材；**保留**游戏机卡片里的「我喜欢的游戏」图标墙与「玩一局飞行小游戏 SKY HOP」入口，保留 `public/assets/games/*.png`（仍被图标墙使用）。
- **修改**：
  - `src/App.jsx` 移除 `GamingRoom` 引入与 `modal === 'gameroom'` 渲染。
  - `src/components/InfoModal.jsx` 的游戏机卡片移除「进入游戏收藏室 GAMING ROOM」按钮，仅保留「玩一局飞行小游戏 SKY HOP」。
  - 删除 `src/components/GamingRoom.jsx`、`src/data/gameRoom.js`、`tools/build-cartridge-prop.mjs`、`public/assets/props/cartridge.png`。
  - `src/styles-modals.css` 移除 `.gaming-room-modal / .room-* / .game-case* / .case-* / .detail-* / .figure-* / .wall-empty-* / .portrait-empty` 样式块；`src/styles-responsive.css` 移除游戏收藏室移动端适配段。
  - `tools/build-single-html.mjs` 素材清单移除 `props/cartridge.png`（单文件素材回到 58 个）；README、Handoff 移除游戏收藏室条目。
- **验证**：游戏机卡片只显示「玩一局飞行小游戏」一个入口，点击可正常打开 Sky Hop；「我喜欢的游戏」7 个图标仍正常显示；全项目无 `GamingRoom / gameRoom / gameroom / cartridge` 残留引用；控制台 0 报错；移动端无横向溢出；单文件与上传包已重建。

### 迭代 24 · FIN's Sky Hop 操作交互与状态管理

- **问题**：GAME OVER 时点击背景无反应（只能点按钮）；PAUSED 时点击背景也不恢复；暂停期间 `g.t` 仍在推进导致星星与角色动画未冻结；暂停/结算遮罩覆盖 HUD，主题按钮被挡住；暂停按钮在结算状态仍显示。
- **修改**：
  - 新增统一输入处理 `handleInput()`：按 `ready → startRun / playing → flap / paused → togglePause / over → startRun` 路由；指针、空格、↑、W 全部走同一入口，避免各输入源各写一套逻辑。
  - `handleStagePointerDown()`：忽略按钮点击、非主触点与鼠标非左键；`preventDefault()` 避免移动端页面滚动与误触；按钮自身 `stopPropagation`，点击主题 / 暂停 / 重开 / 关闭不会触发飞行。
  - `step()` 暂停时直接 return，冻结时间、重力、障碍物与动画计时；画面保持当前帧。
  - 暂停按钮仅在 `playing / paused` 显示；主题按钮所有状态可见可点，通过 `.flight-hud { z-index: 3 }`、`.flight-overlay { z-index: 2 }` 保证不被遮罩覆盖。
  - 重开统一走 `startRun()` → `resetRun(true)`：清空本局得分与爱心数，最高分 / 爱心纪录保留。
  - 文案：READY 显示「点击空白处开始」；PAUSED 增加「点击空白处也可继续」；GAME OVER 增加「点击空白处 / 空格 / ↑ 也可重新开始」。
  - CSS：`.flight-canvas { pointer-events: none }`，舞台补充 `-webkit-tap-highlight-color: transparent; overscroll-behavior: contain; user-select: none`。
- **验证**（无头 Edge 1100×900 与移动端 390×844 触摸）：
  - READY 点主题切换成功且不开始；点空白 → PLAYING，显示分数 / 爱心 / 暂停按钮。
  - PLAYING 点主题不中断游戏；点暂停 → PAUSED；暂停 700ms 前后两张截图字节完全一致（画面冻结）；暂停中点主题仍暂停；点空白恢复；空格恢复不额外触发扇翅、不误判。
  - 连续点击触顶 → GAME OVER；结算状态点主题仍停留结算；点空白 / 点「再来一局」→ PLAYING，得分与爱心归零、最高分保留；键盘 ↑ / W / 空格游戏内正常扇翅。
  - 移动端触摸开始 / 连续触摸 / 暂停 / 继续按钮 / 主题按钮 / 触顶 / 触摸空白重开全部通过，暂停期间页面滚动位置保持 0；关闭按钮独立关闭弹窗。
  - 控制台 0 报错、0 异常。

### 迭代 23 · FIN's Sky Hop 核心玩法与物理校准

- **核对结论**：横向自动飞行、障碍从右向左、点击/鼠标/空格/↑/W 上升、松手重力下落、穿柱得分、蓝心收集、最高分本地保存等机制原本已具备，本次只补齐缺口并校准手感。
- **修改**：
  - **上边界改为判定结束**：原来 `y < 28` 会贴顶滑行并改写 vy，现在改为 `y <= CEIL_Y(56)` 立即 `gameOver()`，满足「触碰游戏边界结束本局」，同时保证角色（含翅膀）始终在画面内。
  - **物理常量集中**：新增 `GRAVITY 1420 / FLAP_VY -350 / MAX_FALL 640 / CEIL_Y 56`；`flap()`、`startRun()` 与重力积分统一引用常量，连续点击始终把 vy 归一到 -350，不会叠加加速。
  - **爱心纪录本地保存**：新增 `fin-flight-best-hearts`，结束本局时若本局爱心数超过纪录则写入；开始页显示「最高 X 分 · ♥ Y」，结算面板改为「最高 X · ♥ Y」。
  - **难度曲线**：云柱间隔由固定 1.62s 改为 `max(1.3, 1.62 - score*0.012)`，配合速度 172→267、空隙 168→140，难度平缓递增且不会出现柱子挤在一起。
  - 提示文案更新为「撞到云柱或碰到画面上下边界都会结束本局，最高分与爱心纪录自动保存在本机」。
- **验证**（无头 Edge）：开局后极速连点，837ms 内即 `GAME OVER`，而首个云柱最短需 1.74s 才到达角色，证明是边界判定生效；结算面板出现「最高 0 · ♥ 0」；开始页显示纪录行；连续点击未出现异常加速（vy 每次重置为 -350）；控制台 0 报错；主题切换、暂停、重开、角色动画均正常。

### 迭代 22 · FIN's Sky Hop 角色多帧飞行动画

- **需求**：为飞行小游戏补上真实的多帧角色动画（IDLE / FLY / RISE / FALL / HURT / GAME OVER / COLLECT），保持原有玩法、角色形象与像素风格，不允许用 CSS 上下浮动冒充，不改障碍物逻辑。
- **实现**：
  - `tools/build-flight-sprites.mjs`：读取 `public/assets/sprites/outfits/<outfit>/idle.png`，按 5 套服装各生成 1 张精灵表 `public/assets/sprites/flight/<outfit>.png`（4 列 × 5 行，单元 150×160，共 20 帧）：同款像素翅膀（浅蓝 #dbe7ff / #a9cbf5 / #7fb0ea + 深蓝描边，4 个扇动相位）、身体按帧旋转（-16°~58°）、受伤帧对角色本身染色 + 撞击星光、收集帧附金色星光；旋转后统一 contain 回单元内，不放大原图。
  - `FlightGame.jsx`：新增 `FLIGHT_ANIM` 帧表与 `sheetRef` 精灵表加载（原 idle.png 保留为加载兜底）；`gameRef` 增加 `hurtAt / collectAt / overAt` 时间戳，碰撞时记录 `hurtAt`、吃到爱心记录 `collectAt`、结束时记录 `overAt`；每帧按「状态 > 受伤 > 收集 > vy 阈值」选择动画与帧号；`ctx.rotate` 改为按状态取 45% 物理倾角，失败后角色额外下坠（仅画面，不参与碰撞），核心障碍物与计分逻辑未改。
- **验证**（无头 Edge，1100×900）：精灵表 600px 宽正常加载；待机 3 张截图字节数不同（467276~468204）说明 idle 帧在切换；连续点击时 fly 帧持续变化；松手后进入 fall；撞击后 `GAME OVER · 撞到啦`，失败后角色继续下坠并旋转（两张间隔 0.5s 的截图位置与角度不同）；控制台 0 报错；分数、爱心、最高分、重开、主题切换等原有逻辑未受影响。单文件 13.96 MB（59 素材）、上传包 62 个文件已更新。

### 迭代 21 · 店内场景布局优化（热点分区 / 悬停提示 / 横向铺满）

- **问题**：地面 4 个小图标（游戏机、街机、相册、卡带）挤在衣柜附近；舞台受高度公式限制，横向留白；画架热点与 FIN 重叠；热点缺少可读性提示。
- **调整**：
  - **移除地面图标**：删除 `arcade / album / cartridge` 三个图标与位于地面的 `gamepad` 图标，改为与家具绑定的入口：相机卡内新增「翻开摄影日记 PHOTO DIARY」；游戏机卡内新增「进入游戏收藏室 GAMING ROOM」「玩一局飞行小游戏 SKY HOP」。游戏机道具移到地毯左缘（left 26.6% / top 87.2%），相机仍在边桌、电脑仍在书桌。
  - **热点分区与去重叠**：`hotspot-window` 高度 38%→35%（避开植物）；`hotspot-easel` 33.2%→34%、宽 17.2%→8.8%、高 38.5%→29.5%（只覆盖画架，不再压住 FIN）；`hotspot-works` 宽 44%→40.6%、高 31.5%→31%（与书架、FIN 分离）；`hotspot-books` 左 70.4%→70.5%、高 52%→39.6%（避开猫咪活动区）。
  - **悬停提示**：所有场景热点 / 道具 / 店门增加 `data-hint`，悬停或聚焦时显示「中文 · English」小提示条（深蓝底 + 浅蓝描边，仅悬停出现）；书架、衣架、邮箱三类靠右热点改为右对齐，避免超出舞台被裁切。
  - **横向铺满**：`.interior-stage` 宽度公式由 `(100dvh - 190px) * 1.6241` 改为 `(100dvh - 158px) * 1.6241`，1440×900 下舞台 1192×734（占容器 1240 的 96%），左右留白由 ~143px 降到 ~24px；素材仍按原比例 `object-fit: fill` + 原图宽高比，无拉伸变形。
  - **手机端**：初始横向定位由 42% 调到 55%，首屏以 FIN 为中心（scrollLeft 248 / 可滑 450）。
- **验证**：热点矩形两两求交，重叠结果为 **0 对**；9 个热点（窗、画架、作品墙、书架、衣架、植物、相机、游戏机、电脑）悬停提示与点击全部通过；相机卡 → 摄影日记、游戏机卡 → 收藏室 / 飞行小游戏均正常打开；猫咪点击仍进入 happy 状态；移动端无横向溢出；控制台 0 报错；离线单文件复验同样通过。

### 迭代 20 · 新增游戏收藏室 GAMING ROOM

- **需求**：新增独立像素游戏房间（显示器、收藏架、海报、手柄、角色展示柜、截图墙、星星装饰）；可扩展的游戏收藏系统，每个游戏有独立详情（名称 / 封面 / 类型 / 喜欢的角色 / 截图 / 游玩感受 / 推荐理由）；点击收藏架打开详情、点击截图放大、点击角色柜看角色介绍、收藏星标、收藏数量统计；保持原有像素风，不复制商业素材 / Logo / 立绘；封面截图角色图方便替换；**不编造游戏与游玩经历**。
- **实现**：
  - `tools/build-cartridge-prop.mjs` 生成 128×128 游戏卡带入口图标 `public/assets/props/cartridge.png`，`.hotspot-cartridge` 放在工作室内地面（left 81.5% / top 87.9% / width 4.4%，位于相册与街机之间）。
  - `src/data/gameRoom.js`：`games` 数组预填用户此前提供的 7 款爱好游戏名称与既有方形图标（封面），`genre / characters / screenshots / feelings / recommend` **全部留空**，不作任何虚构；文件头部注释说明替换路径与字段含义。
  - `src/components/GamingRoom.jsx`：房间由顶部装饰条（显示器、海报、手柄按键、星星、木地板）+ 收藏架（卡带卡片，悬停浮起）+ 右侧角色柜 / 截图墙 / 房间标语组成；点击卡带打开详情面板（封面、类型、角色、截图、感受、推荐，空字段显示「待补充」与填写指引）；角色柜与截图墙面板均带空状态说明；截图支持放大 lightbox（左右切换、Esc 关闭）；星标写入 `localStorage['fin-gaming-favorites']`，「只看星标」筛选；顶部实时统计收藏数 / 星标数 / 截图数。
  - 样式：`styles-modals.css` 新增 `.room-* / .game-case* / .detail-* / .figure-*`；所有图片 `image-rendering: auto; filter: none`；`styles-responsive.css` ≤760px 改单列（封面与星标并排）、≤540px 卡带三列。
  - `App.jsx` 接入 `modal === 'gameroom'`；单文件素材清单加入 `props/cartridge.png`（共 54 个）。
- **验证**（无头 Edge 1440 / 390，dev 与离线单文件）：入口图标 128px 显示正常；打开后显示 7 张卡带、统计「7 款收藏 / 0 款星标 / 0 张截图」；点击星标后变「1 款星标」并写入 localStorage、星标按钮高亮；「只看星标」筛选后剩 1 张；详情显示名称、类型「待补充」、角色 / 截图空状态指引、感受与推荐占位；角色柜与截图墙面板空状态正常；用临时测试数据验证过截图 lightbox 放大、左右切换与 Esc 关闭（验证后已移除测试数据）；移动端 390 无横向溢出、卡带三列、详情单列；控制台 0 报错；原有热点全部回归通过；单文件（12.09 MB / 54 素材）与上传包（57 个文件）重新生成。

### 迭代 19 · 新增摄影日记空间 PHOTO DIARY

- **需求**：在店内增加独立的摄影日记入口（照片墙 / 相册架），四个分类 Daily Life / Photography / Travel / Convention；拍立得展示、点击放大、标题 + 日期 + 描述、分类筛选、可继续加照片、移动端左右滑动；保持蓝白 / 浅紫 / 奶油白像素风，照片本身不做像素化处理；预留资源目录与内容配置，不使用 AI 生成的人物照片。
- **实现**：
  - `tools/build-album-prop.mjs` 生成 128×128 拍立得相册入口图标 `public/assets/props/album.png`（深蓝描边 + 奶白 + 浅紫 + 金色夹子），`.hotspot-album` 放在书架前地面（left 76.6% / top 87.6% / width 4.4%）。
  - `src/data/photos.js`：`photoCategories`（4 个分类）+ `photos`（8 条示例），每条含 `category / title / date / description / src`；文件顶部注释写明替换步骤（照片放进 `public/assets/photos/`，改 `src` 即可），分类 id 限定四种。
  - `src/components/PhotoDiary.jsx`：复用 `Modal`，顶部分类筛选（全部 + 4 类，带 English 小字与计数），照片墙为拍立得卡片（胶带、轻微倾斜、悬停浮起）；点击打开大图 lightbox，含分类标签、标题、日期、描述、左右切换、序号与关闭，支持键盘 ← → / Esc 与触摸滑动。
  - `public/assets/photos/placeholder-*.svg`：4 张像素插画占位图（咖啡 / 相机 / 山景 / 徽章门票），**不含任何人物照片**，仅用于展示版式；弹窗底部注明替换方式。
  - 样式：`styles-modals.css` 新增 `.photo-*` / `.polaroid*` / `.lightbox-*`；照片区域显式 `image-rendering: auto; filter: none`，不做像素化；网格改为 4 列 × 2 行；`styles-responsive.css` ≤760px 照片墙改为横向 `scroll-snap` 滑动，≤540px 筛选条改为单行横向滚动。
  - `App.jsx` 接入 `modal === 'photo'`；`build-single-html.mjs` 素材清单加入 `props/album.png` 与 4 张占位 SVG（共 53 个）。
- **验证**（无头 Edge 1440 / 390，dev 与离线单文件）：相册图标 128px 正常显示、位置在书架前地面；点击打开「PHOTO DIARY · 摄影日记」显示 8 张拍立得，图片全部加载；筛选「旅行与风景」剩 2 张且标题正确、计数显示 2 PHOTOS；大图显示标题 / 日期 / 描述 / 1-2 序号、next 切换后变为「海边落日」、关闭正常；移动端照片墙为 flex + `scroll-snap x mandatory`（scrollWidth 1929 > clientWidth 368）可左右滑动，筛选条单行，页面无横向溢出；控制台 0 报错；其余热点与弹窗回归通过；单文件（12.06 MB / 53 素材）与上传包（56 个文件）重新生成。

### 迭代 18 · 首页与开场欢迎弹窗重构

- **需求**：只改首页与开场交互——欢迎弹窗按钮层级改为主「先在店外探索 / EXPLORE OUTSIDE」、次「进入店内 / ENTER THE SHOP」；关闭按钮默认停留在店外；弹窗不得遮挡店铺视觉；保留 FIN 与小幽灵像素形象；店外作为真正首页并更完整展示；首次访问才弹、记住状态、提供随时重开入口；兼容电脑与手机。
- **修改**：
  - `App.jsx`：欢迎卡改为底部停靠结构——`welcome-shell`（承载关闭按钮）+ `welcome-card`（三段网格：像素立绘 / 文案 / 操作列）；主按钮改为 `dismissWelcome()`（留在店外），次按钮改为 `dismissWelcome(true)`（进店），右上关闭按钮同样留在店外；立绘区新增 `welcome-ghost` 小幽灵叠加并带漂浮动画；移除不再使用的 `ArrowRight` 导入。
  - `Navigation.jsx`：顶栏新增「重新打开欢迎界面」图标按钮（Sparkles），随时可再次调出欢迎卡。
  - `StoreFront.jsx`：手机端（<760px）首屏横向滚动定位到店铺主体（招牌、橱窗、店门），不再只看到左侧路灯；提示文案改为「左右滑动查看完整店铺」。
  - `styles-modals.css` / `styles-responsive.css`：欢迎层从全屏深色模糊遮罩改为底部渐变光罩（顶部几乎不压暗、无模糊），卡片作为 880px 底部停靠条，桌面下正好落在场景下方、完全不遮挡招牌与橱窗；≤540px 改为两列 + 按钮整行的底部卡片，并为底部导航留出 78px；关闭按钮移到 wrapper 上避免被卡片 `overflow` 裁切。
- **验证**（无头 Edge，1440×900 与 390×844）：首次访问显示欢迎卡，桌面卡片顶部 y=730 位于场景底边（729）之下，招牌/橱窗/店门口猫/植物/路灯/名片全部可见；点击主按钮留在店外且写入 `fin-shop-welcomed`，点击次按钮进入店内，点击关闭按钮留在店外；点击顶栏 ✦ 可重新打开；刷新后不再自动弹出；移动端卡片高 227px、无横向溢出，关闭后视口居中显示店铺主体（scrollLeft 291/470）；控制台 0 报错；店内所有热点、换装、画板、小游戏回归通过；离线单文件与上传包已重新生成。

### 迭代 17 · 修复 GitHub Pages 子路径部署（素材 404 / 页面空白）

- **现象**：把 `dist` 部署到 `https://<用户名>.github.io/Assignment5/` 后，页面框架能显示但所有图片 404，地图与角色全部空白；本地 dev 与离线单文件均正常。
- **排查**：用静态服务器把 `dist` 挂在 `/Assignment5/` 子路径下复现，控制台出现 `GET /assets/scenes/storefront-hd.webp 404` 等请求——请求地址是**站点根路径**而非 `./assets/...`。
- **根因**：`src/assets.js` 的 `asset()` 直接返回传入的 `/assets/...` 绝对路径，无视 `vite.config.js` 里 `base: './'`。`base` 只作用于 `<script>` / `<link>` 等由 Vite 处理的引用，运行时 `img[src]` 字符串不会被改写，因此子路径部署必然 404。离线单文件不受影响，是因为它走 `window.__ASSET_MAP__` 内联匹配。
- **修改**：仅改 `src/assets.js`——优先查 `__ASSET_MAP__`，未命中时用 `import.meta.env.BASE_URL` 拼接前缀（dev 下 `/` 保持原样，构建后 `./` 拼接为 `./assets/...`）；`tools/build-single-html.mjs` 的映射键仍为 `/assets/...`，无需改动。
- **验证**：把 `dist` 放到 `/Assignment5/` 子路径下用无头 Edge 复测——首屏场景 1550、FIN 480、幽灵 272、白猫 359、店门 174 全部加载；店内场景 1374、四个道具 64/64/160/128 正常；电脑、相机、游戏机、书架、窗户、植物、作品墙、衣柜（5 套缩略图）、街机小游戏全部正常，移动端 390 无横向溢出；控制台 0 报错、0 网络失败。同时回归 dev 环境与离线单文件，均无异常。
- **产物**：新增可直接上传 GitHub Pages 的精简包（`index.html` + 入口 JS/CSS + 48 个被引用素材，共 51 个文件、约 9 MB），避免带上未引用的旧素材。

### 迭代 16 · 整体美术优化（清新像素风统一）

- **需求**：对当前游戏做美术优化，不改动互动核心逻辑、不删除已有功能；重点：地图色彩统一、人物与建筑比例统一、UI 更精致、角色动画更自然、物品图标风格统一、地图无空白与素材拼接问题。
- **修改（仅样式层 `styles-scenes.css` / `styles-responsive.css`，未改 HTML 结构与交互逻辑）**：
  - 色彩统一：`.scene-stage` 新增 `::after` 统一渐晕（径向暗角 + 顶部暖光 / 底部深蓝渐变），`.scene-art` 与角色、幽灵、猫、道具统一 `saturate(1.08) contrast(1.03) brightness(1.01)` 滤镜，使店外与工作室两张地图观感一致。
  - 比例统一：FIN 身高收至 `37.4%`（店外）/ `37%`（店内）并微调落点；白猫三姿态 `--cat-h` 收至 `16.9 / 16.6 / 13.6cqh`，与 FIN 约 1:2 比例；四个道具图标统一宽约 `4.4%–4.5%`（电脑沿用原抠图尺寸）；街机从 `left 25.9% / top 84%` 移至 `left 86.6% / top 88.2% / width 4.4% / z-index 16`（衣柜旁地面，避开猫与家具遮挡）。
  - UI 精致化：舞台加金色四角像素取景框（`::before`）与外发光描边；HUD 状态条 / 关卡标签改为深蓝渐变底 + 金色内描边，红心加入 `hud-heart` 轻脉动；说明条改为居中半透明胶囊像素条；名片加渐变底、头像高光与内描边，引用语加左侧蓝边，快捷按钮缓动升级为 `cubic-bezier(.3,1.2,.5,1)`。
  - 动画自然化：FIN 待机改 `fin-breathe`（3.4s 呼吸 + 轻微挤压拉伸），悬停 `fin-hover`（1.5s 摇摆），幽灵 `ghost-float`（3.2s 漂浮旋转）、`ghost-react` / `ghost-party` 改弹性缓动；猫 `cat-breathe`（3.8s 呼吸）、`cat-play` 弹跳缓动；气泡新增 `bubble-in` 入场动画；道具 hover 上浮 + 金色光晕统一。
  - 移动端：`styles-responsive.css` 同步说明条字号与内边距、取景框与 HUD 偏移（10px 避开取景框）。
- **验证**：无头 Edge 桌面 1440 与移动 390 截图（店外 / 店内 / 放大细节）：取景框四角、渐晕、HUD、胶囊说明条、FIN 与画架/店门比例、白猫位置、相机/游戏机/电脑/街机四道具位置与风格均协调，地图无空白与拼接痕迹，移动端无横向溢出；交互回归：幽灵欢呼、FIN 对话、猫开心、推门进店、电脑 / 衣柜（5 套）/ 相机 / 游戏机 / 书架 / 窗户 / 植物弹窗、画板、街机打开飞行小游戏、拖拽 FIN 到衣柜弹出换装、返回店外全部通过，控制台 0 报错；离线单文件重新打包（48 个素材）并验证加载、`dist` 重新构建。

### 迭代 15 · 移除探索任务导览（与导航入口重复）

- **反馈**：QUEST「小店探索」任务清单导览与上方导航 / 快捷入口重复，不要这个导览。
- **修改**：删除 `src/quest.js`；`GameHud.jsx` 精简为纯状态条（`LV.19 FIN` + 三颗红心 + 右上关卡标签），移除 QUEST 面板、进度条、`+1 探索` 提示、成就横幅与 `fin-quest` 存储；移除 `App.jsx` / `PixelCharacter.jsx` / `Cat.jsx` 中的 `discover()` 调用；清理 `styles-scenes.css`、`styles-responsive.css` 中 `.hud-quest* / .hud-burst / .hud-achievement / .hud-stars` 样式；同步更新 README、PRD、Handoff。
- **验证**：桌面 1440 与移动 390 截图确认场景左上角仅保留紧凑状态条、无重复导览清单，控制台 0 报错；离线单文件与 `dist` 重新构建。

### 迭代 14 · 内置飞行小游戏 FIN's Sky Hop

- **需求**：用户上传参考视频（OC 飞行小游戏模版：点击/空格/W/↑ 上升、穿越云柱计分、爱心收集、可切换背景主题），要求内置一个同类小游戏。
- **实现**：
  - `tools/build-arcade-prop.mjs` 生成 128×128 粉蓝街机道具 `public/assets/props/arcade.png`，作为 `.hotspot-arcade` 放在工作室内地面（左 25.9% / 上 84% / 宽 5.6%）。
  - 新增 `src/components/FlightGame.jsx`：360×560 竖屏 Canvas（DPR 适配），重力 1420、拍翅 -350、柱宽 56、帽檐 70×24、初始间隔 168px 随分数收窄（最低 140），首根柱子缺口对准角色高度便于上手；角色使用当前换装精灵 `outfits/<id>/idle.png` 并随速度倾斜，带星星拖尾；漂浮云柱上下成对滚动，穿过计分（Web Audio 短音效），随机刷新蓝色爱心可收集；顶部 HUD 显示爱心数、得分、背景主题切换与暂停；3 套星星主题（草莓星星 / 天空星星 / 夜空星星）记录在 `fin-flight-theme`；撞柱 / 落地进入结算，显示得分、爱心与最高分（`fin-flight-best`），支持「再来一局」、空格重开与暂停。支持鼠标 / 触摸 / 空格 / ↑ / W，`P` 暂停。
  - `App.jsx` 接入 `modal === 'flight'`（传入当前 `outfit`），打开即触发探索任务 `discover('flight')`，任务清单扩展为 9 项；样式追加到 `styles-modals.css` 与 `styles-responsive.css`，素材清单加入 `props/arcade.png`（共 48 个）。
- **验证**：无头 Edge 桌面 1440 与移动 390：点击街机打开游戏、开始页 HUD 干净、空格拍翅后云柱生成滚动、连续拍翅可穿过云柱计分（score 1 且记录 best）、停止拍翅落地出现 GAME OVER 结算与最高分、点击「再来一局」可重开、切换主题成功写入 `fin-flight-theme` 并重绘配色、移动端弹窗完整显示；控制台 0 报错；离线单文件重新打包。

### 迭代 13 · 加入更多游戏风格元素（HUD / 探索任务 / 成就）

- **需求**：加入更多游戏风格元素。
- **修改**：
  - 新增 `src/quest.js`：8 项探索任务（和小幽灵打招呼、摸摸门口的白猫、推门进入小店、打开电脑看简介、参观作品墙、在画架前画画、给 FIN 换装、打开游戏机），`discover(id)` 写入 `localStorage['fin-quest']` 并派发 `fin-quest` 事件。
  - 新增 `src/components/GameHud.jsx`：场景左上角像素状态条（`LV.19`、`FIN`、三颗红心、`★ n/8`）、右上角关卡标签（`STAGE 1-1 · 店外` / `STAGE 1-2 · 工作室`）、可展开的 QUEST 任务面板（进度条 + 8 项勾选清单）、每次发现弹出 `+1 探索` 提示、全部完成后弹出「成就解锁：小店探索家」横幅（通过 Portal 挂到 body 并 z-index 高于弹窗，保证在游戏机等弹窗打开时也能看到）。
  - 埋点位置：`PixelCharacter` 幽灵点击、`Cat` 抚摸、`App` 的 `navigate('interior')` / `openModal`（about / portfolio / drawing / gaming）/ `confirmOutfit`。
  - 样式：`styles-scenes.css` 新增 `.game-hud / .hud-status / .hud-stage / .hud-quest / .hud-burst / .hud-achievement` 及 `hud-pop / hud-achieve` 关键帧（动画不使用 `forwards` 保持 `prefers-reduced-motion` 下仍可见）；`styles-responsive.css` 增加 ≤760px 紧凑适配。
- **验证**：无头 Edge 按真实操作链路测试（点幽灵、摸猫、展开任务清单、进门、电脑、作品墙、画板、游戏机、换衣柜确认）：初始 `0/8` → 两次互动后 `2/8` 且清单勾选正确 → 完成后 `8/8`、标题变为「探索完成！」、`localStorage['fin-quest']` 为 8 项、成就横幅可见（`opacity: 1`，位于弹窗之上）；桌面 1440 与移动端 390 截图正常，控制台 0 报错；离线单文件重新打包。

### 迭代 12 · 保留简短兴趣爱好 + 游戏机卡片加入喜欢的游戏图标

- **需求**：兴趣爱好不删除，保留简短的；游戏互动界面加入喜欢的游戏图标：无畏契约、原神、崩坏：星穹铁道、星布谷地、王者荣耀、第五人格、火影忍者。
- **修改**：
  - `AboutMe.jsx` 在专业技能下方新增 `HOBBIES / 兴趣爱好` 区块：绘画、摄影、游戏、Cosplay 四个带图标与英文小字的紧凑标签（无详情面板）；`styles-modals.css` 新增 `.hobbies-section / .hobby-tags / .hobby-chip`。
  - 新增 `tools/build-game-icons.mjs`：用自绘 SVG 生成 7 枚 128×128 游戏徽章 PNG（`public/assets/games/*.png`）：V 字红底（无畏契约）、金星蓝底（原神）、金色彗星深紫底（崩坏：星穹铁道）、嫩芽星球浅绿底（星布谷地）、金冠红底（王者荣耀）、纽扣眼缝线深青底（第五人格）、白色漩涡橙底（火影忍者）。
  - `InfoModal.jsx` 的 gaming 卡片新增 `games` 数据与图标墙（标题 `FAVORITE GAMES · 我喜欢的游戏`，悬停抬起微旋）；`styles-modals.css` 新增 `.game-rail-title / .game-grid / .game-chip`，桌面每行 5 个、移动端每行 3 个自动换行；`tools/build-single-html.mjs` 素材清单加入 7 个游戏图标（共 47 个素材）。
- **验证**：桌面 1440×900（`d-gaming`、`d-about3`）与移动端 390×844（`m-gaming`、`m-about3`）截图显示 7 个游戏图标全部加载（`naturalWidth = 128`）、名称正确，兴趣标签排列正常；控制台 0 报错；离线单文件已重新打包。

### 迭代 11 · 兴趣爱好改为专业技能

- **需求**：兴趣爱好不再做详细介绍，沿用原来兴趣板块的图标卡片格式，改成技能：1. 剪辑 2. 设计 3. 策划 4. 拍摄。
- **修改**：`AboutMe.jsx` 将 `interests` 数据与「图标 Tab + 详情面板」替换为 `skills` 四项（Clapperboard 剪辑 / Palette 设计 / Lightbulb 策划 / Camera 拍摄）与静态图标卡片列表（`role="list" / listitem`），移除详情面板与激活态；板块标题改为 `SKILLS / 专业技能`；`styles-modals.css` 与 `styles-responsive.css` 将 `.interests-section / .interest-tabs / .interest-detail` 样式替换为 `.skills-section / .skill-tabs / .skill-tile`，悬停以各自主题色高亮，小屏保留中文技能名可见。
- **验证**：桌面 1440×900（`d-about2`）与移动端 390×844（`m-about2`）截图显示四个技能卡片排列正常、无详情区；控制台 0 报错；离线单文件已重新打包。

### 迭代 10 · 统一背景与人物的清晰度

- **问题**：场景背景放大到 2x 后改为平滑渲染，但 FIN / 幽灵 / 白猫精灵仍使用 `image-rendering: pixelated`；480×600 精灵被最近邻压缩到约 177×221 显示，细线被丢弃、边缘锯齿发糊，和背景的平滑清晰产生割裂感。
- **修改**：
  - 场景内 `.fin-sprite`、`.fin-ghost-button img`、`.cat-button img`、`.prop-hotspot img`、`.player-avatar img` 以及弹窗内的 `.profile-portrait img`、`.fitting-character > img`、`.outfit-swatch img`、`.welcome-pixel-art img`、`.project-cover img`、`.project-hero-art img` 全部改为 `image-rendering: auto`，让浏览器用平滑滤波从高分辨率精灵降采样；
  - 为 FIN / 幽灵 / 白猫增加轻微 `saturate(1.06) contrast(1.03)`，让角色的色调与对比度更贴近背景的饱和像素画，两者观感更统一。
- **验证**：桌面 1440×900 店外 / 店内整图与 2.5–3 倍局部放大（`style-cmp2`、`style-cmp-front2`）确认 FIN 的眼睛、发丝、衣纹，幽灵的五官与星光，白猫的毛发轮廓均清晰、边缘平滑无锯齿；与背景像素颗粒协调；控制台 0 报错；移动端 390×844 显示正常。

### 迭代 9 · 个人简介加入抖音账号

- **需求**：把抖音个人账号加入个人简介中。
- **修改**：`AboutMe.jsx` 的 profile-stats 新增「抖音 / DOUYIN · 是风玲吖（抖音号 Fin.a）」一行；弹窗底部 footer 增加可点击的 `DOUYIN @是风玲吖` 外链（`https://v.douyin.com/QAF2t_TY5q0/`，新窗口打开）并与 GitHub 链接并排；`info.md` 联系方式补充抖音昵称、抖音号与主页链接；`styles-modals.css / styles-responsive.css` 适配两个链接的换行与对齐。
- **验证**：桌面 1440×900 与移动端 390×844 截图 `d-about2` / `m-about2` 显示正常；两个 footer 链接 `href` 与 `target=_blank` 正确；控制台 0 报错；离线单文件已重新打包并包含该链接。

### 迭代 8 · 背景优化 + 电脑抠图 + 像素鼠标

- **问题**：场景背景只有 1x（775×423 / 687×423），在桌面舞台被放大到 1.4–1.6 倍且 `image-rendering: pixelated`，与新生成的高清 FIN / 幽灵 / 白猫相比显得粗糙；店内电脑只是画在背景上的热区，没有独立反馈；鼠标仍是系统默认样式，缺少像素氛围。
- **修改**：
  - `tools/enhance-scenes.mjs` 用 Scale2x 放大：店外 775×423 → 1550×846、店内 687×423 → 1374×846、店门 `door.png` 87×212 → 174×424；`.scene-art` 与 `.shop-door img` 改为平滑缩放。
  - 按圆角矩形轮廓（显示器 + 支架 + 底座）把电脑抠成 160×150 透明 PNG `public/assets/props/computer.png`，背景被挖区域用邻域扩散 + 平滑修补；`ShopInterior.jsx` 改为 `prop-hotspot` 按钮，CSS 重定位到 `left 12.08% / top 61.23% / width 11.64%`，悬停上移 6px + 放大 1.05 + 金色光晕并显示金色虚线框，静止时与背景无缝重合。
  - AboutMe 弹窗改为「FIN 的电脑」：OS 风格蓝色标题栏 + 三个彩色方点，内容区是带 `个人简介 PROFILE.FOLDER` 文件夹标签的文件夹面板，个人资料夹在其中。
  - 全站鼠标换成内联像素 PNG 光标：默认像素箭头（20×32），按钮 / 链接 / 热点为带金色四角星的像素指针（32×32），覆盖 `styles.css` 组件里的 `cursor: pointer`。
- **验证**：
  - 截图 `n-front` / `n-interior`：桌面 1440×900 下两张 2x 背景加载（naturalWidth 1550 / 1374）且画面更平滑清晰，热点位置不变。
  - 静止与悬停放大对比（`zoom-pc-rest` / `zoom-pc-hover`）：静止无接缝；悬停 `:hover` 匹配、`transform: matrix(1.05, 0, 0, 1.05, 0, -6)`、金色虚线框与光晕可见，背景修补区域无重影。
  - 点击电脑打开 `n-about`：标题栏、文件夹标签、资料内容正常；390×844 移动端 `n-m-interior` / `n-m-about` 正常滚动与显示。
  - 计算样式确认 `html` 与按钮均为像素 data URI 光标；控制台 0 报错。
  - 重新打包单文件（12259 KB，内联 40 个素材）离线打开：`scene-art` 1550×846、`door.png` 174×424 等全部加载，0 报错。

### 迭代 7 · 离线单文件

- **问题**：现场演示可能无网络。
- **修改**：`tools/build-single-html.mjs` 的 `POSES` 同步为 5 个实际姿态；重新构建 `FINs-Art-Shop.html`（12.3MB，内联 39 个素材）并复制到桌面 `FINs-Art-Shop-新版.html`。
- **验证**：CDP 以 `file:///` 打开并检查全部 `<img>` 加载成功，控制台无异常。

## 4. 回归检查结果（当前版本）

| 检查项 | 结果 |
| --- | --- |
| 桌面 1440×900 店外 / 店内渲染 | ✅ 正常 |
| 移动端 390×844 店外 / 店内 / 衣柜 | ✅ 正常，无横向溢出 |
| 浏览器控制台错误 | ✅ 0 |
| 角色白边 / 糊脸 | ✅ 已消除 |
| 幽灵、白猫边缘与比例 | ✅ 干净协调 |
| 邮箱热区对齐 | ✅ 对齐 |
| 门口背景猫重叠 | ✅ 已消除 |
| 换装 5 套可选、应用、持久化 | ✅ 通过（此前已验证拖拽与 localStorage 持久化） |
| 房间目录与五房间全链路（桌面） | ✅ 通过（作品展览室 / 照片室 / 衣帽间 / 成长档案室 / 工作室入口正常，T18） |
| 造型 + 天气 + 昼夜跨场景与刷新保持 | ✅ 通过（返回店铺、店外、刷新后均保留） |
| 移动端 390×844 全链路 | ✅ 通过，房间入口 / 目录 / 时间线 / 照片放大 / 换装弹窗均完整，无横向溢出 |
| 门口邮箱 MAILBOX | ✅ 桌面/移动端交互、校验、失败保留、双击防重、频率限制与成功动画全部通过（mock 端点） |
| 换装配件按服装对齐 | ✅ 6 套服装 × 5 种配件在浏览器预览与多姿态下均对齐，保存/刷新同步（T24） |
| 复古电视机与 B 站追番 | ✅ 桌面/移动端弹窗、6 张像素封面、6 个番剧详情外链与空间追番入口均正常（T25） |
| `/Assignment5/` 子路径部署 | ✅ 本地静态服务模拟 135 个请求全部 200，87 个文件全部 200，0 404，无根绝对路径资源 |
| 资源体积与懒加载 | ✅ `public/assets` 4.59MB / 83 个 WebP；首屏 5 张图约 0.5MB，房间与游戏资源按需加载 |
| 离线单文件加载 | ✅ 6.62MB 单文件内联 83 个 WebP，全部加载成功，含邮箱与电视机追番流程 0 报错 |

## 5. 已知局限与未覆盖项

- **未部署**：本轮环境没有 git 命令，未执行推送；已生成最新 `dist/`、`FINs-Art-Shop-上传包.zip` 与 `FINs-Art-Shop.html`，并在本地 `/Assignment5/` 子路径模拟通过。需将 `dist/` 内容（或上传包）推送到 GitHub 仓库触发 Pages 后，再线上复测 `https://fin0007.github.io/Assignment5/`。
- **页面结构**：单页应用，尚无独立 `index01.html / index02.html` 二级页面。
- **眨眼动画**：`blink.png` 目前与 `idle.png` 相同（生成素材未提供闭眼姿态），帧切换时外观不变。
- **自动播放与音效**：音效依赖用户点击开启（Web Audio 自动播放策略），未被自动化测试覆盖实际听感。
- **真实触屏手势**：拖拽换装已在 Pointer 事件层面验证，但未在真实手机浏览器上做人工触控测试。
- **浏览器覆盖**：自动化仅用 Chromium 内核 Edge 验证，Safari / Firefox 未实测（已使用 `container-type: size`、`cqh` 等现代特性）。
- **性能**：未做 Lighthouse 跑分；离线单文件 6.62MB（内联 83 个 WebP），首次打开需等待读盘；线上 Google Fonts 已改为非阻塞加载，无网络时会回退到本地字体。
- **邮件服务外部配置**：默认 Formsubmit.co 需在首次寄信后到 `3020920354@qq.com` 点击激活链接，之后访客信件才真正送达；推荐注册 Formspree，把 endpoint 填入 `src/data/mailbox.js`（或 `.env.local` 的 `VITE_MAILBOX_ENDPOINT`）后重新构建。自动化测试使用 mock 端点，未发送真实测试邮件。
- **内容占位**：照片墙的 photography / cosplay / memory 共 6 个占位条目（12 个图片文件，含缩略图）仍待替换为真实照片与真实标题 / 日期 / 描述；`info.md` 中的常用邮箱与 `photo.jpg` 待补充。
