# DeepSeek Harness 适配

## 放置与调用

将整个 `research-quality-loop` 文件夹复制到以下其中一个位置，保持 `SKILL.md` 在该目录的第一层：

- 项目：`<project>/.dsh/skills/research-quality-loop/`
- 用户：`$DSH_HOME/skills/research-quality-loop/`，未设置时为 `~/.dsh/skills/research-quality-loop/`

通过 Harness 的技能目录选择它，或在请求中明确写：“使用 research-quality-loop，先与我讨论并确认这次任务的评分标准，再用独立评审迭代。”模型加载器通常为 `skill({name: "research-quality-loop"})`；以当前工具描述和 schema 为准，不编造命令。

## 独立评审工具

在可用工具和当前帮助中核实：已启用技能加载器，以及使用 fresh spawn 语义的独立子代理。默认工具通常为 `subagent`，可能被配置为其他名称；它须对应不继承父对话的 spawn 后端。带父对话历史的 fork 不满足本技能的独立评审交接。

以实际 schema 传入 [reviewer.md](reviewer.md) 所要求的完整任务包。首次返回通常只是已启动通知，不能据此读出分数；按当前 Harness 的异步完成通知机制接收实际结果。在仅等待子代理时遵循运行时指引，允许交还执行并在完成通知后续行，不忙轮询、不把等待当作交付完成。

每次评审只派一个子代理，评审者不再派生子代理。缺能力、工具拒绝或容量耗尽时如实记录；在剩余预算内处理可恢复问题，否则报告阻碍。不能悄悄更换成作者自评。

模型选择沿用用户/宿主设置；只有当前工具支持且用户授权时才传 provider/model/reasoning 字段，不硬编码模型名。评审需要的读取、查证和运行工具也须实际可用。

## Superpowers 结合方式

从当前技能目录发现可用名称，不假定 Harness 认识 Codex 的插件前缀或本机缓存路径。可用时：

- `brainstorming`：在需求讨论中协商评分约定，遵循其适用审批要求；既有批准不重复索取。
- `writing-plans`、测试或调试技能：用于实际需要计划、实现和验证的生信任务。
- `verification-before-completion`：交付前检查实际证据。

未安装 Superpowers 时说明“采用本技能内置协商/验证流程”，继续执行自包含核心；不宣称已调用不存在的技能，不自动安装或复制第三方技能包。

## 运行边界

这是指令式 skill，不是 Harness 插件或守护程序。它指导当前及可恢复会话中的循环，不保证进程中断后自动重启，也不在程序层强制每次模型调用的花费和轮数。需要硬预算/不可绕过的退出条件时，应另行实现运行时控制器。

恢复任务时先读取已保存约定、成果版本和累计评审次数，继续同一预算；缺失记录先核实，不能擅自从第 1 轮重来。所有相对路径均相对于本 skill 文件夹或明确给出的任务目录。

官方格式和接口核验依据（2026-12-07；实际安装版本可能不同）：

- [技能格式与发现位置](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/skill/skill-filesystem/README.md)
- [技能加载机制](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md)
- [子代理工具与异步结果](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/subagent/tool-subagent/README.md)
