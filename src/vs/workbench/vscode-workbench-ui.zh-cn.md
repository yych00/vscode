# VS Code UI：Workbench（工作台）实现与设计思路（深入版）

> 本文聚焦 VS Code 的 UI 工作台（Workbench）：它如何启动、如何创建各个区域（Part）、如何用 Grid 做整体布局、如何承载 Views/Editors、以及如何通过贡献点把功能模块“接入”到 UI。
>
> 适用范围：主要针对 Desktop/Web 的 Workbench UI（`src/vs/workbench/*`），Remote 场景会在文末点到。

---

## 0. 先给一个结论性的框架

Workbench UI 的核心可以分成三层：

1. **外壳与生命周期（启动/服务/DOM 根容器）**：负责把工作台“跑起来”，创建主容器并初始化全局能力。
2. **整体布局（Grid + Part）**：把标题栏、活动栏、侧边栏、编辑器区、面板、状态栏等组合为可调整/可持久化的布局。
3. **内容承载（Views / Editors / Contributions）**：在 Part 里承载具体功能（Explorer/SCM/Terminal/Editors…），并用贡献点机制把功能模块按需接入。

从源码阅读的角度，最建议的主线是：

- `src/vs/workbench/browser/workbench.ts`（启动与创建 Part 容器）
- `src/vs/workbench/browser/layout.ts`（Grid 布局结构与布局状态）
- `src/vs/workbench/browser/part.ts`（Part 基类：create/layout/visible）

---

## 1. Workbench 启动：从“启动函数”到“界面出现”

### 1.1 启动入口（Workbench 级）

关键类：`Workbench`（继承自 `Layout`）。

- 文件：`src/vs/workbench/browser/workbench.ts`
- 关键方法：`startup()`

在 `startup()` 里可以看到一个非常典型的顺序（简化表达）：

1. 初始化/注册服务（ServiceCollection + InstantiationService）
2. `initLayout(accessor)`：准备布局服务、状态、监听
3. 启动 registries / contributions（各种功能模块开始“注册自己”）
4. `renderWorkbench(...)`：创建 Workbench 根 DOM、创建每个 Part 的 DOM 容器并调用 `part.create(...)`
5. `createWorkbenchLayout()`：把各 Part 组合成 `SerializableGrid`
6. `layout()`：按窗口尺寸做首次布局
7. `restore(...)`：恢复编辑器、视图等状态

设计意图：

- **先服务、后 UI**：UI 创建时可以直接从 DI 拿到需要的服务。
- **先创建 Part，再组合布局**：布局系统只负责摆放 Part，不负责 Part 内部的内容构建。

### 1.2 Workbench 根容器与 Part 容器创建

关键方法：`renderWorkbench(...)`

它会：

- 给根容器加 class（平台、浏览器、layout 状态类）
- 创建各个 Part 的容器（div/footer）并设置 role、id、class
- 调用 `this.getPart(id).create(partContainer, options)`

这一步解决的是“把每个区域放到 DOM 里”，但还没有决定它们在页面上的位置与大小。

---

## 2. Part：Workbench 的“区域单元”

### 2.1 Part 的抽象

- 文件：`src/vs/workbench/browser/part.ts`
- 核心概念：Part 既是一个 UI 组件，也是一块可被布局系统管理的 `ISerializableView`。

`Part` 通常具备：

- `create(parent)`：创建 title/content（以及可选 header/footer）
- `layout(width, height)`：根据给定尺寸布局自身内容
- `onDidVisibilityChange`：可见性变化事件（隐藏/显示时通知布局服务）

设计意图：

- “整体布局”只关心 Part 的边界（大小、位置、显隐）。
- “区域内部”由 Part 自己控制（比如 Activity Bar 内部按钮怎么排、Panel 内部标题栏怎么画）。

### 2.2 具体 Part 的实现位置

通常在：`src/vs/workbench/browser/parts/**`。

例如：

- Activity Bar：`src/vs/workbench/browser/parts/activitybar/activitybarPart.ts`
- Panel：`src/vs/workbench/browser/parts/panel/panelPart.ts`
- Side Bar、Status Bar、Editor Part 等类似。

阅读建议：随便挑一个 Part（例如 Activity Bar），先读它的 `create*Area()` 与 `layout()`，再回到 `layout.ts` 看它在整体 Grid 中的位置。

---

## 3. 整体布局：Grid（可序列化网格）+ Layout 状态机

### 3.1 为什么要用 Grid，而不是纯 CSS

Workbench 的布局需求非常“IDE 化”，仅靠 CSS 不容易优雅实现：

- 多区域可拖拽调整尺寸（sidebar/panel/auxbar…）
- 区域可自由显隐（Zen Mode、toggle panel、移动 sidebar）
- 布局状态需要持久化与恢复（宽高、位置、最大化、上次状态）

因此 VS Code 使用了 Grid 组件：

- 基础 Grid：`src/vs/base/browser/ui/grid/grid.ts`
- Workbench 使用 `SerializableGrid`，可把布局树序列化/反序列化（用于恢复/存储）。

### 3.2 Layout 关键实现文件

- 文件：`src/vs/workbench/browser/layout.ts`

你可以把它理解成：

- **LayoutService 的实现者**（Workbench 自己就是 `IWorkbenchLayoutService`）
- **布局状态的管理者**（LayoutStateModel + Storage）
- **Grid 的组装者**（createGridDescriptor + createWorkbenchLayout）
- **布局操作的执行者**（toggle panel、setSidebarHidden、resizePart 等）

### 3.3 createWorkbenchLayout：把 Part 拼成 Grid

关键方法：`createWorkbenchLayout()`

做的事：

- 通过 `getPart(Parts.X)` 拿到各 Part（titlebar/editor/activitybar/panel/sidebar/statusbar/auxbar/banner…）
- 建立 `viewMap`：把 `Parts` 枚举映射到具体 view
- `SerializableGrid.deserialize(createGridDescriptor(), { fromJSON })` 生成 Grid 实例
- 把 grid element 插入主容器 `mainContainer`

这一步是“整体布局”的核心组装点。

### 3.4 createGridDescriptor：定义布局树结构

关键方法：`createGridDescriptor()`

它生成的结构大致是：

- 垂直方向：
  - TitleBar
  - Banner（通常隐藏）
  - Middle Section（核心区域：activitybar/sidebar/editor/panel/auxbar 的组合）
  - StatusBar

Middle Section 内部根据状态（sidebar 在左/右、panel 在下/右等）动态排列。

你在这里会看到每个 leaf 节点：

- `data: { type: Parts.XXX_PART }`
- `size`：初始尺寸（来自 stateModel 初始化值）
- `visible`：是否可见（来自 stateModel runtime 值）

这也是为什么你会在 `layout.ts` 中频繁看到：

- `LayoutStateKeys.SIDEBAR_HIDDEN`
- `LayoutStateKeys.PANEL_SIZE`
- `LayoutStateKeys.PANEL_POSITION`

### 3.5 LayoutStateModel：布局状态持久化

`layout.ts` 内部有 `LayoutStateModel`（以及一堆 LayoutStateKeys）。它的核心职责：

- 启动时从 storage/config 读初始状态
- 运行时维护“当前状态”（runtime）
- 在合适时机写回 storage

典型状态包括：

- Part 是否隐藏、大小、位置（sidebar/panel/auxbar）
- Zen Mode 开关
- 是否全屏/最大化（与 window 状态联动）

设计意图：

- UI 布局能“记住上次你怎么摆”。

---

## 4. Views：侧边栏/面板里的内容从哪来

### 4.1 ViewContainer 与 ViewDescriptor

Side Bar / Panel 内部通常承载“视图容器”（View Container），比如：

- Explorer、Search、SCM、Run & Debug、Extensions
- Terminal、Problems、Output、Debug Console 等（多在 Panel）

每个视图/视图容器的注册与显示，一般通过 ViewDescriptor 系统完成（分散在各个 contribution 中）。

从 Workbench 的角度：

- Side Bar/Panel 这些 Part 提供“壳”与切换/布局能力
- 具体 View 的注册、实例化、显示由 view/pane 相关服务协调

提示：当你想追踪“某个 view 为什么会出现在侧边栏”，搜索它的 view id（例如 `workbench.view.explorer`）通常能定位到 contribution 注册点。

### 4.2 PaneComposite：复合区域切换

Side Bar / Panel 常见是一组可切换的 composite（例如 Panel 里 Terminal/Problems/Output…）。

对应代码集中在 Workbench 的 pane composite 体系：

- `src/vs/workbench/browser/panecomposite.ts`
- `src/vs/workbench/browser/parts/paneCompositePart.ts`
- `src/vs/workbench/browser/parts/paneCompositePartService.ts`

阅读建议：从 `PanelPart` 或 `SideBarPart` 找到其基类（往往是 `AbstractPaneCompositePart` 之类）再顺藤摸瓜。

---

## 5. Editors：编辑器区域（Editor Part）与 Monaco 的关系

### 5.1 Editor Part 负责“编辑器容器与组布局”

Editor 区域本身也是一个 Part（`Parts.EDITOR_PART`），它在整体 Grid 中占据核心区域。

Editor Part 内部通常会管理：

- Editor Groups（分组、网格、垂直/水平拆分）
- Tabs、编辑器标题、编辑器 action
- 各种 editor input（文本、diff、notebook、webview…）

Monaco Editor（`src/vs/editor/*`）负责的是“文本编辑器内核”，并不直接决定 Workbench 的整体 UI 布局。

### 5.2 Editor Groups Service

布局层经常会调用 editor groups 的信息（例如决定 editor area 的最大尺寸、centered layout 等），对应服务：

- `IEditorGroupsService`

当你看见 `layout.ts` 引入 `IEditorGroupsService`，通常是为了把“工作台布局”与“编辑器组布局”串起来。

---

## 6. Actions/Commands：UI 行为如何挂到系统上

### 6.1 LayoutActions：布局相关命令

布局切换（toggle sidebar/panel/statusbar、移动 sidebar、对齐 panel 等）集中在：

- `src/vs/workbench/browser/actions/layoutActions.ts`

它们通常通过 `Action2` + 菜单/命令注册，执行时调用 `IWorkbenchLayoutService` 来改变布局状态。

典型链路：

- 用户点击菜单/命令
- 触发 Action handler
- handler 调用 `layoutService.setPanelHidden(...)` / `layoutService.setSideBarHidden(...)`
- `layout.ts` 更新 stateModel + 更新 grid view visible/size + 触发布局

### 6.2 Contribution：功能模块如何接入 UI

VS Code 大量 UI 功能不是由一个中央文件硬编码，而是由各模块“贡献”进来：

- 注册命令
- 注册 view/panel
- 注册 editor 类型
- 注册状态栏项、活动栏项等

这也是为什么阅读时，你经常会从 `workbench.ts` 的启动过程跳到各种 `workbench/contrib/**`。

---

## 7. Theme/Style：主题与样式如何影响 UI

Workbench 的主题系统一般通过：

- 主题 service（颜色、token、CSS 变量）
- theming participants（在主题变化时注入/更新样式）

Part 往往会订阅 theme change，并在 `updateStyles()` 时刷新。

你可以从以下入口继续追：

- `src/vs/workbench/services/themes/browser/workbenchThemeService.ts`

---

## 8. 读源码的“定位套路”（很实用）

1. 想找“整体布局怎么摆”：从 `layout.ts` 的 `createGridDescriptor()` 和 `createWorkbenchLayout()` 开始。
2. 想找“某个区域内部怎么画”：去 `browser/parts/**` 找对应 Part，然后看其 `create` 与 `layout`。
3. 想找“某个视图/按钮/面板怎么来的”：用 view id / command id 搜索到 contribution 注册点。
4. 想找“为什么状态能记住”：沿 `LayoutStateModel` 或 storage keys 往下看。

---

## 9. Remote 场景与 Workbench UI 的关系（点到为止）

Remote 场景下 Workbench UI 的结构（Part/Grid/Views）基本不变，变化主要在：

- 文件系统与终端等能力由远端提供（通过 service/IPC 抽象接入）
- 扩展宿主通常在远端

因此学习 UI Workbench 时可以先忽略 Remote，把它看成“服务实现的替换”，而不是“UI 架构重写”。

---

## 10. 推荐继续阅读的关键文件清单

- 启动与 Part 容器创建：`src/vs/workbench/browser/workbench.ts`
- 整体布局与布局状态：`src/vs/workbench/browser/layout.ts`
- Part 抽象：`src/vs/workbench/browser/part.ts`
- 布局相关命令：`src/vs/workbench/browser/actions/layoutActions.ts`
- 一个具体 Part 示例：`src/vs/workbench/browser/parts/activitybar/activitybarPart.ts`
- PaneComposite 体系：`src/vs/workbench/browser/panecomposite.ts`
- 主题：`src/vs/workbench/services/themes/browser/workbenchThemeService.ts`

如果你希望我再进一步把 “Workbench 布局相关” 画成一张 mermaid 架构图，并补一条“切换 Panel 显隐”的真实调用链（按关键方法串联），告诉我你更关心 Desktop 还是 Web 运行时。
