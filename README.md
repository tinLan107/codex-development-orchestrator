# Codex 开发总控

**Codex Development Orchestrator** is a community skill for clarifying software requirements, designing failure recovery, and shipping small changes with verifiable tests.

用这个 Skill 带 Codex 从一句需求走到一次可验证的交付。先查项目现状，问清会改变方案的问题，把异常、权限和验收条件写进设计，再分步开发和验证。

适合新应用、跨模块功能、外部服务集成、浏览器自动化，以及反复出现的线上问题。小改动可以直接交给 Codex 处理。

## 安装

先阅读 [SKILL.md](SKILL.md) 和按需加载的 [参考文件](references/)。确认适合自己的项目后，使用 Git 安装到个人的 Codex 技能目录。以下命令适用于 PowerShell、Bash 和 Zsh。

```sh
git clone https://github.com/tinLan107/codex-development-orchestrator.git "$HOME/.agents/skills/codex-development-orchestrator"
```

如果已有同名目录，请先检查本地版本，保留自己的改动。安装后可在 Codex 中输入 `$codex-development-orchestrator`。如果未显示，重启 Codex 后再试。更多安装位置见 [Codex Skills 官方文档](https://developers.openai.com/codex/skills/)。

## 试一次需求访谈

```text
$codex-development-orchestrator
我想给团队做一个共享文件导入工具。多个人可能同时导入同一批文件，
网络也会中断。先读现有项目，找出需要我决定的问题。
这轮只交付场景表和验收标准，先不写代码。
```

例如，针对“用户看到超时后重新提交”，可以在开发前把不同情况拆开。

| 已知情况 | 需要确认的行为 | 验收依据示例 |
| --- | --- | --- |
| 服务端已提交，客户端没收到结果 | 重试时怎样识别上一次请求 | 返回原批次结果，记录数量没有增加 |
| 部分文件成功，剩余文件失败 | 允许只重试失败项，还是整批回滚 | 逐项状态、汇总数量和实际保存结果一致 |
| 两个人同时提交同名文件 | 如何判断是否同一份，谁能覆盖 | 两次提交的归属、冲突提示和最终版本可追溯 |

表中的行为是供讨论的样例。最终约定由项目的业务规则决定。

## 工作流

| 阶段 | 主要产出 | 参考 |
| --- | --- | --- |
| 需求发现 | 项目目标、已有约束、关键问题与验收条件 | [访谈提纲](references/intake.md) |
| 设计 | 场景、权限、技术边界与故障恢复 | [设计参考](references/technology-baseline.md) · [账号隔离](references/account-safety.md) |
| 分步开发 | 先完成一条可用流程，记录实现与独立评审的证据 | [角色分工](references/agent-roles.md) · [工具选择](references/skill-router.md) |
| 验证与上线 | 回归用例、未验证项、监控与回滚方案 | [验收条件](references/quality-gates.md) · [记录格式](references/output-schemas.md) |

## 使用边界

- 仓库包含 Skill 指令、界面配置和参考文件。文中提及的其他技能、插件与外部服务需按项目需要另行配置。
- 角色可以由独立代理承担，也可在同一会话里分阶段执行。是否能运行测试、访问外部系统或执行部署，取决于当前环境和授权。
- 安装不会授予任何账号权限。使用真实系统前先做只读验证，高风险操作需要人工确认。只有实际运行过的检查才能记为通过。
