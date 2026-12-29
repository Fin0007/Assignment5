# FIN's Art Shop · 像素风互动个人作品集

> 杨馥翡（FIN）的个人作品集网站（Assignment5），以「FIN 的艺术小店」为主题，把作品集做成一家可以走进去探索的治愈系像素小店。

---

## 一、项目简介

| 项目 | 内容 |
| --- | --- |
| 名称 | FIN's Art Shop |
| 类型 | 像素风互动个人作品集网站（课程期末大作业 / Assignment5） |
| 作者 | 杨馥翡（FIN），新闻传播学院 · 网络与新媒体（智能传播） |
| 面向谁 | 课程评审老师、同学、对设计 / 新媒体感兴趣的人 |
| 核心价值 | 用「逛像素小店」代替「翻作品列表」：访客可以认识作者、浏览 4 个代表作并跳转在线作品，还能画画、给店主换装、逛房间、看日常记录与追番 |

### 设计目标

1. **可探索**：不用读说明，点场景中的物品就能发现内容。
2. **有记忆点**：蓝白像素小店 + FIN / 小幽灵 / 白猫组成的治愈氛围。
3. **完成任务**：3 步内从首页到达任意作品外链；每次操作有即时反馈。
4. **可玩**：Canvas 绘画、拖拽换装、飞行小游戏、房间探索与拍照记录。
5. **可交付**：桌面 / 手机均可用，支持 GitHub Pages 子路径部署，并附带可离线双击打开的单文件 HTML。

### 设计理念

**「可以走进去的小店」**：店外是第一印象（左侧名片 + 店门 + 在展作品条），店内是工作室（电脑 = 简介、作品墙、画架、衣帽间、书架、复古电视机等）。角色同时是装饰与互动对象，让页面像一个小小的游戏世界。详细规范见 [Design.md](./Design.md)。

---

## 二、文档索引（按课程项目文档清单）

| 文档 | 内容 |
| --- | --- |
| [Readme.md](./Readme.md) | 说明书：项目简介、文档索引、技术栈、目录结构、功能与部署说明（本文件） |
| [Brief.md](./Brief.md) | 任务书：背景、目标、可衡量验收标准、范围、交付物、约束 |
| [PRD.md](./PRD.md) | 产品需求文档：用户场景、信息架构、功能需求、异常状态、数据与非功能需求 |
| [Plan.md](./Plan.md) | 项目计划：阶段里程碑、迭代路线、分工与工具、风险应对、下一步清单 |
| [Design.md](./Design.md) | 设计规范：色彩令牌、字体、像素组件、动效、场景坐标、素材规范、响应式与无障碍 |
| [Skills.md](./Skills.md) | 项目技能：素材切图与背景修补、单文件打包、CDP 验证、响应式像素舞台等可复用方法 |
| [Agent.md](./Agent.md) | Agent 行为准则：模型与工具、真实与诚信、可验证闭环、素材安全、质量门禁 |
| [Handoff.md](./Handoff.md) | 交接说明：快速开始、目录导航、修改手册、素材重建、GitHub Pages 部署与排障 |
| [info.md](./info.md) | 简历信息与 4 个代表作链接（`photo.jpg` 当前为明确标注的占位图，待本人替换） |
| [Testing.md](./Testing.md) | 测试用例、回归结果与 37 轮真实迭代记录 |
| [Presentation.md](./Presentation.md) | 展示讲稿、演示路径、异常状态与 Q&A |

---

## 三、技术栈与工具

- 模型：DeepSeek-V4.1-Flash
- Agent：TraeCode（Trae CN）
- 其他：Node.js + React 19 + Vite 6 + 原生 CSS + HTML5 Canvas + lucide-react + sharp（构建期素材处理）
- 交互：Pointer Events（鼠标 / 触摸拖拽换装）、HTML5 Canvas（绘画工作台 / 飞行小游戏）
- 素材：参考插画 + AI 生成初稿 + 脚本抠底 / 切帧 / 去边 / 对齐，全部统一转换为 WebP

## 四、网站结构（Assignment5/）

```
Assignment5/
├─ index.html          # 首页：店外场景 + 进店探索 + 全部互动入口
├─ index01.html        # 二级页面：作品集 The Wall of Little Worlds（进入后直接打开作品墙）
├─ index02.html        # 二级页面：个人简介 About FIN（进入后直接打开简介与简历）
├─ assets/             # 83 个 WebP 素材（场景、角色、服装、房间、照片、番剧封面等）
├─ .nojekyll           # GitHub Pages 跳过 Jekyll，保留以下划线开头的文件
├─ Readme.md / Brief.md / PRD.md / Plan.md / Design.md / Skills.md / Agent.md / Handoff.md
├─ info.md             # 简历信息与 4 个代表作链接
├─ photo.jpg           # 个人照片占位图（请替换为本人照片）
├─ Testing.md / Presentation.md
```

`index01.html` 与 `index02.html` 复用同一套构建产物，通过入口标记 `window.__FIN_ENTRY__` 直接打开作品集 / 个人简介；关闭弹窗后即可继续浏览首页，也可通过 `index.html?page=works`、`index.html?page=about`、`index.html?page=interior` 进入对应内容。

## 五、本地运行与重新生成部署文件夹

```bash
npm install        # 安装依赖
npm run dev        # 开发预览，默认 http://localhost:5173
npm run build      # 生产构建，输出到 dist/
npm run preview    # 预览构建产物
npm run single     # 输出离线单文件：FINs-Art-Shop.html（内联全部 CSS / JS / 图片）
npm run github     # 重新生成可直接上传 GitHub Pages 的 Assignment5/ 文件夹
```

> 本机 Node 不在 PATH 时，请参考 [Handoff.md](./Handoff.md) 第 2 节用完整路径运行。
>
> `FINs-Art-Shop.html`（约 6.62MB）可直接双击用浏览器打开，无需服务器与网络即可浏览与互动（字体离线时回退到系统字体）。

## 六、目录结构（源码）

```
public/
  assets/
    scenes/     # 店铺外观、店内场景（WebP）
    sprites/    # 服装立绘、换装分层、幽灵、白猫、飞行精灵表
    props/      # 电脑、相机、游戏机、邮箱、复古电视机等独立道具
    rooms/      # 五个独立房间背景
    photos/     # 日常记录真实照片（保持原始清晰度）
    memory/     # 个人记忆照片墙占位素材
    anime/      # 6 张像素风番剧封面
    art/        # 四个作品封面
src/
  App.jsx                    # 场景 / 弹窗 / 服装 / 音效 / 欢迎 / Toast / 粒子 / 二级页入口
  assets.js                  # asset(path)：在线走相对路径，离线查 window.__ASSET_MAP__
  data/
    projects.js              # 四个真实作品数据
    wardrobe.js              # 6 套服装、发饰与配件、按服装对齐的 anchor/adjust 配置
    rooms.js                 # 五个房间与成长时间线内容
    photos.js                # 日常记录照片配置
    anime.js                 # B 站追番精选与详情链接
    mailbox.js               # 邮箱表单服务配置、校验与频率限制
    environment.js           # 动态天气与昼夜状态
  hooks/useDialog.js         # 弹窗焦点管理、Esc 关闭、滚动锁定
  components/
    Navigation.jsx           # 顶部导航与移动端底部导航
    StoreFront.jsx           # 店外场景：名片、店门、在展作品条、邮箱、角色
    ShopInterior.jsx         # 店内工作室与全部家具热点
    RoomDirectory.jsx / RoomScene.jsx # 房间目录与独立房间
    FinSprite.jsx / PixelCharacter.jsx # 分层换装角色与场景角色
    Wardrobe.jsx             # 衣帽间：服装 / 发饰 / 特殊配件
    AboutMe.jsx              # 个人简介（中英切换、专业技能、联系方式）
    PortfolioGallery.jsx / ProjectModal.jsx # 作品墙与作品详情
    DrawingStudio.jsx        # Canvas 绘画工作台
    FlightGame.jsx           # FIN's Sky Hop 飞行小游戏
    PhotoDiary.jsx           # 日常记录拍立得相册
    Mailbox.jsx              # 门口邮箱写信弹窗
    AnimeTV.jsx              # 复古电视机追番弹窗
    InfoModal.jsx / Modal.jsx / PixelIcon.jsx / GameHud.jsx / Cat.jsx / EnvironmentLayer.jsx
  styles*.css                # 设计令牌、场景、弹窗、响应式、邮箱、电视机样式
tools/
  build-single-html.mjs      # 打包离线单文件 HTML
  build-github-folder.mjs    # 生成 Assignment5/ 部署文件夹（含二级页面与文档）
  ...                        # 素材拆分、处理与对齐脚本
```

## 七、已实现的主要功能

| 模块 | 功能 |
| --- | --- |
| 店外首页 | 店铺外观、左侧 FIN 名片、在展作品条、店门进店、白猫 / 小幽灵 / 邮箱互动、电话与邮箱可点击 |
| 首次欢迎弹窗 | 像素风欢迎卡，主按钮「先在店外探索」、次按钮「进入店内」；`fin-shop-welcomed` 记住状态，顶栏可重新打开 |
| 个人简介 AboutMe | 中英切换、资料卡、专业技能（剪辑 / 设计 / 策划 / 拍摄）、兴趣标签、抖音 / GitHub / 电话 / 邮箱链接 |
| 作品集与作品详情 | 4 个真实代表作：在线作品与 GitHub 双外链；`index01.html` 可直接进入作品墙 |
| Canvas 绘画工作台 | 8 色、笔刷大小、橡皮、撤销、清空确认、下载 PNG、触摸绘制 |
| 店主换装系统 | 6 套服装（蓝白制服、可爱学院风、休闲游戏风、工作围裙、梦幻星空风、Cosplay）+ 5 种发饰 / 配件；配件按每套服装的 `anchor / adjust` 对齐；保存到 `fin-look`，所有场景与刷新保持一致 |
| 房间探索系统 | ROOMS 房间目录进入：作品展览室、个人记忆照片室、创作工作室、店主衣帽间、成长档案室 |
| 日常记录空间 | 拍立得相册、分类筛选、点击放大、键盘左右切换、移动端横滑；真实照片保持原始清晰度 |
| 个人记忆照片墙 | 独立数据配置、缩略图懒加载、点击放大查看原图（占位素材待替换） |
| 成长时间线 | 五张成长档案卡，点击查看阶段故事与标签 |
| 动态天气与昼夜 | 清晨 / 白天 / 黄昏 / 夜晚 × 晴天 / 雨天 / 雪天，支持自动时间与随机天气、简化特效；切换不打断音乐 |
| 飞行小游戏 FIN's Sky Hop | 多帧精灵动画（IDLE / FLY / RISE / FALL / HURT / GAME OVER / COLLECT）、云柱障碍、爱心、三种主题、暂停与最高分 |
| 门口邮箱 MAILBOX | 复古信封 / 信纸表单，前端校验、蜜罐、频率限制、失败保留内容；默认 Formsubmit.co，可切换 Formspree |
| 复古电视机 TV | 店内右上墙面点击打开追番频道：6 部精选 B 站番剧像素封面，点击当前页直接进入对应 B 站详情页，底部入口进入追番列表 |
| 响应式与无障碍 | 桌面与 390px 移动端无横向溢出；skip link、`:focus-visible`、`role="dialog"`、Esc 关闭、`prefers-reduced-motion` |

## 八、四个代表作（数据）

| 序号 | 作品 | 在线作品 | 源码仓库 |
| --- | --- | --- | --- |
| Assignment 1 | 绿野仙踪 · AI 动画短片 | https://fin0007.github.io/Assignment1/ | https://github.com/fin0007/Assignment1 |
| Assignment 2 | 玲玲 00 的绘画小屋 | https://fin0007.github.io/Assignment2/ | https://github.com/fin0007/Assignment2 |
| Assignment 3 | 沉默的螺旋 · 传播学交互实验 | https://fin0007.github.io/Assignment3/ | https://github.com/fin0007/Assignment3 |
| Assignment 4 | 彭宇案 · 一场舆论悬案十六年 | https://fin0007.github.io/Assignment4/ | https://github.com/fin0007/Assignment4 |

## 九、测试与部署状态

- 生产构建全链路回归通过：五房间、换装保存 / 刷新、天气昼夜、时间线、邮箱、联系方式、电视机追番；控制台 0 报错、0 失败请求。
- 本地静态服务模拟 `/Assignment5/` 子路径：135 个请求全部 200，87 个文件全部 200，0 404。
- 离线单文件：内联 83 个 WebP，含邮箱与电视机追番流程均正常，0 报错。
- 已生成可直接上传的 `Assignment5/` 部署文件夹：101 个文件、5.32MB，包含 `index.html / index01.html / index02.html`、`assets/`、`.nojekyll` 与全部项目文档。
- **尚未推送到 GitHub**：本机没有 git 命令；将 `Assignment5/` 内的全部文件上传到 `fin0007/Assignment5` 仓库根目录，并在仓库 `Settings → Pages` 选择 `main` 分支 `/ (root)`，即可通过 `https://fin0007.github.io/Assignment5/` 访问。详细步骤见 [Handoff.md](./Handoff.md) 第 6 节。

## 十、已知局限与待补充

- **个人照片**：`photo.jpg` 目前是带 `PHOTO PLACEHOLDER` 标注的占位图，需替换为本人真实照片（不要使用 AI 生成的人物照片冒充）。
- **照片墙占位内容**：个人记忆照片墙仍有 6 个占位条目，待补充真实照片与标题 / 日期 / 描述。
- **邮件服务**：默认 Formsubmit.co 需首次寄信后在收件邮箱点击激活；推荐配置 Formspree 端点。
- **眨眼动画**：现有素材未提供闭眼帧，`blink` 复用 `idle`。
- **浏览器覆盖**：自动化仅用 Chromium 内核 Edge 验证，Safari / Firefox 未实测。
- **离线单文件**：约 6.62MB，首次打开需等待读盘；线上字体为非阻塞加载，离线回退系统字体。

## 十一、素材说明

- 场景、角色、道具与作品封面来自参考素材与项目原有素材，统一转换为 WebP 并存放于 `public/assets/`；旧版未使用素材归档在 `archive/`，不参与部署。
- 换装采用分层 Sprite：基础 / 服装合并层 480×600，叠加服装覆盖层、发饰层与特殊配件层；`FinSprite.jsx` 按当前服装读取 `wardrobe.js` 中的 `anchor / adjust` 做百分比偏移与缩放，确保不同服装的眼镜、胸针、发箍、蝴蝶结与翅膀对齐。
- 复古电视机与 6 张番剧封面为项目内原创绘制的像素素材（`public/assets/props/tv.webp`、`public/assets/anime/*.webp`），沿用网站蓝 / 奶油 / 浅紫 / 星光金配色，未使用官方版权图。
- 日常记录照片为用户提供的真实照片，保持原始清晰度、不加像素化滤镜；个人记忆照片墙占位图明确标注替换位置。
- 处理流程与阈值见 [Design.md](./Design.md) 第 7 节与 [Skills.md](./Skills.md)。
