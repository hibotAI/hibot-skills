# HiBot AI Voice Skills（HiBot 电话数字员工技能集）

面向真实业务外呼场景的 Agent Skills 技能集合，支持单通即时外呼、定时预约外呼及少量号码逐通呼出，支持查看通话接通状态、录音与对话详情（监控报告页），并支持跨会话记忆与更新主叫背景信息。

## 已收录技能

| 技能名称 | 目录路径 | 适用场景 |
|---|---|---|
| **峰会邀约顾问** (`Exhibition & Summit Invitation Consultant`) | `skills/exhibition-summit-invitation-call` | 会展/峰会商务邀约外呼、权益与规则说明、拒绝转场及微信对接跟进 |
| **线下邀约专员** (`Offline Visit & Trial Invitation Specialist`) | `skills/education-trial-class-invitation-call` | 线下体验邀约外呼、位置/价格/质量异议应对及就近网点回电预约 |
| **新品派样客服** (`New Product Sampling Service`) | `skills/retail-liquor-tasting-sampling-call` | 新品免费派样回访、零风险寄样政策沟通、地址核对登记与发货跟进 |
| **招商陌拜顾问** (`Franchise & Channel Outreach Consultant`) | `skills/catering-franchise-outreach-call` | 招商留资首呼破冰、合作政策与门槛说明、顾虑化解及微信对接跟进 |
| **合约赠机顾问** (`Contract Benefit & Device Gift Consultant`) | `skills/telecom-contract-phone-gift-call` | 达标权益发放回访、消除套路顾虑说明、硬件/礼赠配置确认及收货地址核对 |
| **套餐福利顾问** (`Plan Benefit & Loyalty Advisor`) | `skills/telecom-plan-benefit-advisor-call` | 老用户专属权益回访、周期与门槛透明沟通、分层引导登记地址 |
| **升级礼推荐专员** (`Upgrade Benefit Referral Specialist`) | `skills/telecom-upgrade-gift-referral-call` | 老用户增值权益回访、零隐性扣费声明、官方查验破疑及福利开通确认 |
| **留资核实专员** (`Lead Verification & Dispatch Specialist`) | `skills/home-decor-lead-verification-call` | 线上留资线索首呼核实、服务区域确认、需求清单摸底与精准派单转接 |
| **卖车线索初筛** (`Car Sale Lead Screening Specialist`) | `skills/automotive-car-sale-lead-screening-call` | 车主卖车线索首轮初筛、登记来路说明、免费评估引导及意向确认 |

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
