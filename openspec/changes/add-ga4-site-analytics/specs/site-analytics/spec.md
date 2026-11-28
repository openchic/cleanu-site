## Purpose

为 CleanU 官网提供精简、可理解的访问与转化路径统计，同时限制购买回跳参数和其他敏感信息进入第三方分析服务。

## ADDED Requirements

### Requirement: 页面访问统计

配置 GA4 Measurement ID 后，生产网站 SHALL 为每次页面访问记录一个 `page_view`。本地开发环境 SHALL 始终不加载 Google Analytics；任何构建未配置 Measurement ID 时，页面 SHALL 不加载该脚本，且网站仍可正常使用。

#### Scenario: 已配置 GA4

- **WHEN** 用户访问网站中的一个页面
- **THEN** GA4 收到该页面的一次 `page_view`

#### Scenario: 未配置 GA4 或运行本地开发服务器

- **WHEN** 页面构建时没有 GA4 Measurement ID，或页面由本地开发服务器提供
- **THEN** 页面不加载 Google Analytics 脚本，也不发送分析事件

### Requirement: 下载和购买交互统计

网站 SHALL 记录直接下载链接的点击 `download_click`，并以 `button_location` 区分首页首屏与更新日志。网站 SHALL 记录有效购买按钮的点击 `purchase_click`，并以 `button_location` 区分首页首屏与定价区。被禁用的购买入口、普通导航链接以及不直接下载文件的链接 SHALL NOT 触发这些事件。购买按钮至少一半进入视口时 SHALL 记录一次 `purchase_button_impression`；同一按钮在一次页面访问期间 SHALL NOT 重复记录曝光。

#### Scenario: 点击首页下载

- **WHEN** 用户点击首页首屏的直接应用下载链接
- **THEN** GA4 收到一次 `download_click`，其 `button_location` 为 `hero`

#### Scenario: 点击更新日志下载

- **WHEN** 用户点击更新日志中的直接应用下载链接
- **THEN** GA4 收到一次 `download_click`，其 `button_location` 为 `changelog`

#### Scenario: 点击两个购买入口

- **WHEN** 用户点击首页首屏或定价区中有效的购买按钮
- **THEN** GA4 收到一次 `purchase_click`，其 `button_location` 分别为 `hero` 或 `pricing`
- **AND** 同标签页的普通点击在分析标签处理事件后跳转，等待时间最多为 250 毫秒

#### Scenario: 购买按钮进入视口

- **WHEN** 首页首屏或定价区的购买按钮至少一半进入视口
- **THEN** GA4 为对应位置记录一次 `purchase_button_impression`
- **AND** 用户滚动离开再返回该按钮时不重复记录

### Requirement: 购买回跳漏斗

当购买完成页的 URL 明确包含 Dodo 返回的 `status` 参数时，网站 SHALL 记录一次 `checkout_return`，并将状态映射到 `return_status` 白名单：`succeeded`、`processing`、`failed`、`cancelled` 或 `unknown`。直接打开购买完成页或没有 `status` 参数时 SHALL NOT 记录 `checkout_return`。`succeeded` SHALL 仅表示回跳参数报告支付服务状态，不得作为已核实订单或收入的记录。

#### Scenario: 支付服务返回已成功状态

- **WHEN** 购买完成页收到 `status=succeeded`
- **THEN** GA4 收到 `checkout_return`，其 `return_status` 为 `succeeded`
- **AND** 该事件不被命名或报告为已核实的购买

#### Scenario: 返回其他或未知状态

- **WHEN** 购买完成页收到 `processing`、`failed`、`cancelled` 或其他未识别的 `status`
- **THEN** GA4 收到一次 `checkout_return`
- **AND** `return_status` 为对应白名单状态，或为 `unknown`

#### Scenario: 直接访问购买完成页

- **WHEN** 用户直接打开购买完成页或返回地址不含 `status`
- **THEN** 页面仍提供现有通用指引，但不记录 `checkout_return`

### Requirement: 分析数据最小化与隐私披露

网站主动配置的测量事件 SHALL 限于本规格列出的事件及有限的枚举参数。网站 SHALL NOT 将支付标识、邮箱、许可证密钥、原始查询字符串或其他客户标识发送到 GA4。启用 GA4 时，所有页面 SHALL 在加载标签前清理查询参数。页面地址只报告来源和路径，引用页面只报告来源。购买回跳页始终先读取必要状态，再清理查询参数、片段和历史状态。若清理失败，网站 SHALL NOT 加载或初始化 GA4。中英文隐私政策 SHALL 提及官网使用 Google Analytics，并提供 Google 隐私政策链接。

#### Scenario: 支付回跳包含客户或订单信息

- **WHEN** Dodo 返回 URL 含有邮箱、许可证、支付标识和 `status`
- **THEN** 网站只按白名单提取 `status`，并在分析脚本运行前清理 URL 查询参数
- **AND** GA4 页面访问与自定义事件不包含原始 URL、邮箱、许可证或支付标识

#### Scenario: 普通页面带有未使用的查询参数

- **WHEN** 用户通过带查询参数的链接打开普通网站页面
- **THEN** 网站在 GA4 初始化前移除查询参数，并保留页面片段以支持区块锚点
- **AND** GA4 的页面访问不包含原始查询字符串

#### Scenario: 引用网址包含查询参数或支付路径

- **WHEN** 浏览器提供引用网址
- **THEN** GA4 只收到该网址的来源，不包含路径、查询参数或片段

#### Scenario: 阅读任一语言的隐私政策

- **WHEN** 用户查看中文或英文隐私政策
- **THEN** 页面提及官网使用 Google Analytics
- **AND** 用户可打开 Google 隐私政策
