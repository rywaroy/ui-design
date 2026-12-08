# WEB 常用页面骨架

| 骨架 | 选择条件 | 分区与组织 | 代表案例 |
|---|---|---|---|
| 居中单栏表单 | 用户集中完成一次录入或验证 | 窄面板内依次放任务说明、字段和提交区 | [Blue Apron 登录](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/authentication/login/centered-email-password-and-provider-buttons/blue-apron-215-web/layout.html) |
| 单栏图文详情 | 连续阅读同一对象的内容 | 题图、标题和正文沿同一阅读方向展开 | [Pocket 文章](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/detail-page/publisher-editorial/full-width-feature-art-and-centered-article-body/pocket-23-web/layout.html) |
| 纵向列表 | 逐条浏览、辨认或选择记录 | 每行承载一个对象，各行共享信息层次 | [OpenAI 助手搜索结果](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/assistants/search/search-query-with-stacked-results/openai-89-web/layout.html) |
| 数据表格 | 需要跨记录对齐并比较多个属性 | 每行一个对象，每列一个共享字段 | [Better Stack 团队成员](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/management/team/member-table-and-invite/better-stack-277-web/layout.html) |
| 卡片网格 | 靠缩略图辨认多个同级对象 | 同尺寸卡片横向平铺、向下换行 | [Figma 近期文件](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/collections/recent-files/sidebar-tabs-and-file-thumbnail-grid/figma-0-web/layout.html) |
| 列表—详情双栏 | 切换对象时需要保留列表上下文 | 左栏列出对象，右栏展示当前选中项 | [PayPal 消息](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/support/messages/inbox-list-and-conversation/paypal-287-web/layout.html) |
| 主任务与辅助栏 | 操作时需要同步参照摘要或预览 | 主栏完成任务，旁栏显示受它影响的信息 | [Adobe 付款与订单摘要](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/commerce/checkout/payment-form-and-order-summary-rail/adobe-14-web/layout.html) |
| 分组看板 | 需要同时看见多个分组及各组记录 | 一列代表一个分组，列内纵向堆叠卡片 | [Cycle 反馈看板](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/board-page/feedback-kanban-with-card-metadata/cycle-206-web/layout.html) |
| 仪表盘 | 从总体情况追踪趋势或构成 | 按阅读优先级组合摘要、图表和细项模块 | [Grammarly 使用概览](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/analytics/usage/kpi-strip-and-improvement-trend/grammarly-203-web/layout.html) |
| 画布工作台 | 针对同一对象持续编辑或检查 | 中央画布，两侧分别提供对象层级和选中项属性 | [Figma 开发检查](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/editors/design-inspection/layer-tree-selected-canvas-and-code-inspector/figma-2-web/layout.html) |
| 媒体主视图 | 主要任务是观看或播放一个媒体对象 | 播放区占据主视野，标题、说明或延伸阅读可接在下方 | [Kickstarter 创作者介绍视频](https://raw.githubusercontent.com/rywaroy/ui-layout-catalog/bff383a47c443d1878a668ebffee9fbfb06c7970/layouts/web/marketing/creator-video/large-player-on-dark-stage/kickstarter-105-web/layout.html) |

判断主区时，先找反复出现的内容单位。逐项核对权益、完成任务或切换设置时，用纵向列表；进度摘要可以放在表头。需要联读多个独立指标或趋势时，再选仪表盘。

列表可以按轮次分组，组内以网格陈列结果。筛选条件也可以常驻在结果旁边。只有选中一条记录后旁栏展示该条详情时，才构成列表—详情双栏。
