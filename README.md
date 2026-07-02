# FU—Liquiglass

[中文](#中文介绍) · [English](#english-introduction)

> 一个面向 Codex 的开源 UI 美化 Skill，把普通网页升级为克制、清晰、可访问的 Apple 风格液态玻璃体验。

![FU—Liquiglass 桌面端液态玻璃导航效果](docs/images/desktop-navigation.jpg)

## 中文介绍

### 它是什么

FU—Liquiglass 是一个用于网页设计与前端实现的 Codex Skill。它把“液态玻璃”拆解为一套可复用的设计与工程系统，而不只是简单添加 `backdrop-filter`。

它可以帮助 Codex：

- 先诊断已有前端的层级、对齐、间距、字体、响应式和可访问性问题；
- 在保留现有框架、业务逻辑、页面内容和品牌风格的前提下优化 UI；
- 设计半透明导航栏、下拉菜单、卡片、浮层和操作按钮；
- 实现背景模糊、折射感、玻璃染色、边缘高光与空间阴影；
- 添加克制的 hover、展开、收起和状态切换动效；
- 适配桌面端、平板和移动端触屏交互；
- 补齐键盘操作、焦点样式、减少动态效果和高对比度模式；
- 检查浏览器降级方案和大面积模糊造成的性能问题；
- 在保留现有框架和内容的前提下，美化已有网页。

### 使用效果

使用 FU—Liquiglass 后，Codex 会优先从背景、玻璃层级、文字可读性和交互方式整体设计页面，而不是堆叠透明度和模糊参数。

#### Before / After 演示

仓库内置了一个对比演示页：左侧复刻最开始的参考网页结构，右侧展示使用 FU—Liquiglass 后的液态玻璃优化结果。

![FU—Liquiglass Before / After 对比演示](docs/images/before-after-showcase.jpg)

```text
skill/fu-liquiglass/assets/demo/before-after.html
```

#### 劣质 AI 感练习页

如果想演示“先给 Codex 一个很糟糕的 AI 生成网页，再用 FU—Liquiglass 优化它”，可以打开这个故意做坏的练习页面：

![劣质 AI 感练习页](docs/images/ai-slop-before.jpg)

```text
skill/fu-liquiglass/assets/demo/ai-slop.html
```

可以用这个提示词做演示：

```text
使用 $fu-liquiglass 优化 ai-slop.html，让它从劣质 AI 生成感变成克制、清晰、有苹果官网质感的液态玻璃网页。
```

优化后的示例效果：

![FU—Liquiglass 优化后的 AI 页面](docs/images/ai-slop-optimized-desktop.jpg)

典型效果包括：

- 普通导航升级为带背景折射感的透明玻璃导航；
- 菜单拥有方向性边缘高光和柔和空间阴影；
- 桌面端支持 hover、点击、键盘焦点和 `Escape` 关闭；
- 移动端自动切换为适合触屏的密实玻璃菜单；
- 不支持背景模糊的浏览器仍能获得清晰、可用的界面；
- 用户开启“减少动态效果”后自动减弱装饰动画。

#### 桌面端

![桌面端下拉菜单效果](docs/images/desktop-navigation.jpg)

#### 移动端

<img src="docs/images/mobile-navigation.jpg" width="390" alt="FU—Liquiglass 移动端液态玻璃菜单效果">

### 安装

克隆仓库，并把 Skill 目录复制到 Codex Skills 文件夹：

```bash
git clone https://github.com/gerrywrittenhousea76-design/fu-liquiglass-skill.git
cp -R fu-liquiglass-skill/skill/fu-liquiglass ~/.codex/skills/
```

如果 Skill 没有立即出现，请重启 Codex。

### 使用方法

明确调用：

```text
使用 $fu-liquiglass，把当前网页的导航栏改造成响应式 Apple 风格液态玻璃导航。
```

也可以直接描述目标：

```text
优化这个网页的整体 UI。使用克制的液态玻璃设计，加入半透明导航、
背景折射、边缘高光、hover 展开和移动端菜单，同时保证文字清晰和性能。
```

优化已有前端项目时，推荐使用：

```text
使用 $fu-liquiglass 审计并优化当前前端 UI。保留现有技术栈、业务逻辑、
页面内容和品牌风格，先修复层级、对齐、间距、字体和响应式问题，再选择性地
为导航、工具栏、筛选器和浮层加入克制的液态玻璃效果。不要把表格、表单和
高密度数据区域全部透明化。完成后检查桌面端与移动端，并运行项目原有检查。
```

对于财务、后台和数据看板，应遵循“玻璃用于界面层级，实色用于核心数据”：
导航、侧边栏、筛选器和弹窗可以体现材质感；表格、图表、金额和关键状态必须优先保证可读性与扫描效率。

适合的使用场景：

- 官网、产品页和品牌落地页；
- 导航栏、菜单、浮层和控制中心；
- 需要 Apple 风格质感的现有 React、Vue、Next.js 或静态网页；
- 对已有液态玻璃效果进行审美、交互、可访问性和性能检查。

### 内置审计

检查任意前端项目是否具备液态玻璃设计所需的基础保障：

```bash
node skill/fu-liquiglass/scripts/liquiglass-audit.mjs /path/to/project
node skill/fu-liquiglass/scripts/liquiglass-audit.mjs /path/to/project --strict
```

审计内容包括：

- `backdrop-filter` 与 Safari 兼容；
- 不支持模糊时的清晰降级；
- `prefers-reduced-motion`；
- 键盘焦点样式；
- 响应式布局；
- 玻璃设计变量；
- 边缘高光；
- 强制颜色模式。

### 项目结构

```text
skill/fu-liquiglass/
├── SKILL.md
├── agents/openai.yaml
├── assets/demo/
├── references/
│   ├── visual-system.md
│   ├── implementation.md
│   └── qa-checklist.md
└── scripts/liquiglass-audit.mjs
```

直接打开 `skill/fu-liquiglass/assets/demo/before-after.html`，即可查看 Before / After 对比演示；打开 `skill/fu-liquiglass/assets/demo/index.html` 可查看 After 的完整无依赖演示页面。

### 设计声明

FU—Liquiglass 使用原创代码和原创演示素材复现液态玻璃的材质、层级、交互与动效原则，不包含 Apple 商标、产品图片、专有字体文件或受保护的网站内容。

### 联系方式

- GitHub：[@gerrywrittenhousea76-design](https://github.com/gerrywrittenhousea76-design)
- 问题与建议：[提交 Issue](https://github.com/gerrywrittenhousea76-design/fu-liquiglass-skill/issues)

---

## English introduction

### What it is

FU—Liquiglass is an open-source Codex Skill for designing and implementing polished, Apple-inspired liquid-glass web interfaces. It treats glass as a reusable visual and engineering system rather than a single `backdrop-filter` declaration.

It helps Codex:

- audit hierarchy, alignment, spacing, typography, responsiveness, and accessibility before changing visual effects;
- refine an existing frontend while preserving its framework, business logic, content, and product identity;
- design translucent navigation, dropdowns, cards, overlays, and controls;
- implement background blur, refraction, tint, edge highlights, and spatial shadows;
- add restrained hover, expansion, closing, and state-transition motion;
- adapt interactions for desktop, tablet, and mobile touch layouts;
- provide keyboard support, visible focus, reduced-motion, and forced-colors behavior;
- audit browser fallbacks and performance risks caused by oversized blurred surfaces;
- improve an existing website without replacing its framework or content.

### What the result looks like

FU—Liquiglass guides Codex to design the background, material hierarchy, readability, and interaction model as one coherent system instead of stacking arbitrary transparency and blur values.

#### Before / After demo

The repository includes a comparison page: the left side recreates the first reference page structure, while the right side shows the FU—Liquiglass upgrade.

![FU—Liquiglass Before / After showcase](docs/images/before-after-showcase.jpg)

```text
skill/fu-liquiglass/assets/demo/before-after.html
```

#### Bad AI baseline page

To demonstrate improving an intentionally overcooked AI-generated website with FU—Liquiglass, open this deliberately flawed practice page:

![Bad AI baseline page](docs/images/ai-slop-before.jpg)

```text
skill/fu-liquiglass/assets/demo/ai-slop.html
```

Example demo prompt:

```text
Use $fu-liquiglass to refine ai-slop.html from an overcooked AI-generated page
into a restrained, readable, Apple-inspired liquid-glass website.
```

Optimized example:

![AI page refined with FU—Liquiglass](docs/images/ai-slop-optimized-desktop.jpg)

Typical outcomes include:

- standard navigation transformed into a translucent, background-reactive glass surface;
- menus with directional edge light and restrained spatial shadows;
- desktop support for hover, click, keyboard focus, and `Escape` closing;
- a denser touch-friendly glass menu on mobile;
- readable opaque fallbacks when backdrop blur is unsupported;
- reduced decorative motion when the user enables reduced-motion preferences.

#### Desktop

![Desktop liquid-glass dropdown navigation](docs/images/desktop-navigation.jpg)

#### Mobile

<img src="docs/images/mobile-navigation.jpg" width="390" alt="FU—Liquiglass mobile liquid-glass menu">

### Installation

Clone the repository and copy the Skill into your Codex Skills directory:

```bash
git clone https://github.com/gerrywrittenhousea76-design/fu-liquiglass-skill.git
cp -R fu-liquiglass-skill/skill/fu-liquiglass ~/.codex/skills/
```

Restart Codex if the Skill does not appear immediately.

### Usage

Invoke the Skill explicitly:

```text
Use $fu-liquiglass to redesign this navigation as a responsive,
Apple-inspired liquid-glass interface.
```

Or describe the desired outcome naturally:

```text
Refine this website with restrained liquid-glass styling, translucent navigation,
background refraction, edge highlights, hover expansion, and a mobile menu.
Keep the text readable and the implementation performant.
```

Good use cases include:

- product websites, brand landing pages, and studio homepages;
- navigation bars, dropdowns, control centers, cards, and overlays;
- existing React, Vue, Next.js, or static websites that need a premium material system;
- visual, interaction, accessibility, and performance reviews of existing glass UI.

### Built-in audit

Audit a frontend project for essential liquid-glass safeguards:

```bash
node skill/fu-liquiglass/scripts/liquiglass-audit.mjs /path/to/project
node skill/fu-liquiglass/scripts/liquiglass-audit.mjs /path/to/project --strict
```

The audit checks:

- `backdrop-filter` and Safari compatibility;
- readable fallbacks when blur is unsupported;
- `prefers-reduced-motion`;
- keyboard focus styling;
- responsive layout;
- reusable glass design tokens;
- specular edge highlights;
- forced-colors support.

### Project structure

```text
skill/fu-liquiglass/
├── SKILL.md
├── agents/openai.yaml
├── assets/demo/
├── references/
│   ├── visual-system.md
│   ├── implementation.md
│   └── qa-checklist.md
└── scripts/liquiglass-audit.mjs
```

Open `skill/fu-liquiglass/assets/demo/before-after.html` to view the Before / After showcase, or open `skill/fu-liquiglass/assets/demo/index.html` for the standalone After demo.

### Design statement

FU—Liquiglass reproduces material, hierarchy, interaction, and motion principles with original code and original demo assets. It does not include Apple trademarks, product imagery, proprietary font files, or protected website content.

### Contact

- GitHub: [@gerrywrittenhousea76-design](https://github.com/gerrywrittenhousea76-design)
- Feedback and support: [Open an Issue](https://github.com/gerrywrittenhousea76-design/fu-liquiglass-skill/issues)

## License

MIT
