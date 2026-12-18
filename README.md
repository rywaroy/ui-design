# UI 设计 Skill

在 Codex 中显式调用此技能，例如 `$ui-design 设计一个 H5 订单详情页`。普通前端开发和样式调整请求不会自动触发此技能。

项目根目录的 [SKILL.md](SKILL.md) 是统一入口，涵盖页面布局、视觉与组件规范、逐页分析。

## 整体布局设计

优先沿用已有布局。需要确定页面骨架时，再按[布局设计流程](references/layout/workflow.md)检索 GitHub 案例。选型表包含 Web 11 类、H5 10 类和每类一个代表案例。

## GitHub 案例库

模型选择 Web 或 H5，沿页面类型、页面用途、布局变体找到相似页面，读取分析，必要时查看 HTML，再用选型表归纳布局。[GitHub 案例库](https://github.com/rywaroy/ui-layout-catalog) · [读取约定](references/layout/catalog.md)

## 全局规范

| 端 | 规则 | 视觉样张 |
| --- | --- | --- |
| 桌面 | [Markdown](./ui-foundations.md) | [HTML](./ui-foundations.html) |
| H5 | [Markdown](./h5-foundations.md) | [HTML](./h5-foundations.html) |

## 交互细节与终稿检查

当项目规范和已有组件尚未明确具体做法时，技能会从 [UI Notes 索引](https://ui.im0o.top/llms.txt) 按需选读单条案例，提炼适用于当前页面的检查项。比如弹窗内嵌菜单时，可以参考[弹层逐层关闭](https://ui.im0o.top/cases/layered-dismiss-stack.md)确定 Esc 的行为。

## 逐页分析

按[逐页分析流程](references/page-analysis/workflow.md)分析截图、设计稿或可访问页面。单页说明主要任务、内容分区和操作入口，多页按页面与状态组织观察结果。
