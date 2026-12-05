# Grok Bot Builder Portfolio · sovpath

中文为主 · short English below.

这是一份 **公开快照**：从作者在 [Grok](https://grok.com) / Grok Bot 里自建的可复用技能（skills / workflows）中，挑出适合对外展示的部分整理而成，用于说明「如何用 AI 助手搭自定义流程」，而不是公司销售资料，也不是完整工作区镜像。

- 作者展示名：**sovpath** · X：[@JohnnyLBen](https://x.com/JohnnyLBen)
- 作者不是专职程序员，日常是和 AI 一起做的 vibe coding / 流程编排。
- 仓库里 **没有** 客户资料、合同订单、密钥、账单、内网路径或私有业务 SOP。
- 许可：见 [`LICENSE`](./LICENSE)（MIT）。

## 这个仓库里有什么

| 路径 | 说明 |
| --- | --- |
| [`skills/reframe`](./skills/reframe/SKILL.md) | 点名后才启用：把含糊需求补成可核对的专业说法，改写后暂停确认 |
| [`skills/task-deepener`](./skills/task-deepener/SKILL.md) | 高复杂度或点名时：四步专家诊断 → 改写成「本次执行说明」→ 暂停确认 |
| [`skills/blocked-task-recovery`](./skills/blocked-task-recovery/SKILL.md) | 中途报错 / 中断 / 资源恢复：用证据复盘，主动接续，并把复盘写成下次验收条件 |
| [`skills/x-post-explain`](./skills/x-post-explain/SKILL.md) | 读 X（Twitter）链接：总结、翻译、讨论串、视频要点（中文输出） |
| [`skills/agently-mail`](./skills/agently-mail/SKILL.md) | 基于腾讯公开 Agently Mail CLI 文档的适配笔记：安装、OAuth、读信、确认后发信 |

每条技能都是一份给助手读的操作说明（`SKILL.md`），不是可执行二进制。你可以把同类文件放进自己的助手技能目录，按自己的环境改工具名。

## 刻意没有收录的内容

下列主题在作者私有工作区里有对应技能，但属于 **业务内部 / 个人基础设施**，本公开快照只记名称级说明，不附正文：

- 销售订单登记与完成核验
- 客户签回件归档与核验
- 销售合同与开票
- 协作表格上的销售台账操作（业务内部）
- 档案路径备份与整洁
- 产品 / 样品标签打印
- 顾问通道与费用路由
- 跨设备文件拷贝审批、个人待办同步清单

也就是说：这里展示的是 **通用的「把助手用好」方法**，不是「如何跑通某家公司的内部业务流程」。

## 怎么自己试用（概念）

1. 复制某个 `skills/*/SKILL.md` 到你使用的助手技能目录。
2. 按你环境里的真实工具名改调用方式（本快照里的工具名面向 Grok Bot 一类环境）。
3. 点名技能或触发其 description 里写明的场景；需要确认的步骤不要跳过。

## English (short)

Public snapshot of selected **Grok / Grok Bot** custom skills by **sovpath** ([@JohnnyLBen](https://x.com/JohnnyLBen)).  
Shows how a non–full-time programmer builds reusable agent workflows with AI (vibe coding + playbooks).  

Included: request reframing, deep task diagnosis, blocked-task recovery, X-post reading in Chinese, and adapted notes for Tencent’s public Agently Mail CLI.  

**Not** included: customer data, contracts/orders, credentials, billing, private paths, or internal business SOPs. MIT licensed. This is a portfolio sample, not a sales kit and not a claim of open-source maintainer status.

## Snapshot note

Draft prepared as a tidy public-repo layout. Create an empty public GitHub repository yourself, then copy these files in (or push from a local clone). Do not commit secrets, `.env`, customer files, or anything listed under “刻意没有收录的内容.”
