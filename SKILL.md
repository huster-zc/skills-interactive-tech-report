---
name: interactive-tech-report
description: Use when Codex needs to create or revise a Chinese single-file interactive technical research report or offline HTML web report with same-page hash routing, browser back/forward support, fixed sidebar navigation, clickable architecture diagrams, searchable/filterable catalogues, explicit dark and light themes, a bottom-left utility dock for search/theme/print, complete-report print styles, and mobile-responsive interactions.
---

# Interactive Tech Report

## Overview

用于生成中文主体的单文件交互式技术调研报告。目标不是普通长文页面，而是一个可离线打开、可导航、可搜索、可筛选、可切换黑暗/明亮双主题、可打印完整报告的专业报告型 Web artifact；专业术语、模型名、论文名、API 名和英文文献标题可保留英文。

## Core Pattern

优先采用 Vanilla HTML/CSS/JS，除非用户明确要求 React/Vue 或现有项目已有框架。默认输出一个自包含 `.html` 文件，CSS 和 JS 内联，外部链接只用于参考文献或官方来源。

报告应有三层结构：

1. **Cover / 架构入口**：第一屏展示报告主题、版本、日期、离线可用状态，以及一个可点击的架构图或流程图。
2. **Route Pages / 专题页面**：每个专题是 `<section class="route-page" data-page="...">`，通过 hash route 显示/隐藏。
3. **Interactive Catalogues / 交互图谱**：对模型、工具、文献、方案、风险项等结构化对象，使用卡片、筛选器、矩阵和详情弹窗表达。

模块切换必须是同一个 HTML 文档内的状态切换。点击架构节点、侧栏导航、搜索结果或“返回架构图”按钮时，只更新 URL hash 或 History API 状态，不加载新的 HTML 页面；浏览器后退/前进按钮必须能回到上一个专题模块。

如果封面架构图/流程图的节点表达系统组件、能力模块或执行环节，节点点击应进入独立详情路由，例如 `#/node?node=context`，而不是只跳到普通章节页。详情页应替换主体内容展示该节点的职责、输入输出、依赖、治理点和验证方式；进入节点页后不要继续保留封面流程图作为主体。

## Visual System

必须实现黑暗与明亮双主题，默认黑暗主题。两套主题都要是完整、可读、可长期浏览的报告界面，不能只通过全局 `opacity`、`filter`、`mix-blend-mode`、反色、半透明遮罩或灰蒙覆盖层伪装浅色主题。

- 使用 CSS variables 定义主题，推荐在 `:root[data-theme="dark"]` 与 `:root[data-theme="light"]` 上分别声明完整变量。黑暗主题示例：`--bg #06101c`、`--panel #0b1827`、`--panel2 #102236`、`--text #eef6ff`、`--muted #9eb2c8`、`--line #24405c`。明亮主题示例：`--bg #eaf2f8`、`--panel #ffffff`、`--panel2 #f3f8fc`、`--text #0e2538`、`--muted #5f7690`、`--line #c9d9e8`。
- 主题变量必须覆盖全局背景、侧栏、导航项、左下角控制区、正文卡片、表格、矩阵、表单控件、弹窗、搜索遮罩、架构图节点和打印相关颜色。
- 强调色按语义分配：blue 用于数据/导航，cyan 用于特征/搜索，purple 用于 AI/规划，orange 用于模型/代理，green 用于优化/闭环，red 用于风险/验证；在黑暗和明亮主题下都要保证对比度。
- 背景可使用轻量 `radial-gradient` 和网格纹理；不要使用大面积单色紫蓝渐变、装饰性浮球或无信息价值的插画；浅色主题不要出现整页灰色遮罩或内容被压暗的状态。
- 字体优先中文系统栈：`"Microsoft YaHei","Noto Sans CJK SC","PingFang SC",system-ui,-apple-system,sans-serif`。
- 页面英雄区使用大标题、eyebrow、小段摘要和返回封面按钮；正文区域使用 `article-shell` 限宽，表格放入横向滚动容器。
- 卡片半径控制在 12-22px；报告正文卡片可略圆，工具按钮保持紧凑。
- 数据表格需要 sticky 表头、hover 行反馈、移动端可横向滚动。
- 代码块使用 monospace、深色背景、点击复制提示。

## Information Architecture

先写 `PAGE_META`，再写导航和页面。每个 route 至少包含：

- `title`：2-8 个字的中文专题名。
- `sub`：一句说明该页解决的问题。
- `data-page`：短英文 id，例如 `summary`、`architecture`、`models`、`validation`。
- 侧栏导航项：数字序号、主标题、短说明。

推荐专题顺序：

1. 架构总览
2. 执行摘要
3. 现有基础
4. 关键特征或问题空间
5. 目标架构
6. 模型/工具/方法体系
7. 结构化图谱或 catalogue
8. 数据与验证
9. 工程化路线
10. 风险、治理与资源
11. Roadmap
12. 附录与参考

如果主题不是技术研发，也保留这套节奏：先判断，再拆解基础，再给体系，再给可执行路线。

## Sidebar Utility Dock

桌面端必须在固定侧栏左下角提供一个紧凑工具区，作为全局功能入口。工具区不要放在主内容区底部，也不要只做成文字按钮。

- 工具区固定在侧栏底部，位于导航滚动区下方；导航内容滚动时，工具区保持可见。
- 按钮从左到右依次为：搜索、主题切换、打印完整报告。使用等宽等高的方形或近方形图标按钮，参考 44-52px 尺寸；按钮之间留 8-12px 间距。
- 搜索按钮打开全文搜索遮罩；主题按钮在黑暗/明亮主题之间切换；打印按钮调用完整报告打印流程。
- 每个按钮必须有 `aria-label`、`title` 或 tooltip，图标可用字符、内联 SVG 或现有图标库；不要只依赖颜色表达含义。
- 当前焦点、hover、active 状态必须在黑暗和明亮主题下都清晰可见。
- 820px 以下可把同一组全局操作放入移动 topbar 或移动菜单底部，但功能、顺序和可访问名称必须保持一致。

## Interaction Requirements

实现这些交互时保持语义 HTML 和键盘可用性：

- **Same-page routing**：默认使用 `#/summary` 形式的 hash route；点击模块只调用 `navigate(route)` 更新 hash，不使用 `window.location.href = 'xxx.html'`、多 HTML 文件跳转或会刷新页面的链接。
- **Browser history**：每次用户主动点击 `data-route` 进入新专题，都要形成浏览器历史记录；监听 `hashchange` 后调用 `showRoute(getRoute())`，让浏览器后退/前进按钮回到前一个/后一个专题模块。
- **Route rendering**：`showRoute(route)` 只切换 `.route-page.active` 和 `.nav-item.active`，同步 `document.title`，进入页面后滚动到顶部。
- **Clickable architecture**：封面 SVG 或流程图节点使用 `data-route`，支持 click、Enter、Space。节点需要详情说明时，使用 `data-route="node?node=<id>"`，并提供共享的 `node` route、`NODE_DETAILS` 数据和 `renderNodeDetail(id)` 渲染函数；不要把节点只连到 `summary`、`architecture` 等普通章节。
- **Node detail pages**：`getRoute()` 应能从 `#/node?node=context` 解析出 route=`node` 与 query 参数；`showRoute('node')` 只激活 `[data-page="node"]`，然后根据 query 渲染详情。节点详情页要有返回架构图/上一页入口，但主体不应继续显示 cover 架构图。
- **Progress bar**：固定在顶部，基于 `scrollY / (scrollHeight - innerHeight)` 更新宽度。
- **Mobile navigation**：桌面固定侧栏；820px 以下隐藏侧栏，显示 sticky topbar 和全屏移动菜单。
- **Feature tabs**：用 `data-feature` 和 `data-feature-panel` 控制 active 状态。
- **Search overlay**：左下角搜索按钮或 `Ctrl/Cmd+K` 打开全文搜索，`Escape` 关闭；搜索所有 route page 的 `textContent`，结果显示专题名和摘录，点击后跳转。遮罩可以压暗背景，但搜索面板本身必须使用当前主题变量，不能让浅色主题整页变灰不可读。
- **Theme toggle**：黑暗主题为默认；可切换到明亮主题，推荐写入 `document.documentElement.dataset.theme = 'dark' | 'light'`，用 `localStorage` 保存。切换后侧栏、正文、搜索、弹窗、表格、架构图和左下角控制区必须同时更新。
- **Structured catalogue**：把模型/工具/方案写成 JSON array；支持关键词输入、select 筛选、重置、结果计数、空状态。
- **Dialog details**：点击 catalogue 卡片打开 `<dialog>`；没有 `showModal` 时回退到 `open` 属性。
- **Capability matrix**：对 catalogue 中的能力维度生成矩阵；允许折叠/展开。
- **Print full report**：左下角打印按钮必须调用 `window.print()` 或等效浏览器打印入口，语义为“打印完整报告”，不是只打印当前 route。
- **Print mode**：`@media print` 展开所有 route pages 和节点详情所需内容，隐藏导航、搜索、左下角控制区、筛选器和弹窗，正文转浅色。打印预览必须不依赖当前交互状态也能阅读完整报告。
- **Copy code**：点击 `pre` 复制文本；失败时静默降级。

## Data And Safety

- 所有插入 `innerHTML` 的 catalogue 字段必须经过 `escapeHtml`。
- 外部链接使用 `target="_blank"` 时必须加 `rel="noopener noreferrer"`。
- 不要让 LLM 文案伪造来源；参考文献、论文、GitHub、标准、API 文档必须能回溯到明确 URL 或用户提供材料。
- 对研究结论区分：已验证事实、工程判断、建议路线、假设和风险。
- 如果用户要求“读取网页风格”，先抽取布局、颜色、组件和交互，不要硬拷原报告的领域内容，除非用户明确要求保留内容。

## Command Environment And Validation

在读取资料、生成文件、启动预览或运行验证命令前，先判断当前命令环境，再选择命令语法；不要先用一个假定 shell 的命令等报错后再改。

- **Read environment first**：优先使用对话中的 environment context，例如 `<shell>powershell</shell>`、OS、cwd、writable roots 和权限限制。上下文不明确时，先运行一个低风险探测命令。
- **PowerShell probe**：在 PowerShell 中用 `$PSVersionTable.PSEdition`、`$PSVersionTable.PSVersion`、`$PWD.Path`、`Get-Command node,python,rg -ErrorAction SilentlyContinue` 判断版本、路径和工具可用性。
- **Bash probe**：在 Bash/sh 中用 `printf '%s\n' "$SHELL"`、`uname -a`、`pwd`、`command -v node python3 rg` 判断环境和工具可用性。
- **Choose native syntax**：PowerShell 环境优先使用 `Get-Content -LiteralPath`、`Set-Content -Encoding utf8`、`Select-String`、`Get-ChildItem`、`Remove-Item -LiteralPath`、`Start-Process`；Bash 环境才使用 `cat`、`grep`、`sed`、`rm`、here-doc、`&&` 等语法。
- **Validate executables**：运行 `node`、`python`、`python3`、`rg`、浏览器或本地服务器前，先用当前 shell 的发现命令确认存在；不存在时使用 Codex app 已提供的 outputs 预览或 bundled runtime，不要盲目假设 PATH 正常。
- **Quote paths correctly**：Windows 路径使用 `-LiteralPath` 或单引号包裹，避免空格、括号、中文和反斜杠被误解析；Bash 路径使用单引号或数组参数，避免未转义空格和 glob。
- **UTF-8 reads**：在 PowerShell 读取中文 `SKILL.md`、Markdown、JSON、HTML 模板或项目资料时，必须使用 `Get-Content -LiteralPath <path> -Encoding UTF8 -Raw`；不要依赖 PowerShell 默认编码。
- **Encoding check**：在 Windows PowerShell 5 写入或执行含中文的脚本时，显式使用 UTF-8；脚本文件若要由 Windows PowerShell 解析，优先保存为 UTF-8 with BOM，或改用 Node/Python UTF-8 读写。
- **Sandboxed output path**：生成报告时优先写入当前 workspace 或 `/outputs/` 可写路径。若用户指定的最终路径在 writable roots 之外，或中文路径写入返回 `EPERM`，不要误判为目录只读；先生成到 workspace 中的 HTML，再用提升权限复制或重新执行写入，并说明原因。
- **Git status warnings**：`git status` 若只提示无法访问全局 ignore 文件，例如 `C:\Users\<user>/.config/git/ignore`，视为非阻塞警告。需要干净输出时可用 `git -c core.excludesfile= status --short`，但不要因此判定报告生成或验证失败。
- **Preview command choice**：预览单文件报告时，先判断是否已有 Codex app 的 `/outputs/` URL；只有在确实需要自建服务且 `node` 可用时，才创建或启动本地 static server。

## Implementation Skeleton

最小 JS 结构应覆盖下列函数和数据：

```javascript
const PAGE_META = {
  cover: { title: '架构总览', sub: '单文件交互入口' },
  summary: { title: '执行摘要', sub: '核心判断与路线' }
};

function getRoute() {
  const raw = location.hash.replace(/^#\/?/, '');
  const [page, query = ''] = raw.split('?');
  const route = PAGE_META[page] ? page : 'cover';
  return { route, params: new URLSearchParams(query) };
}

function navigate(route) {
  location.hash = '#/' + route;
}

function showRoute(state) {
  const route = PAGE_META[state.route] ? state.route : 'cover';
  document.querySelectorAll('.route-page')
    .forEach(page => page.classList.toggle('active', page.dataset.page === route));
  document.querySelectorAll('.nav-item')
    .forEach(button => button.classList.toggle('active', button.dataset.route === route));
  if (route === 'node') renderNodeDetail(state.params.get('node'));
  document.title = `${PAGE_META[route].title}｜技术调研报告`;
  window.scrollTo({ top: 0, behavior: 'instant' });
}

document.addEventListener('click', event => {
  const target = event.target.closest('[data-route]');
  if (!target) return;
  event.preventDefault();
  navigate(target.dataset.route);
});

window.addEventListener('hashchange', () => showRoute(getRoute()));
showRoute(getRoute());

function escapeHtml(value) {
  return String(value).replace(/[&<>'"]/g, char => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;'
  }[char]));
}
```

左下角全局工具区和主题初始化至少应覆盖下列结构：

```html
<div class="utility-dock" aria-label="全局工具">
  <button type="button" class="utility-btn" data-open-search aria-label="打开全文搜索" title="搜索">⌕</button>
  <button type="button" class="utility-btn" data-theme-toggle aria-label="切换明亮主题" title="主题">◐</button>
  <button type="button" class="utility-btn" data-print-report aria-label="打印完整报告" title="打印完整报告">⎙</button>
</div>
```

```javascript
const root = document.documentElement;
const savedTheme = localStorage.getItem('report-theme');
root.dataset.theme = savedTheme === 'light' ? 'light' : 'dark';

function toggleTheme() {
  const next = root.dataset.theme === 'light' ? 'dark' : 'light';
  root.dataset.theme = next;
  localStorage.setItem('report-theme', next);
}

document.querySelector('[data-theme-toggle]')?.addEventListener('click', toggleTheme);
document.querySelector('[data-open-search]')?.addEventListener('click', openSearch);
document.querySelector('[data-print-report]')?.addEventListener('click', () => window.print());
```

CSS 中如果 cover 页面需要 `display: grid` 等特殊布局，必须用 active 限定，避免覆盖 `.route-page { display: none; }`：

```css
.route-page { display: none; }
.route-page.active { display: block; }
.route-page.cover:not(.active) { display: none; }
.route-page.cover.active { display: grid; }
```

侧栏滚动区和工具区需要分层，避免工具按钮被长导航挤出视口：

```css
.sidebar {
  position: fixed;
  inset: 0 auto 0 0;
  display: flex;
  flex-direction: column;
}
.side-nav {
  flex: 1;
  overflow: auto;
}
.utility-dock {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  padding: 12px;
  border-top: 1px solid var(--line);
}
.utility-btn {
  min-width: 44px;
  min-height: 44px;
}
```

## Quality Checklist

完成前逐项检查：

- 桌面侧栏和移动菜单都能跳转同一批 route。
- 点击任意模块不会打开新 HTML 页面；URL 只变成 `#/route-id`，浏览器后退/前进能恢复上一个/下一个专题。
- 架构图节点可点击且可键盘触发；需要节点级说明时，每个节点都进入 `#/node?node=<id>` 并渲染专属详情。
- 进入 `#/node?node=<id>` 后，DOM 中只有 `node` route 可见，cover/主页流程图的 computed `display` 必须是 `none`。
- 左下角全局工具区固定可见，三个按钮从左到右依次是搜索、主题、打印完整报告；按钮有可访问名称和清晰焦点态。
- 搜索、筛选、弹窗、主题切换、打印入口都可用；搜索按钮和 `Ctrl/Cmd+K` 打开同一个全文搜索遮罩。
- 黑暗和明亮主题都完整可读；浅色主题不是灰色蒙层、透明度降低、反色滤镜或局部换色。
- 移动端 480px、820px、桌面宽屏下文字不溢出、不遮挡。
- 表格、矩阵和长代码块在窄屏可滚动。
- 打印预览不依赖交互状态也能读完整报告，且不会只打印当前 route。
- 中文为主体；英文术语只在模型、论文、标准、API、代码和专业名词中使用。
- 单文件可离线打开；除参考链接外没有运行时网络依赖。
- 运行生成、预览或验证命令前，已经确认当前 shell、OS、cwd、工具可用性和路径转义方式。
- 中文资料读取、目标路径写入、浏览器二进制 fallback、`git status` 非阻塞警告均已处理。

## Common Mistakes

- 把报告做成静态长文，没有路由、搜索和结构化图谱。
- 用多个 HTML 文件或刷新式跳转模拟模块切换，导致浏览器回退离开报告而不是回到上一个专题。
- 架构图节点只跳普通章节，缺少节点详情 route，导致用户点击后看不到节点职责、输入输出和验证说明。
- 给 `.cover` 直接写 `display: grid`，覆盖 `.route-page { display: none; }`，导致进入节点页或其他 route 时主页流程图仍然显示。
- 只复制颜色而忽略信息架构：封面架构图、侧栏、专题页和 catalogue 必须协同。
- 用未经转义的数据拼接 HTML。
- 移动端保留过宽网格，导致按钮、表格或 SVG 压缩到不可读。
- 打印模式仍显示导航、筛选器或弹窗。
- 左下角只放“主题/搜索”两个文字按钮，缺少打印完整报告入口，或按钮顺序与搜索、主题、打印不一致。
- 用全局遮罩、透明度、filter 或反色伪装明亮主题，导致内容整体发灰、发暗或不可读。
- 打印按钮只打印当前可见专题，没有在 `@media print` 中展开所有 route pages。
- 用大量装饰图形替代专业内容和可追溯证据。
- 在 PowerShell 中直接套用 Bash 命令，或在 Bash 中套用 PowerShell cmdlet，靠失败后重试来发现环境。
- 未确认 `node`、`python`、`rg` 或本地服务器可用性就启动预览/验证流程。

## Preview And Browser QA

- 在 Codex app 内预览输出文件时，优先使用 app 已暴露的 `http://127.0.0.1:<port>/outputs/<file>.html#/route` 或直接打开生成的单文件 HTML；不要默认依赖自写 `static-server.js` + `Start-Process`，因为 Windows PATH/环境继承可能导致 Node 启动失败。
- 如果确实需要命令行启动预览或验证，先按 “Command Environment And Validation” 判断当前 shell 和工具路径，再写对应 shell 的命令。
- 使用 Playwright 验证前，确认 Playwright 包和浏览器二进制都可用；若 bundled runtime 能加载 Playwright 但缺少默认浏览器，搜索本机 Chrome/Edge 可执行文件，并用 `chromium.launch({ executablePath })` 运行验证。
- 如果浏览器表现仍是旧逻辑，先刷新当前 tab，再检查 DOM 中的 active route、visible route 和关键元素 computed style，避免把缓存/旧 DOM 误判成新实现缺陷。
- 最低浏览器 QA：从封面点击一个节点，确认 URL 变为 `#/node?node=<id>`；正文标题变为该节点名称；cover route 不可见；浏览器后退能回到封面或上一个专题。
- 主题与工具区 QA：确认默认黑暗主题可读；点击左下角主题按钮后 `document.documentElement.dataset.theme` 变为 `light` 且页面不是灰蒙遮罩；左下角按钮顺序为搜索、主题、打印完整报告；点击搜索出现全文搜索遮罩；点击打印进入完整报告打印预览。
