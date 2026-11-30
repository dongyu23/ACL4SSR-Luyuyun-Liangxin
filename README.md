# ACL4SSR-Luyuyun-Liangxin 配置文件

这是一个基于 [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) 的自定义配置文件（`luyuyun.ini`），专为 Clash 订阅转换设计；同时提供与之对应的 Surge 适配版 `surge/luyuyun.dconf`。

## 📖 项目介绍

本项目是专为 **[鹿语云](https://鹿语云.com/#/register?code=EG2vNw0Q)** 用户定制的 ACL4SSR 规则配置，现已同时适配 **鹿语云 + 良心云** 双机场订阅。它主要针对流媒体服务（特别是 Emby）进行了优化，同时包含常见的广告拦截、应用净化及各大主流服务的规则分流。

🎉 **欢迎大家注册鹿语云体验高速稳定的服务**：
👉 **[点击立即注册 (邀请链接)](https://鹿语云.com/#/register?code=EG2vNw0Q)**

> ⚠️ **公告（2026-11）**：**鹿语云的 Emby 服务已停止运营**。配置中的 Emby 相关规则与 `🎬 Emby资源` 策略组**暂作保留、不再改动**，以备后续恢复或供良心云 Emby 节点复用；无 Emby 需求的用户可无视该分组（组内默认 DIRECT，不影响日常使用）。

核心特点是**Emby 流量隔离**与**双机场一键切换**：

*   配置中特别设置了 Emby 专属策略组，并确保其他自动选择或地区策略组（如香港、日本、美国等节点）排除 Emby 节点，防止观看 Emby 时误连到不合适的节点或产生冲突。
*   按地区 × 机场提供了 `🇭🇰 香港-鹿语云` / `🇭🇰 香港-良心云` 式的一键分组，可单独锁定某个机场在某个地区的最快节点，也支持跨机场自动选优与故障转移。

## ✨ 主要功能

*   **双机场支持（鹿语云 + 良心云）**：
    *   **自动区分机场**：通过节点名称中的 `|` 分隔符识别机场归属 —— **良心云**节点名含 `|`（如 `HK|香港|01`），**鹿语云**节点名不含 `|`。
    *   **地区-机场一键分组**：为香港、日本、美国、台湾、狮城、韩国、英国 7 个地区分别建立 `🇭🇰 香港-鹿语云`、`🇭🇰 香港-良心云` 式的 `url-test` 分组，组内自动选择该机场在该地区的最快节点，并以 `[]REJECT` 兜底，避免某机场无对应地区节点时残留无效节点。
    *   **跨机场故障转移**：地区组（如 `🇭🇰 香港节点`）混排两家机场节点自动选优；AI 分组、电报、漏网之鱼等分组中，"地区组"与"地区-机场组"并列可选，既可一键锁定某机场，也可跨机场漂移。
    *   **🧪 节点测速专属组**：仅收录良心云节点（配合 `speed.cloudflare.com` 测速规则），用于单独压测良心云线路。
*   **Emby 专属深度适配**（⚠️ 鹿语云 Emby 已停止服务，以下说明仅作保留备用）：
    *   **开箱即用**：针对鹿语云机场的专属 Emby 服务做了全方位适配，用户**无需额外配置**即可直接使用。
    *   **自动匹配低倍率**：规则自动识别并分流至 **0.1 倍率的 Emby 专属节点**，在享受高清流媒体的同时最大化节省流量。
    *   **流量隔离**：独立的 `🎬 Emby资源` 策略组默认 DIRECT，可选日本/韩国节点，并通过正则匹配 `emby` 及香港地区节点。同时，其他策略组（自动选择、地区节点等）通过正则自动排除 Emby 节点，防止观看 Emby 时误连到不合适的节点。
*   **AI 平台精细分流**：
    *   `💬 Gemini`、`💬 OpenAI`、`💬 Claude` 三组独立，每组内均提供"地区组 + 地区-机场组"细分选项。
    *   **Gemini 特殊规则**：`geminiweb-pa` / `signaler-pa` / `waa-pa` 三个网页对话后端域名被强制纳入 Gemini 组，与页面同出口，避免掉进 GFWlist 兜底换 IP 后发消息直接"出了点问题"（2026-10-17 实测）。
    *   OpenAI 组收录 `codex.openai.com` 等域名；Claude 组收录 `claude.ai`、`claude.com`、`anthropic.com`、`claudeusercontent.com`。
*   **Apple 智能与中文 Siri 适配**（规则源自 [AppleFlow](https://github.com/Kianuni/AppleFlow)，MIT，v1.0.1）：
    *   **Siri 强制直连**：`guzzoni` / `siri` / `smoot` 等 5 个语音网关域名直接走 `DIRECT`，不跟随 `🍎 苹果服务`，避免中文 Siri 因走海外代理而报错。
    *   **`✨ 苹果智能` 专属分组**：Apple Intelligence 区域准入与 PCC 隐私云计算的 13 个域名（`gspe1-ssl.ls.apple.com`、`*.issuer.apple.com`、`*.ropes.apple.com`、`mask*.icloud.com`、`*.app.apple.com`、`apple-relay.*` 等）默认走 `🇺🇲 美国节点`，并排在 `Apple.list` 之前，避免被整组截走直连。
    *   **补全 AI 域名**：Siri 的 ChatGPT 扩展、高级语音（`*.livekit.cloud`）、视觉智能 Google 识图（`lens.google.com`）等域名并入对应的 `💬` 分组。
    *   原模块把所有代理规则指向同一个策略组，这里按本项目习惯拆到了对应分组；Clash 与 Surge 版均已内置，**无需再安装 AppleFlow 模块**。
*   **GitHub 链式加速**：
    *   `🐙 GitHub` 策略组优先使用 `中转优选` / `中转出口` 链式中转（这两个组需在本地 OpenClash 覆写中自行定义），并保留节点组与手动节点兜底；不使用链式的用户可无视前两项。
*   **其他专属分组**：
    *   `🤖 Trae智能`：Trae AI 编辑器分流。
    *   `🔍 IP检测`：收录 ipinfo.io、ip.sb、ipify、ping0.cc、scamalytics、IPQualityScore、browserleaks、ipleak、whoer 等常用 IP 检测站，可独立选择出口。
    *   `pikpak`、`🎥 迪士尼`、`🎥 奈飞节点`、`🔐 防失联节点` 等分组按需分流。
*   **TikTok 稳定运营**：
    *   **绑定家宽节点**：`📹 TikTok` 策略组通过正则 `(?=.*家宽)` 专门筛选并绑定了家宽节点，有效降低风控风险。
    *   **手动选择模式**：采用 `select` 手动选择策略，避免自动切换节点导致的 IP 频繁变动，为 TikTok 运营提供更稳定的网络环境。
*   **精细化策略分组**：
    *   包含 `🚀 节点选择`、`♻️ 自动选择`、`🚀 手动切换` 等基础分组。
    *   针对特定服务的分组：`📲 电报消息`、`💬 Gemini / OpenAI / Claude`、`🤖 Trae智能`、`🐙 GitHub`、`📹 TikTok`、`📹 油管视频`、`🎥 奈飞视频`、`🎥 迪士尼`、`🎮 游戏平台`、`🔍 IP检测` 等。
    *   **地区自动分组**：自动提取 `🇭🇰 香港`、`🇯🇵 日本`、`🇺🇲 美国`、`🇨🇳 台湾`、`🇸🇬 狮城`、`🇰🇷 韩国`、`🇲🇾 马来西亚`、`🇮🇩 印尼`、`🇻🇳 越南`、`🇹🇭 泰国`、`🇮🇳 印度`、`🇦🇺 澳洲`、`🇬🇧 英国`、`🇩🇪 德国`、`🇮🇹 意大利`、`🇨🇱 智利` 等地区的节点（均自动排除 Emby 节点）。
*   **全面的规则集**：
    *   集成 ACL4SSR 维护的去广告 (`🛑 广告拦截`)、应用净化 (`🍃 应用净化`) 规则。
    *   微软、苹果、谷歌、Steam 等服务的直连或代理规则。
    *   国内外媒体智能分流。
*   **Surge 适配（`surge/luyuyun.dconf`）**：
    *   以 Surge「关联配置 / 分离配置段」的形式提供同一套策略组与分流规则，双机场、地区-机场分组、Emby 隔离、AI 分流等逻辑与 Clash 版一致。
    *   通过两个「资源池」策略组（`鹿语云` / `良心云`）区分机场，不依赖节点名是否含 `|`。
    *   另提供精简规则模块 `surge/luyuyun-rules.sgmodule`：规则与上面完全一致，但不含策略组（Surge 模块不能定义策略组），靠参数表把各类流量指向你自己的策略组，适合已经有自己配置的人一键安装。

## 🛠 使用方法

此配置文件主要配合支持 ACL4SSR 规则的**订阅转换**服务使用（如各类在线订阅转换网站或本地搭建的转换后端）。

1.  **获取配置文件地址**：
    将本项目中的 `luyuyun.ini` 文件内容托管到网络上（如 GitHub Raw 链接），或者直接使用本仓库的 Raw 地址：

    ```
    https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/luyuyun.ini
    ```

    直连访问不了时，可以换用国内镜像，任选其一。镜像都是第三方服务，并且有缓存 —— 仓库更新后 `ghfast.top` / `ghproxy.net` 约 5 分钟内同步，jsDelivr 最长要 12 小时，所以刚更新的配置请优先用直连。

    `ghfast.top`：

    ```
    https://ghfast.top/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/luyuyun.ini
    ```

    `ghproxy.net`：

    ```
    https://ghproxy.net/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/luyuyun.ini
    ```

    jsDelivr：

    ```
    https://cdn.jsdelivr.net/gh/dongyu23/ACL4SSR-Luyuyun-Liangxin@main/luyuyun.ini
    ```
    
2.  **进行订阅转换**：
    *   打开订阅转换工具（如 Subconverter）。
    *   在"远程配置"或"自定义配置"栏中，填入 `luyuyun.ini` 的在线地址。
    *   输入你的机场订阅链接（鹿语云、良心云订阅可混合导入）。
    *   生成新的 Clash 订阅链接。

3.  **导入 Clash**：
    将生成的订阅链接导入 Clash 客户端（Clash for Windows, Clash Verge, ClashX, OpenClash 等）即可使用。

> 💡 如需使用 `🐙 GitHub` 组的链式中转能力，需在本地 OpenClash 覆写中自定义 `中转优选` / `中转出口` 两个策略组。

### 🍎 Surge 使用方法（关联配置）

> ⚠️ **不要直接把 `surge/luyuyun.dconf` 的地址当配置或模块导入。** 它只是一个「配置段」文件，只含 `[Proxy Group]` 和 `[Rule]` 两段、**不含任何节点**：
> 直接导入成配置，得到的是 63 个全空策略组、规则指向两个不存在策略的配置；当成 `.sgmodule` 模块安装则不会生效（模块不能定义策略组）。
> 正确做法就是下面两步：建一个自己的配置，用 `#!include` 引用它。
> （想先跑起来的话，也可以把这个链接用「从 URL 下载**配置**」导入，再在 `[Proxy Group]` 段开头补上下面的两个资源池行；但那样得到的是本地副本，不随仓库更新。）
> 想要「模块」这种形态的话，用下方 🧩 的 `surge/luyuyun-rules.sgmodule` —— 但它带不了策略组，能力边界见那一节。
>
> 背景：Surge 的「模块」（`.sgmodule`）不能定义策略组（模块里的规则只能指向配置中已有的策略组），而这份模板的主体正是 60 多个策略组，
> 所以 Surge 版以 **关联配置（分离配置段）** 的形式提供：策略组和规则放在 `surge/luyuyun.dconf` 里，由你的 Surge 配置引用；机场订阅通过两个「资源池」策略组挂载。

1.  **新建一个 Surge 配置**，粘贴以下内容，并把两个订阅链接换成自己的（填机场提供的 Surge 订阅即可，完整的 Surge 配置或纯节点列表都可以）：

    ```
    [General]
    proxy-test-url = http://www.gstatic.com/generate_204
    always-real-ip = guzzoni.apple.com, *.guzzoni.apple.com, *.siri.apple.com, dejavu.apple.com, sequoia.apple.com, *.smoot.apple.com, *.push.apple.com
    skip-proxy = guzzoni.apple.com

    [Proxy Group]
    鹿语云 = select, policy-path=https://【鹿语云 Surge 订阅链接】, hidden=true
    良心云 = select, policy-path=https://【良心云 Surge 订阅链接】, hidden=true
    #!include https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun.dconf

    [Rule]
    #!include https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun.dconf
    ```

    其中 `proxy-test-url` 用于和 ini 的测速地址保持一致，可按需修改或删除；`always-real-ip` 与 `skip-proxy` 两行来自 AppleFlow，让 Siri 相关域名拿到真实 IP，如果配置里已有同名项，把域名合并进去即可。

2.  **重载配置**，即可看到 `🚀 节点选择`、`💬 Gemini`、`🇭🇰 香港-鹿语云` 等全部分组；策略组和规则随本仓库更新。

> 🏷 **导入时看不到名称和描述，是正常的**：Surge 的配置文件没有「名称 / 描述」指令（`#!name=`、`#!desc=` 只是 Surge **模块**的元数据，Loon / Quantumult X 的插件才用这类语法），Surge 不会从配置文件里读名字。
> Surge 列表里显示的名字来自 URL 或你自己在 Surge 里改的名字 —— 把第 1 步建的那个配置命名为「鹿语云 + 良心云」之类即可；`luyuyun.dconf` 的名字不会出现在界面上，它的内容以策略组和规则的形式并入你的配置。

> 💡 **版本要求**：上例把订阅行和 `#!include` 写在同一段，需要 **iOS 5.22 / Mac 6.9 及以上**；其中 `#!include` 直接引用 URL，手册标注的是 **Mac 6.0 及以上**。
> iOS 上如果无法直接引用 URL，改为引用本地文件：把 `surge/luyuyun.dconf` 的内容保存为配置目录下的同名文件，再把上面两处 `#!include` 改成 `#!include luyuyun.dconf`。
> 更早的版本不用 `#!include`：直接把 `luyuyun.dconf` 的全文粘进配置，并在 `[Proxy Group]` 段开头补上那两行资源池（更新规则需重新粘贴）。

> 🔒 **导入或重载时弹「TLS 错误 / 安全链接失败」**：这是当前网络到 `raw.githubusercontent.com` 的 TLS 握手被重置（国内网络常见；服务端证书与文件内容我这边实测均正常）。把上面两处 `#!include` 的地址换成下面的国内镜像即可，两处要同时换；五个镜像都失败时，用下面 💡 里的本地文件方式，完全不走网络。

> 🌐 **国内镜像**：`#!include` 的地址访问不了时，把上面两处同时换成下面任意一个（缓存情况同上；jsDelivr 的 `cdn` 也可以换成 `fastly` 或 `gcore`）。

`ghfast.top`：

```
https://ghfast.top/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun.dconf
```

`ghproxy.net`：

```
https://ghproxy.net/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun.dconf
```

jsDelivr：

```
https://cdn.jsdelivr.net/gh/dongyu23/ACL4SSR-Luyuyun-Liangxin@main/surge/luyuyun.dconf
```

`gh-proxy.com`（缓存滞后较明显，仓库更新后约 10 分钟才同步）：

```
https://gh-proxy.com/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun.dconf
```

`gh.ddlc.top`（偶发限流，连不上就换上面几个）：

```
https://gh.ddlc.top/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun.dconf
```

#### 🧩 只想把规则带进自己已有的配置？用精简规则模块（`.sgmodule`）

如果你的 Surge 配置里已经有策略组（机场托管配置通常都有），不想再搭资源池，可以改装这个模块：**它有名称和描述**，在「模块」页从 URL 一键安装。

> ⚠️ **能力边界（重要）**：Surge 模块**不能定义策略组**（手册原文：Modules cannot adjust the content of `[Proxy]` and `[Proxy Group]` sections），所以它**不带**全功能版的 63 个策略组 —— 「地区 × 机场」自动选优、Emby 隔离、双机场资源池、自动测速选优全都没有。
> 规则本身与全功能版**完全一致**（同一批 106 条，逐条核对过），区别只在每条规则走哪个策略：模块用参数表，`luyuyun.dconf` 用 63 个策略组。

不需要配置的部分（按 ini 各分组的默认成员写死）：

*   `DIRECT`：Siri 语音网关、苹果服务、全球直连、国内媒体、哔哩哔哩、微软、谷歌FCM、游戏平台、网易音乐、Emby；
*   `REJECT`：广告拦截、应用净化、节点测速；
*   AppleFlow 的 Siri DNS 设置（`always-real-ip` / `skip-proxy`）用 `%APPEND%` **追加**进你的 `[General]`，不覆盖你已有的值。

安装（模块页 → 从 URL 安装模块）：

```
https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun-rules.sgmodule
```

`ghfast.top`：

```
https://ghfast.top/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun-rules.sgmodule
```

`ghproxy.net`：

```
https://ghproxy.net/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun-rules.sgmodule
```

jsDelivr：

```
https://cdn.jsdelivr.net/gh/dongyu23/ACL4SSR-Luyuyun-Liangxin@main/surge/luyuyun-rules.sgmodule
```

`gh-proxy.com`（缓存滞后较明显，仓库更新后约 10 分钟才同步）：

```
https://gh-proxy.com/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun-rules.sgmodule
```

`gh.ddlc.top`（偶发限流，连不上就换上面几个）：

```
https://gh.ddlc.top/https://raw.githubusercontent.com/dongyu23/ACL4SSR-Luyuyun-Liangxin/main/surge/luyuyun-rules.sgmodule
```

启用时会弹出参数表，共 12 项，每项填**你自己配置里对应的策略组名**：

*   默认值就是全功能版的组名；你的配置里没有这些组时，Surge 会报「未知策略」—— 把该项换成你自己的组即可；
*   某个类别不需要代理就填 `DIRECT`；
*   多个类别可以填同一个组（例如 OpenAI / Claude / Gemini / Trae 都指向你的 `AI专线`）。

> 与 `luyuyun.dconf` **二选一，不要同时启用**，否则同一批规则会重复一遍。

## 📂 文件说明

*   `luyuyun.ini`: 核心配置文件，包含规则集（Rulesets）定义和代理组（Proxy Groups）策略。
*   `surge/luyuyun.dconf`: Surge 适配版，包含与 ini 对应的 `[Proxy Group]` 和 `[Rule]` 两个分离配置段，需在 Surge 配置中通过 `#!include` 引用（见上方「Surge 使用方法」）。
*   `surge/luyuyun-rules.sgmodule`: Surge 精简规则模块，规则与 `luyuyun.dconf` 完全一致但不含策略组，靠参数表指定走向，适合已经有自己策略组的配置一键安装（见上方「🧩 精简规则模块」）。

## 📝 注意事项

*   **节点命名规范（重要）**：配置依赖正则区分机场与地区，请确保节点命名规范 ——
    *   良心云节点名需含 `|` 分隔符，鹿语云节点名不含 `|`；
    *   节点名需含地区关键字（如"香港"、"美"、"日本"等）；
    *   Emby 节点名需含 `emby` 关键字；TikTok 需要名称中含"家宽"的节点。
*   Emby 策略组使用 `select` 手动选择模式，默认 DIRECT，可选日本、韩国及正则匹配的 Emby / 香港节点。
*   如订阅中只有鹿语云（或只有良心云）的节点，对应缺失的"地区-机场"分组会为空，属正常现象，不影响其他分组使用。
*   **Surge 版使用前提**：
    *   配置里必须先定义名为 `鹿语云`、`良心云` 的两个资源池策略组，**名称不要改**（`luyuyun.dconf` 里所有分组的节点都取自这两个组）。
    *   只有一家机场时，两个资源池都填同一个订阅链接即可，不影响使用。
    *   两家节点重名时，后导入的同名节点会被忽略，可给资源池加上 `external-policy-name-prefix=[鹿语云]` 这类前缀加以区分。
    *   需要 iOS 5.22 / Mac 6.9 及以上（见上方「Surge 使用方法」的版本要求）。
*   **Surge 版与 ini 的差异**：
    *   `🐙 GitHub` 分组不含「中转优选 / 中转出口」（它们是 OpenClash 覆写里自定义的，Surge 版未定义）；需要链式代理请参考 [Surge 官方指引 · 用例 #3](https://kb.nssurge.com/surge-knowledge-base/zh/guidelines/proxy-provider)。
    *   测速地址由 `[General]` 的 `proxy-test-url` 决定（策略组上的 `url=` 参数新版 Surge 已忽略，故未保留），上方示例已设为与 ini 相同的地址。
    *   规则集里少量 `URL-REGEX` / `PROCESS-NAME` 规则（如 `Download.list`、`ProxyMedia.list`）在 Surge 上会生效，而 Clash 通常忽略它们。
    *   自动测速分组关闭了"优选节点变化"通知（`no-alert=true`）；带 REJECT 兜底的分组开启了 `evaluate-before-use=true`，避免首次使用时测试未完成先命中 REJECT。
*   **Apple 智能与 Siri 的 DNS 设置**：分流规则之外，AppleFlow 还有两项 DNS 类设置（Surge 的 `always-real-ip` / `skip-proxy`，Clash 的 `fake-ip-filter`）。它们不属于分流规则，`luyuyun.ini` 和 `luyuyun.dconf` 都写不进去，需要手动配置：
    *   **Surge**：两行已包含在上方 Surge 示例的 `[General]` 里。
    *   **Clash / OpenClash（Fake-IP 模式）**：把下列域名加入 DNS 设置的 Fake-IP 过滤列表（对应 Mihomo 的 `dns.fake-ip-filter`；清单取自 AppleFlow 的 Mihomo 模板）：

        ```
        guzzoni.apple.com, +.guzzoni.apple.com, +.siri.apple.com, dejavu.apple.com, sequoia.apple.com, +.smoot.apple.com, +.push.apple.com, gspe1-ssl.ls.apple.com, +.issuer.apple.com, +.ropes.apple.com, mask-api.icloud.com, mask.icloud.com, mask-h2.icloud.com, +.app.apple.com, +.apple-relay.apple.com, +.apple-relay.cloudflare.com, +.apple-relay.fastly-edge.com, +.apple-relay.akamaized.net
        ```

    *   **`✨ 苹果智能` 请选支持 UDP / QUIC 的美国节点**，也不要对 `apple-relay.*` 做 QUIC 拦截，否则相册「高质量消除」等功能会报错。

## ⚠️ 免责声明

*   **非官方身份**：本人仅为鹿语云的普通用户，**非鹿语云官方人员**。本配置文件系个人为提升使用体验而制作，与鹿语云官方无关。
*   **无服务承诺**：本项目按"原样"提供，**本人不提供任何形式的咨询、售后或技术支持服务**。使用本配置所产生的任何问题或风险，请自行承担。

---
*基于 ACL4SSR 规则集制作；Apple 智能与中文 Siri 分流规则来自 [AppleFlow](https://github.com/Kianuni/AppleFlow)（MIT）*
