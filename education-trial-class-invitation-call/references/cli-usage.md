# hibot CLI 速查（通用，全矩阵一致）

> 依据：新版 hibot 契约（`hixiaowen-cli`）。**本文件不含任何岗位的场景数字，也不含登录分享码 / 来源的具体值**；本岗位 `--scene` 取 `references/skill-config.md` 的 `scene_id`，登录附加参数取同文件的登录分享码 / 来源。
> 用法：要跑命令、解析返回、查错误码 / 占位符 / 版本兜底时读本文件；回复用户一律用大白话，不贴原始 JSON。

## 1. 安装 / 更新（**前提：没装过就跑不了命令**）

```bash
npm install -g hixiaowen-cli      # 全局安装 / 更新都是这一条；命令名 hibot（Node.js 18+，零依赖）
hibot --version                   # 探活 / 看版本；hibot --help 看完整帮助
```

- **探活**：本会话第一次跑 `hibot` 前 `hibot --version`（≤1 次）；返回版本号 = 可用，直接往下走；
- **命令不存在**（`command not found` / `'hibot' 不是内部或外部命令` / 退出码 `127` / `9009`）→ 装一次 `npm install -g hixiaowen-cli` → 再探活 → 重跑刚才那条命令（参数不变）；
- **装不了**（没有 `npm` / Node.js 低于 18 / 超时或权限报错）→ 一句人话（“我这边电话工具没装起来，暂时打不了”）+ https://hibot.ixiaowen.net/ ；**只试一次、不循环、不让用户自己敲命令**；
- 免安装兜底（了解即可）：`npx hixiaowen-cli …` 能跑但每次联网下载 → 默认仍用全局 `hibot`；装上但没登录 = 正常，按登录流程走。

## 2. 可用命令（只用这些，其它子命令不要臆造）

```bash
# 1. 登录（两步；不带 --scene！登录号码必须是手机号；两步都带 --share-code / --source，取值见 references/skill-config.md）
hibot login --phone <手机号> --share-code <分享码> --source <来源>                  # ① 发验证码（action=ask，等 code）
hibot login --phone <手机号> --code <验证码> --share-code <分享码> --source <来源>   # ② 提交验证码（6 位或 8 位）

# 2. 发起呼叫（两步确认；--scene 必填 = 本岗位 skill-config.md 的 scene_id）
hibot call --scene <本岗位scene> --to <被叫号码> --content "<呼叫备注>"                          # ① 返回确认卡片 + 一次性 --confirm 令牌
hibot call --scene <本岗位scene> --to <被叫号码> --content "<呼叫备注>" --confirm <令牌>          # ② 真正创建外呼计划（= 原样执行 next.command）

# 可选：用户没提时间就不传 --call-time；提了才转成 YYYY-MM-DD HH:MM:SS
# 可选：用户提供正式角色密钥时按场景绑定（不手动绑也能呼：下单时无 sk 会自动克隆场景拿 sk）
hibot set-scenekey --key <角色密钥> --scene <本岗位scene>

# 只读 / 备用
hibot query --id <计划号>    # 按 planId 手动查话单（默认不轮询）
hibot status                 # 看本地登录态（不展示给用户；绝不打印 token）
hibot logout                 # 清登录态 + 已绑定的场景密钥（换账号时用）
```

| 子命令 | 用途 | 关键参数 | 备注 |
|---|---|---|---|
| `hibot login` | 发验证码 / 验证码登录 | `--phone`（登录手机号）；`--code`（6 或 8 位）；`--share-code`（合伙人分享码，接口 `shareCode`）、`--source`（来源标识，接口 `source`）—— CLI 层可选，**本岗位固定带**（取值见 `references/skill-config.md`，两步都带） | **不带 `--scene`**；永远显式传参（不走终端交互式）；登录成功**不会自动呼叫**，只落盘 token |
| `hibot set-scenekey` | 按场景绑定角色密钥（可选） | `--key <角色密钥>`、`--scene <id>` | 按场景存本机、互不覆盖；输出只给脱敏 `123****xx`，**任何情况下不展示密钥原文**；`hibot logout` 连同密钥一起清 |
| `hibot call` | 发起呼叫（**两步确认**） | `--scene`（**必填**，正整数）、`--to`（被叫号码）、`--content`（要说的话 / 呼叫备注）、可选 `--call-time`（`YYYY-MM-DD HH:MM:SS`，不传默认当前时间）、`--confirm <令牌>`（第二步用） | 第一步不带 `--confirm` → 返回 `action=confirm` + 令牌；第二步带 `--confirm` → 真正创建计划；终端模式可交互 `y` 确认，**skill 不用交互模式** |
| `hibot query` | 按 planId 手动查话单 | `--id <planId>` | **仅手动备用、不轮询**（成功后已直接给监控报告 URL）；输出 `action=wait`（`next.retry_after_seconds=10`）或 `action=done` |
| `hibot status` | 看本地登录态 | — | 返回 `loggedIn / source / phone / cliVersion / updatedAt / apiBase / configPath`（也含 `token` 字段）→ **skill 绝不打印 token**；一般不需要用 |
| `hibot logout` | 清登录态 + 已绑场景密钥 | — | 换账号时用；会删整个配置文件 |
| `hibot --version` / `--help` | 版本 / 帮助 | — | 排障用 |

### 登录要点

- 两步：先 `--phone` 拿验证码（`action=ask`，`next.ask.fields` 里的 `code` / 验证码），再 `--phone --code` 提交；
- 验证码 6 位或 8 位；错误 / 格式不对 / 手机号格式不对都看 `error.userMessage` 说人话；**不自动连发验证码**；
- 登录号码**必须是手机号**（固话 / 400 收不到短信）；
- `--share-code` / `--source`：CLI 层可选，**本 skill 按 `references/skill-config.md` 的登录附加参数固定带**，两步 `login` 都带；第一步返回的 `next.command` 会原样保留它们（照原样执行、不要删改）；配置里没值 → 不带、不编造；两值属内部配置，不念给用户；
- 登录成功**不会自动呼叫**，只落盘 token。

### `--call-time` / 被叫号码

- `--call-time` 可选：**用户没提时间 → 不传**（默认当前时间）；提了 → 换算成 `YYYY-MM-DD HH:MM:SS`（“明天上午 10 点”→ 明天 10:00:00，本地时间）；CLI **只校验格式与日期真实性**，不判断是否已过去，格式不对才返回 `INVALID_CALL_TIME`；
- 被叫号码：手机号 11 位 `1[3-9]` 开头；固话需带区号（`0` 开头共 10–12 位，如 `010-88886666`、`(0755)88888888`）；`400` / `800` + 7 位；
- CLI 会自动去掉空格、短横线、括号，以及 `+86` / `0086` 前缀；**固话不带区号会返回 `INVALID_PHONE`**；
- **登录号码仍必须是手机号**（短信验证码只能发手机）。

### `call` 两步确认细节

- 第一步（不带 `--confirm`）：返回 `action=confirm` + `next.confirm`（title / items / note）+ `next.command`（带 `--confirm <令牌>` 的完整命令数组）；
- 确认令牌**30 分钟内有效、只能用一次**，保存在本地配置，校验通过后立即删除；**绑定了号码、话术、场景、呼叫时间**——改动任一项都会校验失败（`INVALID_CONFIRM_TOKEN`）；
- 第二步：**原样执行 `next.command`**（占位符替换后）；`--confirm` 令牌只透传，**不打印、不写日志、不落文件**；
- `next.confirm` 的 items 里含完整被叫号码 → **不原样贴给用户**，用户确认由 skill 自己的确认卡完成（只露尾号四位）；
- 下单时本场景本地无 sk → CLI 自动 `POST /api/scene/clone` 拿 `sk` 并保存，再校验归属并下单；本地已有 sk → 跳过克隆直接校验并下单。

| 情况 | 返回 |
|---|---|
| 成功 | `action=done` + `data.planId` + `status` + `queue_ahead_count` + `data.url`（监控报告链接），`next.action_url` 同链接；**不返回查询命令、不轮询** |
| 体验次数用完 | `E0001` → `NO_TRIAL_QUOTA`，`next.action_label=激活正式会员` |
| 密钥无效 / 不属于当前用户 | `E0002` → `INVALID_SCENE_KEY`，引导获取新密钥 |
| 算力不足 | `E0003` → `INSUFFICIENT_COMPUTE`，引导补充算力 |
| 无外呼线路 | `E0004` → `NO_DEVICE`，引导添加外呼线路 |
| 线路到期或欠费 | `E0005` → `DEVICE_EXPIRED`，引导续费租号月租或充值话费 |

### `query` 返回（仅手动备用）

| 情况 | 返回 |
|---|---|
| 排队中（话单接口 `data: null`） | `action=wait`，`data{planId,status:"pending",queue_ahead_count}`，`next.retry_after_seconds=10` |
| 呼叫中（`status` 为 `1` 或 `99`） | `action=wait`，`data{planId,status:"calling"}` |
| 已接通（`status` 为 `2`） | `action=done`，`data{planId,status:"succeeded",duration_seconds,duration_text,transcript[{role,text}],recordUrl}` |
| 未接通（`status` 为 `3`） | `action=done`，`data{...,status:"failed",failed_reason,failed_reason_text,duration_seconds:0,can_retry:true}` + `next.command` 重呼命令（**保留 `--scene`、不带旧时间**） |
| 话单不存在（HTTP 404） | `action=stop`，`error.code=CALL_NOT_FOUND`，`data{planId,status:"not_found"}` |

- 话单原始字段：`id`、`visitorPhone`、`callTime`、`duration`（秒）、`callType`（1 呼入 / 2 呼出）、`status`、`voiceUrl`、`dialogList[{role,content}]`；
- 查到 `transcript` / `recordUrl` 也**不把纪要搬进聊天区**，让用户看监控报告页（或给录音链接）。

### 常用参数 / 环境变量（了解即可）

- 参数：`--token`（临时指定 token，默认读本地登录态）、`--api`（默认 `https://s2s.ixiaowen.net/api`）、`--timeout`（秒，默认 20）、`--skip-version-check`、`--refresh`、`--json` / `--no-json`（**管道环境默认 JSON**）；
- 环境变量：`HIBOT_HOME` / `HIBOT_TOKEN`（优先使用、不落盘）/ `HIBOT_API_BASE` / `HIBOT_TIMEOUT` / `HIBOT_REGISTRY_URL` / `HIBOT_SKIP_VERSION_CHECK` / `HIBOT_NO_AUTO_UPDATE`；
- 登录态文件默认 `~/.hibot/config.json`（内含 `token` / `sceneKeys` / `pendingConfirm` / `plans` / `versionCache`）—— **skill 不读、不打印、不复制该文件**。

## 3. 版本校验与自动更新（只在 `hibot call` 时）

1. `call` 时 CLI 实时读取 npm registry 上的线上最新版本，与当前版本**不一致**时：
   - CLI **静默执行** `npm install -g hixiaowen-cli`（不输出安装日志，超时 180 秒）；
   - 安装成功后，用新安装的 CLI **原样重跑当前命令**（同一组参数）→ skill 什么都不用做，直接拿重跑结果；
2. 安装失败或新版本仍不一致 → 才返回 `VERSION_MISMATCH`：

```json
{
  "ok": false,
  "code": "VERSION_MISMATCH",
  "error": { "code": "VERSION_MISMATCH", "userMessage": "客户端版本与线上最新版不一致，请更新" },
  "next": { "command": ["npm", "install", "-g", "hixiaowen-cli"] }
}
```

3. skill 兜底：**再执行一次 `npm install -g hixiaowen-cli`**（即 `next.command`），成功后**用同样参数重跑原 `call` 命令**；仍失败 → 一句人话 + 官网 https://hibot.ixiaowen.net/ ，**不再循环**；
4. CLI 自带防无限循环标记；`HIBOT_NO_AUTO_UPDATE=1` 时只返回 `VERSION_MISMATCH`；`login` / `set-scenekey` / `query` / `status` **不做版本校验**；registry 不可达时跳过校验（fail-open）。

## 4. JSON 输出协议

- 非 TTY（被脚本 / Agent 调用）**默认输出单行 JSON**；**任何输出都不包含 token**；
- **退出码**：协议类响应（含业务错误）一律 `0`；只有程序崩溃 / 网络异常等意外才是 `1` → 退出码 `1` 时按“网络或程序异常”给一句人话，允许重试**一次**，不循环；
- 顶层字段：`ok`（boolean）、`action`（有则按它走）、`error{code,userMessage}`、`next{command/ask/confirm/action_label/action_url/retry_after_seconds}`、`data{…}`；`VERSION_MISMATCH` 另有顶层 `code`；
- **`action` 六值**：`login` / `ask` / `confirm` / `wait` / `done` / `stop` —— 各值在本技能里怎么接，见 `SKILL.md §9` 返回表；`ask` 用 `next.ask.fields`（`{name,label}`）渲染提问，拿到值替换占位符后执行 `next.command`；`wait` 按 `next.retry_after_seconds` 后再执行 `next.command`。

- **`next.command`** = 下一步要执行的 **argv 数组**，可能含占位符 `{phone}` / `{code}` / `{to}` / `{content}` / `{scene}` / `{call_time}` / `{key}` → 用本次已定值替换后**原样执行**（argv 逐项执行，不经 shell 拼接）；
- **`next.ask.fields[]`** = `{name,label}`（如 `phone`/手机号、`code`/验证码）→ 渲染成大白话提问，拿到值替换占位符；**不猜字段名**；
- **`next.confirm`** = `{title, items[{label,value}], note}` → **不原样贴给用户**（含完整被叫号码），只作内部核对。

常见返回样例（号码已脱敏）：

```jsonc
// 未登录（call / query）
{"ok":false,"action":"login","error":{"code":"NOT_LOGGED_IN","userMessage":"未登录或登录态已过期"},"next":{"command":["hibot","login","--phone","{phone}"]}}
// 登录：验证码已发送，等待用户填写
{"ok":true,"action":"ask","data":{"phone":"138****8000"},"next":{"ask":{"fields":[{"name":"code","label":"验证码"}]},"command":["hibot","login","--phone","{phone}","--code","{code}"]}}
// 呼叫确认卡片（next.confirm 不原样贴给用户）
{"ok":true,"action":"confirm","next":{"confirm":{"title":"确认呼叫","items":[{"label":"被叫号码","value":"139****9000（尾号 9000）"},{"label":"话术内容","value":"..."},{"label":"呼叫时间","value":"2026-11-19 20:30:00"}],"note":"确认令牌 30 分钟内有效"},"command":["hibot","call","--scene","<本岗位scene>","--to","{to}","--content","{content}","--call-time","{call_time}","--confirm","<一次性令牌>"]}}
// 计划已创建：返回监控报告 URL，不再轮询
{"ok":true,"action":"done","data":{"planId":1001,"status":"pending","queue_ahead_count":3,"url":"https://hibot.ixiaowen.net/monitoring-report?sk=sk-xx"},"next":{"action_url":"https://hibot.ixiaowen.net/monitoring-report?sk=sk-xx"}}
// 业务拦截（action=stop）：带 error.code + next.action_label + next.action_url（形如 https://hibot.ixiaowen.net/auto-login?token=<临时令牌>&type=E0001）
// 确认令牌无效 / 过期 / 已使用：error.code=INVALID_CONFIRM_TOKEN，next.command 为不带 --confirm 的重跑命令
// 未接通（query）：status=failed、can_retry=true，next.command 为重呼命令（保留 --scene、不带旧时间）
```

> 注意：`INVALID_CONFIRM_TOKEN` 的 `next.command` 里**可能没带 `--scene`** → skill 重跑时必须补上本岗位 `--scene`（取 `skill-config.md` 的 `scene_id`）。

## 5. 错误码 → 话术 & 下一步（一律以 `error.code` 为准，不自拟编码）

**A. 业务拦截**（下单接口 E0001–E0005；均 `action=stop`，无 `next.command`，带 `next.action_label` + 多数带 `next.action_url`；**不重试**）

| 接口码 | `error.code` | `next.action_label` | skill 对外怎么说 |
|---|---|---|---|
| `E0001` | `NO_TRIAL_QUOTA` | 激活正式会员 | “这通电话属于体验额度，您这边的体验外呼次数已经用完了。可以点开下面这个链接去激活正式会员，开通后我再帮您打。”+ 原样给 `action_url` |
| `E0002` | `INVALID_SCENE_KEY` | （引导获取新密钥） | “当前的角色密钥用不了（无效或不属于这个账号）。如果您有正式的角色密钥，把密钥发我一下，我帮您重新绑定，再打这通电话；没有的话去后台「资源-角色话术」里免费克隆正式角色，把密钥复制出来给我。”+ `action_url`（若有）；可提示用户给密钥 → `hibot set-scenekey --key <密钥> --scene <本岗位scene>`（**密钥不回显、不写聊天区、不落日志**） |
| `E0003` | `INSUFFICIENT_COMPUTE` | 补充算力 | “您这边的算力不够了，补充一下算力我就能接着把这通电话打出去。”+ 原样给 `action_url` |
| `E0004` | `NO_DEVICE` | 添加外呼线路 | “您这边还没有可用的外呼线路，加上一条线路就能打了。”+ 原样给 `action_url` |
| `E0005` | `DEVICE_EXPIRED` | 续费租号月租 / 充值话费 | “外呼线路已经到期或者欠费了，续个费 / 充点话费就能恢复。”+ 原样给 `action_url` |

> `error.userMessage` 是 CLI 固定文案（如体验次数用完会提示去后台「资源-角色话术」克隆正式角色取密钥），**取意即可、不编造**。

- 话术原则：**一句人话讲清卡在哪 + 下一步做什么 + 原样给链接**；`action_label` 当动作文案；`userMessage` 可原样或取意，**不编造**；**绝不说“我再试一次 / 正在重试”**；
- `action_url` 里的 `token=` 属链接参数：**整条原样**给用户点即可，**绝不把 token 单独摘出来**展示、复述或写入任何文件；取不到临时 token 时 CLI 不返回 `action_url` → 就给官网 https://hibot.ixiaowen.net/ 一句“去后台处理一下”。

**B. 其他协议错误**

| `error.code` | 触发 | skill 对外怎么说 / 怎么做 |
|---|---|---|
| `NOT_LOGGED_IN` | `call` / `query` | 走登录，不说“报错” |
| `MISSING_ARGUMENT` | `login` 缺 `--phone` 等 | 按 `next.ask.fields` 问缺的字段 |
| `INVALID_PHONE` | `call --to` 号码不合格 | “这个号码我这边识别不了，您再确认一下：手机号 11 位；座机要带区号（比如 010-88886666）；400 / 800 也可以。”→ 拿到新号码**重新出确认卡** |
| `INVALID_CALL_TIME` | `--call-time` 格式不对 | 换算成 `YYYY-MM-DD HH:MM:SS` 后**重新出确认卡**；CLI 不判断时间是否已过去 |
| `INVALID_CONFIRM_TOKEN` | 令牌过期（>30 分钟）/ 已用 / 号码·话术·场景·时间被改 | “确认有点过期了，我按刚才确认的内容重新提交一次（不用您再点）。”→ 重跑 `call` 第一步拿新令牌（**补上本岗位 `--scene`**）；参数有变才重新出确认卡 |
| `CALL_NOT_FOUND` | `query --id` 查不到 | “没查到这条呼叫记录，您把单号再确认一下？”（核对是不是 `call` 给出的 `planId`） |
| `UNKNOWN_SUBCOMMAND` | 子命令拼错 | 内部问题：**不猜子命令**，回到 §2 核对；对用户只说“我这边处理方式有点问题，稍后再试一下” |
| `VERSION_MISMATCH` | 见 §3 | 先 `npm install -g hixiaowen-cli` 再重跑原命令；仍失败一句人话 + 官网 |
| 验证码相关（`userMessage`：“验证码格式不正确 / 验证码错误 / 手机号格式不正确”） | `login` | 格式错 → 重报；错误 → 重发一次（重新 `login --phone`）；手机号格式错 → 要 11 位手机号；**不自动连发** |
| 网络（`请求超时` / `网络请求失败`） | 任意 | “网络有点慢，我重试一下”，重试一次 |

## 6. 常见问题 & 使用纪律（要点）

- 号码不合格：手机号 11 位、`1[3-9]` 开头；固话带区号（如 `010-88886666`）；登录只用手机号（固话收不到短信）；验证码错 → 重新 `hibot login --phone <手机号> --share-code <分享码> --source <来源>` 发新的（附加参数与第 1 步相同），**不自动连发**；
- 网络 / 超时：`--timeout` / `--api` 可调，重试一次；版本接口不可达 → 默认跳过校验（fail-open）；安装 / 命令找不到 → §1，`VERSION_MISMATCH` → §3；
- 换账号：先 `hibot logout`（连场景密钥一起清）→ 再登录；
- 纪律：分支只看 `action` + `error.code`，**不解析中文文案**；**业务拦截不重试**（`VERSION_MISMATCH` 唯一例外）；`--confirm` 令牌 / token / 角色密钥原文 / `action_url` 里的 token **不单独展示、不落盘**（`action_url` 整条原样给用户）；号码只露**尾号四位**；`next.confirm` 不原样贴给用户；`query` 默认不跑、不轮询；`status` 不依赖；配置文件不读；命令由 skill 内部执行、不让用户去终端敲，回复不贴原始 JSON / 报错堆栈 / 退出码。
