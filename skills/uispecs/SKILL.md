---
name: uispecs
description: 在任意项目里为「还没有 UI」的产品生成网页、应用界面、后台看板、工具工作台或单文件 HTML 原型时使用（无论用户是否点名 UISpecs）：自动补全设计规格、定 Product Layout × 全库 Brand 锁定单源设计系统、协同 anti-ai-slop / hallmark / ui-ux-design / impeccable / interfaces 落稿并真机看图打磨。
---

# UISpecs · 外部项目生成入口

> 只做四步：补全规格 → 定 Product Layout × Brand 拿 Token → 技能协同落稿 → 真机看图打磨。不写任何考评台账文档。

## 1. 自动补全规格（用户只说大白话时由 AI 自己补齐）
1. 读目标项目 `README` / `package.json` / 路由与数据模型。
2. 若用户只给了一句需求，**不要反问**，AI 自动补全：
   - 8–12 条能互相对账的真实业务样本数据（禁用“示例1/测试A”）；
   - 1 个产品专属实体视觉锚（如终端日志流、实时曲线图、物理票据/印章、实时样张舞台）。

## 2. 定 Product Layout（骨架与疏密）× Brand（全库品牌单源锁定 Token）
- **第一步：按产品动作定 1 个 Layout**（见 `content/layouts/product--*.md` 与 `/ai/layout-presets.json`，只管骨架与疏密，不写死色值）：
  - AI 入口/检索 → `product--single-focal-prompt`（单主角居中 + 大留白）
  - 实时参数/样张生成工具 → `product--bottom-dock-workbench`（中央舞台 + 底部悬浮坞）
  - 代码/图表/AI 对比编辑 → `product--dual-pane-split-stage`（左右双窗对照）
  - 工单/缺陷/笔记/权限台 → `product--three-column-triage`（三栏主从分诊）
  - 目录/更新日志/档案站 → `product--asymmetric-ledger-index`（非对称账本索引）
  - 白板/节点画布 → `product--spatial-infinite-canvas`（全屏自由画布 + 边角浮坞）
  - 长文教程/硬件发布 → `product--full-bleed-band-editorial`（通栏色带叙事）
  - 政务查询/汇率计算 → `product--single-task-form-receipt`（单任务表单 + 物理回执）
  - 数据看板/监控驾驶舱 → `product--cockpit-dashboard`（内联指标带 + 主趋势舞台 + Top-5 实况流）
- **第二步：从 `content/brands/` 全库任选 1 个 Brand（单源锁定，不跨源混用）**：
  - 全库 `content/brands/designmd--*.md`（如 `Vercel`、`Linear`、`Claude`、`Stripe`、`Notion`、`Raycast`、`Supabase`、`Airbnb`、`Umami`、`Carbon`、`Wise`、`Family`、`Teenage Engineering`、`Daylight` 等）均可按产品气质直接选用，不再限制在少数几个固定选型；
  - 若选中带官方 React/Vue 组件库的体系（`Umami` 用 `@umami/react-zen`，`Carbon` 用 `@carbon/react`），直接引官方库；若无官方组件库且使用 React + Tailwind，统一搭配 `shadcn/ui` 原语底座 + 该 Brand 的 Token（见 `content/patterns/ui-specs--shadcn-tailwind-architecture.md`）。
  - 常见首选速查：中文中后台 → `Umami` / 工程控台 → `Carbon` / 暗色研发流 → `Linear` / 阅读知识库 → `Claude` / 黑白技术官网 → `Vercel` / 政务查询 → `cn-public`（三子档不混用）。

- **有本地 `$U`（`~/workspace/active/UISpecs`）时**：直接读 `content/brands/designmd--*.md`、`content/tokens/` 与 `content/PROJECT-SELECTION.md` 中选定行的数值，并**真正去读**命中场景对应的 `content/patterns/`、`content/layouts/`、`content/components/`、`content/a11y/` 与 **`content/motion/`（`ui-specs--motion-implementation.md`、`transitions.dev--*`）** 通用文章，学透表面语法、组件微动效与交互做法再用上，不要只抄颜色变量。
- **无本地仓库时**：可联网则拉 `https://hey-yx.com/ui-specs/ai/routing.json` 与 `/md/brands/designmd--*.md`、`/md/<path>` 原文阅读；离线直接按选中体系的色彩、字阶与表面语法执行。

## 3. 技能协同落稿（不只是 token，要骨架、质感与交互全到位）
- **骨架、反模板与去廉价感（必读 `anti-ai-slop`）**：
  - **严禁通用 SaaS 粘性顶栏壳（Header Trap）**：后台/工作台禁止套用「`48–56px` 顶栏（Logo + 3–5 个平铺功能 Tab 如概览/接口/测试/密钥 + 状态/主题切换）+ 下方单列拼盘」，必须按选中 `Product Layout` 落外壳（如左侧常驻队列/导航 + 右侧主工作区），视图按**用户动作/对象流**命名。
  - **禁止 2×2 四象限硬塞与拟物贴纸**：看板首屏只立 1 个舒展主趋势舞台，次要拆解放首屏下方自然延伸或进抽屉；现代金融/工具禁止硬画假印章、假条形码、锯齿纸边；密集列表禁用汉字单字头像或一排像素机器人头像（直接用纯文本姓名 + 状态圆点 + 角色文字）。
  - **表面与边框纪律**：禁用顶部 3–4 格独立 KPI 卡、禁用满屏浅底彩色胶囊（≤ 6 个）、**严禁边框线嵌套**、**禁止圆角警示竖线**、**禁止 AI 模糊彩虹光斑**；靠**三阶表面景深**、**半透明描边环 + 多层柔影**、按钮微高光与大标题负字距拉开真实质感。
- **构图、交互与微动效**：参照 `hallmark` 定主视觉节奏；参照 `ui-ux-design` 补齐默认/悬停/聚焦/选中/禁用/空/加载/错误态、键盘导航与 ARIA；参照 `content/motion/` 为组件加入克制顺滑的过渡微动效（150–260ms，不阻碍正常体验）。
- **质感打磨**：参照 `impeccable`（`craft-floor`）与 `interfaces` 做视觉减法与细节打磨，确保数字列 `tabular-nums` 右对齐、实体视觉锚有真实质感。

## 4. 四项硬门禁验收（缺一项禁止交付）
交付前必须用无头浏览器实测以下 4 项，并在最终汇报中列出实测结果（未实测严禁写“通过”）：
1. **外壳与结构核对**：自证页面外壳严格来自第 1 步选定的 `Product Layout`（工作台为左栏队列/导航 + 右侧工作区），未偷懒套用“52px 顶栏 + 平铺功能 Tab”通用壳。
2. **全状态真实切换校验**：在 DOM/交互中实际触发并检查过 `disabled`（禁用态）、`empty`（空态）与 `error`（错误态）的视觉一致性与对比度。
3. **五档视口零溢出实测**：在 **`1440×900`、`1280×800`、`768×1024`、`375×812`、`320×568`** 五档下实测 `scrollWidth <= innerWidth`；`1280×800` 截取实景图、`375×812` 首屏至少露出 **4–6 行主队列/主表**且无控件截断。
4. **键盘实操与第二轮减法评审**：用 `Tab` 与 `Enter` 逐一走通核心交互控件；对着 `1280×800` 实景图做一轮“遮住 Logo 和主色仍认得出产品”的减法评审，删掉冗余装饰与废话副标题后再交付。
