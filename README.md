# Interactive Tech Report

`interactive-tech-report` 是一个 Codex skill，用于把技术材料、工程总结、研究笔记或架构文档重构为中文单文件交互式技术报告。它强调执行摘要、架构图、组件 catalogue、能力矩阵、验证体系和路线图，而不是生成一篇静态长文。

生成结果默认是一个可离线打开的自包含 HTML 文件，适合技术调研、方案评审、工程复盘、AI agent 系统设计、研发路线规划和内部汇报。

## Features

- 中文主体的专业技术报告结构
- 单文件 HTML 输出，CSS 和 JavaScript 内联
- same-page hash routing，支持浏览器前进/后退
- 固定侧栏导航与移动端菜单
- 可点击架构图/流程图
- 节点详情页，例如 `#/node?node=context`
- 搜索、筛选、catalogue、详情弹窗和能力矩阵
- 执行摘要、治理、验证、roadmap 和附录结构
- 深色技术报告视觉系统
- 打印样式与离线阅读支持
- 浏览器 QA 规则，覆盖节点跳转、cover 隐藏和旧 DOM/缓存排查
- 命令环境预检规则，避免在 PowerShell/Bash 间误用命令

## What This Skill Enforces

这个 skill 不只是提示“做得好看一点”，而是要求报告具备可验证的交互结构：

- 点击架构节点时进入独立节点详情路由，而不是只跳到普通章节。
- 进入节点页后，主页 cover/流程图不应继续作为主体显示。
- 如果 cover 使用 `display: grid` 等特殊布局，必须用 `.active` 限定，避免覆盖 `.route-page { display: none; }`。
- 运行生成、预览或验证命令前，先判断当前 shell、OS、cwd、权限和工具可用性。
- 在 Codex app 中优先使用 `/outputs/` URL 预览，不默认依赖自写 static server。

## Installation

把仓库克隆到 Codex skills 目录：

```powershell
git clone <repo-url> "$env:USERPROFILE\.codex\skills\interactive-tech-report"
```

macOS/Linux:

```bash
git clone <repo-url> ~/.codex/skills/interactive-tech-report
```

如果 Codex 已在运行，重启或开启新会话后即可发现该 skill。

## Usage

在 Codex 中直接调用：

```text
Use $interactive-tech-report to create a Chinese single-file interactive technical research report from this Markdown document.
```

中文示例：

```text
使用 $interactive-tech-report，把这份工程总结重构成偏执行摘要、架构图、catalogue、矩阵和路线图的交互式技术报告。
```

可以配合本地文件：

```text
Use $interactive-tech-report on F:/docs/loop-engineering-summary.md and output a single offline HTML report.
```

## Expected Output

典型输出是一个 `.html` 文件，包含：

- `PAGE_META` 路由元数据
- `cover`、`summary`、`architecture`、`catalogue`、`validation`、`roadmap` 等 route page
- `node` 详情 route
- `NODE_DETAILS` 结构化节点说明
- `renderNodeDetail(id)` 节点详情渲染函数
- `escapeHtml()` 安全转义
- catalogue JSON 数据与筛选逻辑
- print CSS
- browser QA 友好的 DOM/class 结构

## Quality Checklist

生成报告完成前应至少确认：

- URL 只在同一个 HTML 内变为 `#/route-id` 或 `#/node?node=<id>`
- 浏览器后退/前进可恢复前一个/后一个专题
- 架构图节点可点击，也可通过键盘触发
- 每个需要说明的节点都有独立详情页
- 节点页只显示节点详情，cover 流程图不可见
- 搜索、筛选、弹窗、主题切换和打印入口可用
- 移动端和宽屏下文字不溢出、不遮挡
- 表格、矩阵和长代码块在窄屏可横向滚动
- 外部链接使用 `rel="noopener noreferrer"`
- 插入 `innerHTML` 的数据经过 `escapeHtml`
- 执行命令前已判断 PowerShell/Bash、路径转义和工具可用性

## Repository Layout

推荐仓库根目录就是 skill 目录：

```text
interactive-tech-report/
├── SKILL.md
└── agents/
    └── openai.yaml
```

`SKILL.md` 是 Codex 实际读取的核心说明。`agents/openai.yaml` 用于 Codex UI 中的显示名称、短描述和默认提示。

## Notes

- 该 skill 面向中文技术报告，但模型名、论文名、API、标准和专业术语可以保留英文。
- 默认使用 Vanilla HTML/CSS/JS，除非用户明确要求接入已有前端框架。
- 不要求运行时网络依赖；参考文献和外部来源链接可以保留为普通外链。
- README 只是 GitHub 发布说明，Codex skill 的最小运行要求仍是 `SKILL.md`。
