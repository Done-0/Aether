---
title: Privacy Policy — Aether
---

# Privacy Policy

Updated December 24, 2026 · Application version 0.1.16

This policy covers the Aether browser extension, its companion runtime, and its command-line and MCP interfaces. Aether requires no Aether account. Conversations and files are stored on the machine running the runtime; tasks and marketplace features can send information to the services described below. Aether does not operate a conversation relay, sell user data, or use it for advertising or model training. The product includes no remote analytics or tracking service.

Aether’s use and transfer of information accessed through Chrome APIs adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data), including its Limited Use requirements.

## Information Aether handles

The browser stores preferences, pairing state, page associations and drafts. Attachments and selected text can be staged in browser storage and transferred to the runtime before a message is sent. Page titles, URLs and text selections support page references and quotation previews; recording captures actions only while recording is enabled. The current page's title and URL are included as a default message reference, which you can remove before sending.

The runtime stores conversations, responses, tool results, attachments, annotations, workspace files, generated files, presets, personalization profiles ("About me"), long-term memories, local conversation search indexes, skills, configured marketplace sources, workflows, goals, plans and evidence. Depending on the pages and files you use, these materials may contain personal details, private communications, authentication information, or financial or health information. Token activity is calculated locally from saved model usage records. Diagnostic logs record status, timing, usage and errors, with credential-field filtering; tool records and error text can still contain sensitive information.

API keys, custom request headers, query-parameter secrets and plugin (MCP) OAuth authorization credentials are stored in local configuration files (including owner-restricted plugin directories on POSIX systems) and used with the model services and plugins you configure. These files rely on operating-system access controls, not application-level encryption or a system keychain.

## Services that receive information

- **Model services:** your configured provider receives instructions, tool definitions, conversation context, personalization profile and relevant memories, workspace information, and the page text, screenshots, files, quotations or results used in a task. Summarizing older context, drafting an "About me" profile, or running opt-in idle memory auto-consolidation also sends the relevant conversation or memory material to your configured or selected provider. Returned reasoning may be stored and sent back as required by its API. Retention, caching and training practices depend on that provider and your settings.
- **Search and websites:** queries go to the search services used, including Bing, Baidu, 360, DuckDuckGo, arXiv, Wikipedia, Wikimedia Commons, Stack Exchange and GitHub (including anonymous diagram/image queries via `fetch_images`, whose verified image bytes are fetched anonymously through the local runtime without browser cookies). Browser requests may use your existing website login. Network inspection can read request and response bodies; filtering credential headers does not remove sensitive content from those bodies.
- **Plugins (MCP):** a configured remote MCP service receives connection information (including configured headers, query parameters, or OAuth tokens) and the arguments for tools invoked on that service. Arguments can contain task content, page text or files needed by the chosen tool. Authorization requests go to the service and its identity provider; returned tool data can be saved in the conversation and sent to the configured model. Local stdio plugins run the command you configure on the runtime device and may access local resources or contact external services with that process’s permissions. Runtime readiness checks only inspect local command availability and versions on your device.
- **Plugin & Skill Marketplaces:** browsing or searching the Plugin Marketplace contacts the official MCP Registry (`registry.modelcontextprotocol.io`). Browsing or searching the Skill Marketplace contacts the official `skills.sh` directory and syncs enabled built-in or user-added marketplace manifests (such as GitHub, Gitee, GitLab, or HTTPS JSON endpoints). Previewing, installing, or checking updates for remote skills contacts the specified Git host or archive URL (using local `git` when cloning private or SSH repositories).
- **Images and downloads:** site icons, expanded source previews, and allowed HTTP(S) Markdown images load from their external servers. Model catalogs, connection checks and installer or update downloads contact the configured provider, GitHub or update endpoint. Network-enabled code may contact other services or package registries. When verifying a proxy's synthetic DNS address, the runtime may send the destination hostname to Cloudflare or Google DNS.

These services receive ordinary connection information, including IP addresses and requested URLs, and apply their own policies. If you contact support, we receive the message and materials you choose to send; public issue reports are visible to others.

## Permissions and execution

Browser permissions provide the sidebar (`sidePanel`), local storage (`storage`, `unlimitedStorage`), page access (`activeTab`, `scripting`, website permissions), page actions and diagnostics (`debugger`), task tabs and navigation (`tabs`, `tabGroups`, `webNavigation`), runtime connection (`nativeMessaging`), site icons (`favicon`), downloads (`downloads`, optional `downloads.open`) and background parsing or image processing (`offscreen`). Page-reference, selection and navigation features can operate without a model request. Aether does not request access to Chrome's browsing-history database.

The runtime normally connects locally with pairing authentication. If you configure a remote runtime, task data is transferred to and stored on that host; its operator and connection security matter. Authorized CLI and MCP clients use the same runtime tools and permissions.

Code execution follows the selected permissions and available platform isolation. Restricted execution limits filesystem access; full access can permit broader host access. Network-enabled code can transmit data it can read. Importing or installing a skill does not run its commands, auto-connect bundled MCP servers, or auto-import bundled agent presets—each bundled component requires explicit user confirmation. Loading an enabled skill can activate supported command hooks: approval mode asks first, while full access uses the task's authorization. Hooks may receive prompts, tool inputs and results, errors or replies; their feedback can be stored and included in model context. Restricted hooks do not receive the transcript path. Full access can expose it and files containing credentials. Disabling a skill prevents later activation.

## Your controls and retention

You can stop or resume tasks, remove page references or model providers, start an incognito session (not saved to conversation history, not indexed for local search, and without reading or writing memories), manage personalization profile, memories, past-chat search and opt-in idle auto-consolidation in **Settings → Personalization & memory** (including view, edit, undo, import, export or clear), inspect local storage usage and clean rebuildable caches in **Settings → Storage**, browse, preview, download or delete generated files, conversation attachments and workspace files in **Settings → Library**, manage or disable marketplace sources, and disable or delete skills, workflows or plugins. Deleting a plugin removes its locally stored configuration and credentials; access granted on the service may also need to be revoked in that service’s account settings. Stopping or recalling a message cannot undo website changes or recall data already transmitted.

Saved content remains until deleted. Deleting a conversation removes its associated transcript, local search index, attachments, annotations, artifacts and evidence; incognito sessions never enter history or the search index and are removed on runtime shutdown or maintenance cleanup. Recalling messages does not delete their attachments or generated files. Deleting a workspace removes its files. Separate saved copies, exports, backups and third-party records remain; diagnostic logs rotate separately. After a transcript is fully validated, unreferenced image sidecars are removed; rebuildable image-delivery copies are cleared at runtime startup or shutdown; during idle maintenance the runtime removes expired orphaned directories left by deleted conversations and losslessly compacts legacy base64 transcript image sidecars into binary files locally; and idle sandbox work and dependency caches follow 7-day retention and shared 1.5 GiB LRU disk-budget cleanup. Referenced images, delivered artifacts and workspace files are not part of cache eviction.

Updates preserve user data. Uninstalling the extension does not remove the runtime's data directory, and removing runtime program files does not erase that data. For complete removal, delete extension data, runtime data and any retained copies separately.

## Updates and contact

We update this policy when data handling changes. For privacy questions, contact [fenderisfine@gmail.com](mailto:fenderisfine@gmail.com). Please exclude API keys, cookies and private transcripts from reports.

---

# 隐私政策

更新日期：2026 年 12 月 24 日 · 适用应用版本：0.1.16

本政策适用于 Aether 浏览器扩展、配套运行时，以及命令行和 MCP 接口。使用 Aether 无需注册 Aether 账号。会话和文件保存在运行时所在设备上；任务与市场功能可能向下述服务发送相关信息。Aether 不运营对话中转服务，不出售用户数据，也不将其用于广告或模型训练。产品未接入远程统计或跟踪服务。

Aether 对通过 Chrome API 获取的信息的使用和转移遵守 [Chrome 网上应用店用户数据政策](https://developer.chrome.com/docs/webstore/program-policies/user-data)，包括其中的 Limited Use（限制使用）要求。

## Aether 处理的信息

浏览器保存偏好、配对状态、页面关联和草稿。附件与选中的文字可在发送消息前暂存于浏览器并传到运行时。页面标题、网址和选区用于网页引用与引用预览；操作录制仅在启用录制期间进行。输入框默认附带当前页的标题和网址，可在发送前移除。

运行时保存会话、回复、工具结果、附件、注释、工作空间文件、生成文件、预设、个性化档案（「关于我」）、长期记忆、本地会话检索索引、技能、已配置的市场源清单、工作流、目标、计划和证据。根据你使用的页面和文件，这些材料可能包含个人信息、私人通信、身份验证信息，以及财务或健康信息。Token 活动根据保存的模型用量在本地计算。诊断日志记录状态、耗时、用量和错误，并过滤凭据字段；工具记录和错误文本仍可能含有敏感信息。

API 密钥、自定义请求头、查询参数密钥和插件（MCP）OAuth 授权凭据保存在本地配置文件中（POSIX 系统下插件目录仅限当前用户访问），用于请求你配置的模型服务和插件。文件依赖操作系统的访问权限保护，未采用应用层加密或系统钥匙串存储。

## 会接收信息的服务

- **模型服务：** 你配置的提供方会收到指令、工具定义、会话上下文、个性化档案与相关记忆、工作空间信息，以及任务使用的页面文本、截图、文件、引用或结果。整理较早上下文、生成「关于我」草稿或开启「闲置后自动整理」在后台提炼长期记忆时，也会将相应对话或记忆材料发送给你配置或指定的提供方。模型返回的思考内容可能被保存，并按接口要求回传。数据保留、缓存和训练规则取决于该提供方及你的设置。
- **搜索与网站：** 查询会发送给实际使用的搜索服务，包括 Bing、百度、360、DuckDuckGo、arXiv、Wikipedia、Wikimedia Commons、Stack Exchange 和 GitHub（含通过 `fetch_images` 发起的匿名示意图检索，对应图片经本机运行时匿名校验拉取，不携带浏览器 Cookie）。浏览器请求可能使用已有网站登录态。网络检查可以读取请求和响应正文；过滤凭据头不代表正文中的敏感内容也被移除。
- **插件（MCP）：** 配置的远程 MCP 服务会收到连接信息（含配置的请求头、查询参数或 OAuth 令牌）及向其调用的工具参数，其中可能包含所选工具需要的任务内容、页面文本或文件。授权请求发送给该服务及其身份认证服务；工具返回内容可保存在会话中并发送给所选模型。本地 stdio 插件在运行时设备上执行你配置的命令，可按该进程的权限访问本地资源或联系其他服务；运行时可用性检测仅在本机检查命令与版本，不向外发送数据。
- **插件与技能市场：** 浏览或搜索插件市场会访问官方 MCP Registry（`registry.modelcontextprotocol.io`）。浏览或搜索技能市场会访问官方 `skills.sh` 目录，并同步已启用的内置或用户自定义市场源清单（如 GitHub、Gitee、GitLab 或 HTTPS JSON 地址）。预览、安装或检查远程技能更新会访问指定的 Git 托管站点或归档链接（克隆私有或 SSH 仓库时调用本机 `git`）。
- **图片与下载：** 网站图标、展开的来源预览以及允许的 HTTP(S) Markdown 图片会从外部服务器加载。模型目录、连接检查、安装包和更新下载会访问配置的提供方、GitHub 或更新地址。允许联网的代码可能访问其他服务或软件包仓库；核验代理返回的合成 DNS 地址时，运行时可能向 Cloudflare 或 Google DNS 发送目标域名。

这些服务会收到 IP 地址、请求网址等正常连接信息，并适用各自的政策。联系支持时，我们会收到你主动发送的消息和材料；公开问题报告可被其他人查看。

## 权限与执行

浏览器权限用于侧栏界面（`sidePanel`）、本地存储（`storage`、`unlimitedStorage`）、页面访问（`activeTab`、`scripting`、网站权限）、页面操作与诊断（`debugger`）、任务标签与导航（`tabs`、`tabGroups`、`webNavigation`）、运行时连接（`nativeMessaging`）、网站图标（`favicon`）、下载（`downloads`、可选 `downloads.open`）及离屏解析或图像处理（`offscreen`）。页面引用、选区和导航功能可以在没有模型请求时工作。Aether 不申请读取 Chrome 浏览历史数据库的权限。

运行时默认通过配对认证在本机连接。如果配置远程运行时，任务数据会传输并保存到该主机，须考虑主机管理方及连接安全。已授权的 CLI 和 MCP 客户端使用同一运行时的工具与权限。

代码执行遵循所选权限和平台可用的隔离能力。受限执行限制文件访问；完全授权可能允许更广的宿主访问。允许联网的代码可以传输其能够读取的数据。导入或安装技能不会自动执行命令，也不会自动连接技能包附带的 MCP 插件或导入内置智能体预设——所有附带组件均需你明确确认。加载已启用技能后，可能激活受支持的命令 Hook：审批模式先确认，完全授权沿用任务授权。Hook 可能收到问题、工具参数与结果、错误或回复，其反馈可能保存在本机并进入模型上下文。受限 Hook 不获得原始会话文件路径；完全授权可能获得该路径并访问含凭据的文件。停用技能可阻止后续激活。

## 你的控制与数据保留

你可以停止或继续任务、移除页面引用或模型提供方，开启「无痕会话」（不保存到会话历史、不建本地检索索引且不读写记忆），在「设置 → 个性化与记忆」管理档案、记忆、过往会话检索与闲置自动整理（支持查看、编辑、撤销、导入、导出或清空），在「设置 → 存储空间」查看本机占用并清理可重建缓存，在「设置 → 资料库」浏览、预览、下载或删除生成文件、会话附件与工作空间文件，管理或停用市场源，以及停用或删除技能、工作流与插件。删除插件会移除本机配置与凭据；第三方服务上已授予的权限可能还需到该服务的账号设置中撤销。停止任务或撤回消息，不能撤销已发生的网站修改，也不能收回已发送的数据。

保存的内容保留至删除。删除会话会移除其记录、本地检索索引、附件、注释、产物和证据；无痕会话记录不会进入会话历史或检索索引，并在运行时关闭或维护清理时移除。撤回消息不会删除附件或生成文件；删除工作空间会移除其中的文件。单独保存的副本、导出、备份和第三方记录仍会保留，诊断日志另行轮换。完整验证转录后会清理无引用的图像 sidecar；运行时启动或关闭时会回收可重建的临时图片投影；闲置维护会自动清理已删会话过期的孤立目录并在本机无损压缩旧版 base64 图片缓存；闲置沙箱工作目录与依赖缓存按 7 天保留期与 1.5 GiB 共享 LRU 预算自动回收。仍被消息引用的图像、已交付产物和工作空间文件不受缓存回收影响。

更新保留用户数据。卸载扩展不会删除运行时数据目录，移除运行时程序也不等于删除数据。需要彻底移除时，请分别清理扩展数据、运行时数据及保留的副本。

## 更新与联系

数据处理方式变化时，我们会更新本政策。隐私问题请联系 [fenderisfine@gmail.com](mailto:fenderisfine@gmail.com)。请勿在报告中附带 API 密钥、Cookie 或私密会话。
