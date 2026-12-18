# 让 AI 智能体参与服务器运维

[**打开《服务器运维通用提示词》**](服务器运维通用提示词.md) · [下载纯文本](https://raw.githubusercontent.com/Fanfei-AI/Prompts_ServerOpsWithAIAgents/main/服务器运维通用提示词.md)

这是一份给 Codex、Claude Code 等智能体使用的中文运维提示词。把工作中反复遇到的问题整理成一条条规则，方便在不同机器、不同项目和新的对话中继续使用。

## 怎么用

只需保存一份 [服务器运维通用提示词.md](服务器运维通用提示词.md)。把它交给智能体，说明目标和本次允许的操作。也可以单独复制“提示词正文”。需要强调某一条时，直接说章节名和条目编号即可。

**例行巡检**

> 请阅读《服务器运维通用提示词.md》。按私有清单检查本次授权的服务器，重点看最近一天的异常登录、磁盘和网站入口。只读，先告诉我是否影响使用，未核实的部分单列。

**安排维护**

> 请按提示词准备应用节点的重启方案。把当前进程与自启配置对照，找出重启后需要手动恢复的任务。先给我恢复顺序和停止条件，暂不执行。

**排查一个具体故障**

> 应用能正常浏览，但上传失败。请按提示词检查实际写入身份、临时目录和容量限制。只做小范围只读检查，不清理文件，也不改配额。

## 怎么积累新经验

- 先想下一次遇到同样的现象，智能体应该多查什么、少做什么，或者在什么条件下停下来。
- 现有规则缺少条件，直接补那一条。出现独立的新判断，再追加到对应章末。各章单独编号，无须调整其他章节。
- 一条规则尽量只处理一个判断。保留必要的技术名词和验证方法，故障时间线与真实机器参数留在私有档案里。
- 例如，发现某个定时器显示成功却没有换证，可以补一条“查看最近一次任务实际处理了哪些证书，区分尚未到期和已经换证”。

文中的 systemd、Ubuntu、阿里云等示例都有适用条件。请依据机器的实际系统、版本和服务配置判断。提示词本身不会连接服务器、限制工具权限或持续监控。建议从只读身份开始。真实资产清单、凭据和执行结果请保存在公开仓库之外。

## 技术资料

[Ubuntu OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) · [Ubuntu 服务自动重启](https://discourse.ubuntu.com/t/needrestart-changes-in-ubuntu-24-04-service-restarts/44671) · [云安全中心客户端排查](https://help.aliyun.com/zh/security-center/use-the-agent-troubleshooting-feature) · [证书验证方式](https://letsencrypt.org/docs/challenge-types/) · [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html) · [ECS 实例角色](https://help.aliyun.com/zh/ecs/user-guide/attach-an-instance-ram-role-to-an-ecs-instance) · [OSS 资源包](https://help.aliyun.com/zh/oss/resource-plan-overview)

## 版本记录

**[v1.0.0](https://github.com/Fanfei-AI/Prompts_ServerOpsWithAIAgents/tree/v1.0.0) · 2026-12-18**　首次正式发布。十二章共 196 条规则，涵盖选购与初始化、成员权限、网络与部署、证书与存储、巡检、故障恢复和长期交接。各章独立编号，可按任务选用。

采用 [MIT License](LICENSE)，欢迎使用、修改和分享。提交建议时请用模拟场景描述问题，避免公开真实配置和日志。
