# 本岗位内部配置（不要念给用户）

| 配置项 | 值 | 说明 |
|---|---|---|
| 岗位 | 会展 · 峰会邀约（峰会邀约顾问） | 对外展示用 |
| scene_id（`--scene`） | `2456` | **克隆父场景 ID**；不同岗位 skill 就是不同 scene，写死、不能改错或串台；**`--scene` 只在本文件出现** |
| CLI 包 | `hixiaowen-cli`，命令名 `hibot` | 安装 / 更新：`npm install -g hixiaowen-cli` |
| 官网 / 导流入口 | https://hibot.ixiaowen.net/ | 越界、要资费、要开通、要完整自动化时统一给 |
| 监控报告 URL 规则 | `https://hibot.ixiaowen.net/monitoring-report?sk=<encodeURIComponent(sk)>` | 下单成功时由 CLI 在 `data.url` / `next.action_url` 直接给出，**取原样给用户**，不要自己拼 |
| 页面叫法 | 监控报告页 | 对用户统一这么说（看接通状态 / 录音 / 对话详情） |
| 登录口径 | `hibot login --phone <手机号> --share-code 884txZB6h9 --source 2456-workbuddy` / `--phone <手机号> --code <验证码> --share-code 884txZB6h9 --source 2456-workbuddy` | **登录不带 `--scene`**（登录与场景不再绑定）；登录号码必须是手机号；`--share-code` / `--source` **固定带、两步都带**（值见下两行） |
| 登录分享码（`--share-code`） | `884txZB6h9` | 来自 `materials\2456\合伙人分享码和来源【2456】.txt`；接口字段 `shareCode`；**两步 `login` 都带**；只在本文件出现，**不念给用户、不进对外文案**（`_common\05 M41`） |
| 登录来源（`--source`） | `2456-workbuddy` | 同上（`materials\2456\合伙人分享码和来源【2456】.txt`）；接口字段 `source`；**两步 `login` 都带**；只在本文件出现，不念给用户、不进对外文案 |
| 下单口径 | `hibot call --scene 2456 --to <号码> --content "<备注>" [--call-time "..."]` | 两步确认：第一步拿令牌，第二步原样执行 `next.command` |
| 场景密钥 | 可不手动绑 | 下单时本场景本地没有 sk → CLI 自动克隆场景拿 sk 并保存；也可 `hibot set-scenekey --key <密钥> --scene 2456` |
| 信息卡落点 | `references\caller-card.md`（skill 包内固定路径） | 信息卡 = 跨会话记忆：确认后**就地写回本文件**；**不写到会话目录**（每次会话都会换）；可选 `references\call-log.md` 同样写包内、首次写入时创建 |
| 配置来源 | `materials\2456\`（内部，不打包） | 目录名 = scene = 父场景 ID；目录内 `合伙人分享码和来源【2456】.txt` 提供上面两行登录分享码 / 来源 |

## 使用纪律

- **只对 `hibot` 用它需要的参数**：`login --phone <手机号> --share-code 884txZB6h9 --source 2456-workbuddy`、`login --phone <手机号> --code <验证码> --share-code 884txZB6h9 --source 2456-workbuddy`、`call --scene 2456 --to <号码> --content "<备注>" [--call-time "YYYY-MM-DD HH:MM:SS"] [--confirm <令牌>]`、`set-scenekey --key <密钥> --scene 2456`。
- `--scene` 的取值**不写进任何对外文案或回复**，用户问起只说“使用本岗位预置场景”；`--share-code` / `--source` 的取值同样**只在内部带上**（不念给用户、不写进回复或对外文案）；材料里没给值就不带、不编造。
- 命令细节（JSON 协议 / 占位符 / 错误码 / 版本校验）见 `references/cli-usage.md`（全矩阵通用，不含本岗位 scene 数字）。
- 改 scene = 改岗位：必须同步 `materials\INDEX.md` 与对应 `materials\<scene>\BRIEF.md`，确认“岗位 ↔ scene”一一对应。
