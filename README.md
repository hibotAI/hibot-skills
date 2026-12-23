# HiBot AI Voice Skills（HiBot 电话数字员工技能集）

面向真实业务外呼场景的 Agent Skills 技能集合，支持单通即时外呼、定时预约外呼及少量号码逐通呼出，支持查看通话接通状态、录音与对话详情（监控报告页），并支持跨会话记忆与更新主叫背景信息。

## 已收录技能

| 技能名称 | 目录路径 | 适用场景 |
|---|---|---|
| **峰会邀约顾问** (`Exhibition & Summit Invitation Consultant`) | `skills/exhibition-summit-invitation-call` | 会展/峰会商务邀约外呼、权益与规则说明、拒绝转场及微信对接跟进 |
| **线下邀约专员** (`Offline Visit & Trial Invitation Specialist`) | `skills/education-trial-class-invitation-call` | 线下体验邀约外呼、位置/价格/质量异议应对及就近网点回电预约 |
| **新品派样客服** (`New Product Sampling Service`) | `skills/retail-liquor-tasting-sampling-call` | 新品免费派样回访、零风险寄样政策沟通、地址核对登记与发货跟进 |
| **招商陌拜顾问** (`Franchise & Channel Outreach Consultant`) | `skills/catering-franchise-outreach-call` | 招商留资首呼破冰、合作政策与门槛说明、顾虑化解及微信对接跟进 |

## 快速安装

支持 Claude Code、Cursor、Codex、OpenClaw 等主流 Agent 工具：

```bash
npx skills add hibotAI/hibot-skills
```

如需手动安装，也可将 `skills/` 下对应技能目录复制到项目或全局技能目录（如 `.agents/skills/`、`.claude/skills/` 或 `.dsh/skills/`）。

## 使用边界说明

- 仅支持单通、定时及少量号码逐通外呼与结果查询；
- 来电自动接听、一键批量导入号码群呼及硬件外呼不在本技能集范围内；
- 更多岗位数字员工与完整自动化流程，请访问：[https://hibot.ixiaowen.net/](https://hibot.ixiaowen.net/)
