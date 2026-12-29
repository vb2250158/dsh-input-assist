## 0.13.12 (2026-12-29)

- 扩展兼容范围，新增 Cordis 4.3.1-alpha.1、DSH 0.4.1-alpha.1、Schemastery 3.21.1-alpha.1。
- Add Cordis 4.3.1-alpha.1, DSH 0.4.1-alpha.1, Schemastery 3.21.1-alpha.1 to the supported version ranges.

## 0.13.11 (2026-12-26)

- 兼容目标：Cordis 4.3.0、DSH 0.4.0-rc.1、Schemastery 3.21.0。保留已有版本范围，验证待完成。
- Compatibility target: Cordis 4.3.0, DSH 0.4.0-rc.1, Schemastery 3.21.0. Existing version ranges remain; validation is pending.

## 0.13.10 (2026-12-26)

- 安装清单增加对 DSH 0.4.0-alpha.2、Cordis 4.2.2-alpha.4、Schemastery 3.20.2-alpha.4 的支持，原有版本范围保持不变。
- The manifest adds support for DSH 0.4.0-alpha.2, Cordis 4.2.2-alpha.4, Schemastery 3.20.2-alpha.4 and retains the previous version ranges.

## 0.13.9 (2026-12-23)

- 插件安装清单新增 Cordis 4.2.2-alpha.3、Schemastery 3.20.2-alpha.3，保留原版本范围。
- The plugin manifest now accepts Cordis 4.2.2-alpha.3, Schemastery 3.20.2-alpha.3. Previous version ranges remain in the manifest.

## 0.13.8 (2026-12-23)

- 插件安装清单新增 DSH 0.4.0-alpha.1、Cordis 4.2.2-alpha.1、Schemastery 3.20.2-alpha.1，保留原版本范围。
- The plugin manifest now accepts DSH 0.4.0-alpha.1, Cordis 4.2.2-alpha.1, Schemastery 3.20.2-alpha.1. Previous version ranges remain in the manifest.

## 0.13.7 (2026-12-19)

- Allow the host services from DSH 0.3.0-rc.4 on Windows Web.
- Windows Web 允许使用 DSH 0.3.0-rc.4 提供的宿主服务。

## 0.13.6 (2026-12-17)

- Allow the host services from DSH 0.3.0-rc.3 on Windows Web.
- Windows Web 允许使用 DSH 0.3.0-rc.3 提供的宿主服务。

## 0.13.5

- Support the Windows source Web of DSH 0.3.0-rc.2. Build against a single Core SDK, Cordis 4.2 and React 19. The installed plugin uses the host's LLM and settings services.
- 支持 DSH 0.3.0-rc.2 的 Windows 源码 Web。构建使用同一代 Core SDK、Cordis 4.2 与 React 19，安装后由宿主提供模型和设置服务。

## 0.13.4 (2026-11-07)

- Align published development SDK and loader dependencies so a clean Git `prepare` can build the declared Host and Web client instead of failing npm peer resolution. Keep the existing completion behavior and settings; source-Web installations use the Host-owned SDK resolution.
- 对齐发行包的开发 SDK 与 loader 依赖，修复干净 Git 安装在 `prepare` 构建前发生的 npm peer 冲突。补齐行为和设置不变；源码 Web 继续从宿主解析官方 SDK，并验证当前 0.2.2-alpha.3 的公开接口。

## 0.13.3 (2026-11-06)

- Declare the current Cordis 4.1 Host and DSH 0.2.2-rc.1 development environment. Add a real Cordis mount/unload regression for completion routes and history ownership; completion behavior and user settings remain unchanged.
- 声明当前 Cordis 4.1 宿主与 DSH 0.2.2-rc.1 开发环境，增加真实 Cordis 挂载/卸载回归，核对补齐路由与记录释放；补齐行为和用户设置保持不变。

## 0.13.2 (2026-10-24)

- Integrate the upstream legacy FIM Config and Plugins-page migration and caret-aware Tab insertion. Preserve the native completion entry, deployment SDK pins and existing context/history/preferences behavior.
- 合入旧 FIM 设置迁移和句中 Tab 采纳修复；保留原生入口、SDK 固定依赖及上下文、历史、共享配置行为。

# 版本记录

## 0.13.1 — 2026-10-12

- 插件列表名称与描述支持中文、英文，随 DSH 语言设置切换。
- Plugin list names and descriptions follow the DSH Chinese or English language setting.

## 0.13.0

移除手动保存。补齐开关和模型选择立即生效，数值与提示词结束编辑后自动保存；快速编辑按序合并，失败恢复已确认设置并可重试。浮框收为紧凑布局，记录顶部固定搜索和全部/完成/已取消/异常/无建议筛选，列表以会话与建议为主，取消原因使用简短提示。

Remove manual saving. Switches and model choices apply immediately; completed text and numeric edits save automatically. Serialize and coalesce rapid edits, restoring confirmed settings with retry on failure. Compact the popover and history rows; pin search/status filters and shorten cancellation previews.

## 0.12.2

浏览器登录失效、请求被拒绝和非 JSON 服务错误显示可操作提示，保留模型原始错误与正常空建议，不再显示 JSON 解析异常。

Expired page authentication, refused requests and non-JSON service failures show actionable hints. Preserve model errors and normal empty suggestions.


## 0.12.1

关闭会话或剪贴板参考后，已隐藏的未填完整参数不再阻止保存。已读取剪贴板在当前页面切换会话时保留，卸载、刷新或手动清除时释放；仍仅在点击读取后获取。

Hidden incomplete numeric edits no longer block saving after a reference is disabled. Explicitly captured clipboard text survives conversation navigation within the page and is cleared on unload, refresh or manual clear.


## 0.12.0

补齐设置按参考内容、续写方式、速度与长度分组，数字未填完整时禁止保存。记录增加搜索、状态筛选与耗时概览；来源显示当前会话名称并走官方导航跳转，子会话保留父地址。来源读取失败可重试，标识符收在请求详情。

Group settings and validate numeric drafts; search/filter history, display duration summaries and open current source conversation names through official navigation. Preserve child addresses and retry metadata failures; keep IDs under request details.


## 0.11.0

新增补齐记录入口，保存跨会话最近 100 条请求。查看实际提示词、上下文、结果、状态、模型、耗时、首字耗时和返回的 token 用量；缺失用量明确显示。使用官方 JSON KV 存储，并发写入按发起时间保留，重启可识别中断请求。需启用基础 bundle 的 storage 与 storage-json。

Add persistent completion history for the latest 100 starts across conversations, showing exact prompts/context, results/status, provider/model, duration, first-token latency and returned usage. Missing usage stays explicit. Official JSON KV storage serializes concurrent writes and marks interrupted requests after restart; base-bundle storage and storage-json are required.

## 0.10.4

补齐设置改为页面共享缓存，切换对话和重新打开菜单不再重复加载或锁住模型按钮。首次读取合并并发请求，设置变更后台更新，宿主重连时清除旧设置；保存结果不被迟到读取覆盖，读取错误可重试。

Completion settings share a page-scoped cache. Switching conversations and reopening the menu no longer reload settings or lock the model picker. Initial reads are deduplicated, settings changes refresh in the background, and Host resets discard old values. Late reads cannot overwrite saved settings; failed reads remain retryable.

## 0.10.3

模型弹窗打开期间后台菜单透明并禁用指针，关闭后保留原生焦点恢复。

Keep the background completion menu transparent and pointer-inactive while the model dialog is open, preserving native return focus when it closes.

## 0.10.2

模型弹窗打开期间隐藏后台补齐浮层，避免父菜单盖住搜索结果；关闭弹窗后恢复配置草稿。

Hide the parent completion menu while the model dialog is open so it cannot cover search results; closing the dialog restores the settings draft.

## 0.10.1

补齐请求期间图标显示主题加载动效，取消立即复位；模型按钮直接打开可搜索弹窗，沿用提供商、可见目录、常用排序和当前标记。

Completion requests show the native animated loader until completion, failure or cancellation. Model selection opens a searchable dialog using the existing catalog, provider groups and frequent models.

## 0.10.0

完整复用原模型选择器，沿用提供商、模型可见性、常用排序及当前选择。设置开关改为主题滑轨，数值输入去掉系统箭头。空补齐响应正常忽略，真正的接口错误继续显示。

会话参考新增独立筛选：工具调用与返回、文件变动、排除用户消息和仅取最终回复。工具及文件默认关闭，最终回复默认开启；通过宿主投影恢复最终回复和文件记录，不读取任意同步历史或工作区文件。

## 0.9.2

手机宽度下的数字设置改为单列，修复输入框超出弹窗；长内容滚动时，取消和保存按钮保留在底部。

## 0.9.1

高级设置弹窗按视口限制宽度和高度，内容独立滚动，保存按钮使用原生固定底栏，修复内容横向裁切。悬浮框的补齐开关显示明确文字标签。

## 0.9.0

补齐入口改为图标，点击打开原生菜单悬浮框；提供商和模型选择采用与会话模型选择器一致的菜单材质和条目，模型列表支持搜索。

右上角齿轮打开补齐设置，可配置当前草稿前文范围和自定义提示词。新增可分别勾选的会话消息参考与剪贴板参考，各有长度上限；均默认关闭。剪贴板仅在点击读取后临时保留，不后台读取、不持久化其内容。所有实际发送的参考继续记录在可忽略辅助事件中。

## 0.8.2

客户端通过浏览器同源 fetch 调用补齐设置和流式接口，修复真实设置弹窗中的 ctx.connection.fetch 不存在错误。沿用现有登录 Cookie，保留请求取消信号。

## 0.8.1

语言字典使用 DSH 内置的 zh/en 标识，修复补齐按钮与设置文字的语言选择。增加原生客户端注册与流式读取测试。

## 0.8.0

输入框停顿后显示灰字建议，Tab 接受、Esc 忽略。补齐模型与会话模型分别保存，复用 DSH 已配置的供应商和凭据。

接受建议通过编辑器插入文本，保留引用节点和撤销历史。输入法、命令候选、引用候选、继续输入及失焦会暂停或取消建议。Enter 发送草稿中已经接受的文字。

采用聊天续写接口；附带适用于 DSH 0.2.1-alpha.1 的原生编辑器扩展补丁。辅助模型请求以可忽略事件记录在本机会话日志中，不进入主会话模型历史。

本分支基于 honlnk/dsh-input-assist，保留原项目 MIT 许可与来源。原 FIM、校对实现留在源码中，当前入口使用原生补齐实现。
