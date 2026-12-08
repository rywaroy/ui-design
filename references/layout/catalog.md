# 从 GitHub 选择布局案例

仓库为 `rywaroy/ui-layout-catalog`，分支为 `main`，入口为根目录的 [map.json](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/main/map.json)。可以匿名读取。把 map 给出的仓库相对路径按路径段做 URL 编码，接到同一 raw 地址的版本前缀下。一次选型使用同一提交，以下文件路径都相对于仓库根目录。

1. 读入口，从 `platforms` 中选 `web` 或 `h5`，跟随其 `map`。
2. 在 `types` 中按需求找页面类型，再从 `purposes` 选择页面用途。分页文件的 `top` 给出常见选项，`pages` 标记每页首尾名称；沿对应 `map` 取完整选项。可同时比较表达同一任务的中英文条目。
3. 在所选用途的 `variants` 中比较 `task` 和 `regions`，按用户任务和内容之间的关系选择案例。变体可以直接列在用途下，也可以通过 `map` 分页。
4. 取所选案例的 `analysis` 核对区块与交互，需要查看骨架实现时再取 `html`。在方案中说明借用的结构、按需求调整的地方，并附对应提交下的 GitHub 文件链接。

用户没有指定端且两个端的空间关系差异明显时，分别走对应分支。归档变体名和结构标签用来缩小范围，用分析和 HTML 核实案例展示了什么，再结合用户需求归纳布局。
