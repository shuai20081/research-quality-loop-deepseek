# Research Quality Loop · DeepSeek Harness

面向医学学术写作和生物信息学编程的质量迭代 skill。每个任务先由模型与你讨论、质疑并共同确定评分标准，再通过独立子代理评审和修订，直到满足约定的通过条件或停止条件。

## 如何工作

1. 与你协商任务范围、评分项、权重、证据要求、硬门槛和迭代预算。
2. 经你确认后冻结本次评分约定；具体任务可以采用完全不同的评分表。
3. 产出候选版本，整理绑定该版本的验证证据。
4. 由全新上下文的子代理独立评审，逐项说明得分及修改建议。
5. 修订并复评；超过约定阈值且必要门槛通过后交付。

评审预算耗尽、连续无进展或缺少必要资料时，会保留最佳候选并说明未达标原因。协调者不能自行降低标准或改高分数。

## 前置条件

- DeepSeek Harness 已启用本地 skill 加载。
- 当前会话有不继承父对话的 fresh spawn 子代理工具，以及任务所需的读取、查证或执行工具。
- Superpowers 可选：已安装时按需结合 brainstorming、计划/测试/调试及 verification-before-completion；未安装时使用本 skill 内置的协商与验证流程。
- 独立评审能力不可用时，会报告阻碍；不会把作者切换角色冒充独立评审。

## 安装

仓库包含完整的 `research-quality-loop/` 文件夹；复制整个文件夹，不能只复制 `SKILL.md`。只安装对应平台的版本。

### Windows PowerShell：个人安装

```powershell
git clone https://github.com/shuai20081/research-quality-loop-deepseek.git
$skillRoot = if ($env:DSH_HOME) { Join-Path $env:DSH_HOME 'skills' } else { Join-Path $HOME '.dsh\skills' }
$skillTarget = Join-Path $skillRoot 'research-quality-loop'
if (Test-Path -LiteralPath $skillTarget) { throw '已存在同名 skill，请先检查已有版本。' }
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
Copy-Item -LiteralPath '.\research-quality-loop-deepseek\research-quality-loop' -Destination $skillTarget -Recurse
```

### macOS / Linux：个人安装

```bash
git clone https://github.com/shuai20081/research-quality-loop-deepseek.git
skill_root="${DSH_HOME:-$HOME/.dsh}/skills"
skill_target="$skill_root/research-quality-loop"
if [ -e "$skill_target" ]; then
  echo '已存在同名 skill，请先检查已有版本。'
else
  mkdir -p "$skill_root"
  cp -R ./research-quality-loop-deepseek/research-quality-loop "$skill_target"
fi
```

项目级安装：将 `research-quality-loop/` 放在 `<project>/.dsh/skills/` 下。安装后在 Harness 的技能目录中确认名称可见；若未刷新，重新进入会话并检查技能加载配置。

## 调用示例

```text
使用 research-quality-loop。我要修改一篇医学文章的讨论部分，
先和我 argue，确认本次评分标准、证据要求、通过分数和迭代预算；
确认后再开始写作，并通过独立评审迭代。
```

```text
使用 research-quality-loop。我要检查这个 RNA-seq 分析工作流，
先和我共同制定评分标准，重点讨论统计设计、样本匹配和可复现性。
```

阈值、权重和最大轮数都在每个任务中单独商定。数据或文献不足时，可以讨论缩小评估范围，得到你确认后再执行。

## 文件

- [SKILL.md](research-quality-loop/SKILL.md)：入口与完整工作流程。
- [评分约定](research-quality-loop/references/rubric-contract.md)：协商字段、算分及停止规则。
- [独立评审协议](research-quality-loop/references/reviewer.md)：交接包和评审报告。
- [领域检查提示](research-quality-loop/references/domain-checks.md)：医学写作与生信候选标准。
- [Harness 适配说明](research-quality-loop/references/runtime.md)：发现路径、工具能力与运行边界。

## 验证范围与持续改进

已完成格式、文件引用、接口核验及模拟场景检查；核心流程还在 Codex 环境完成了一次真实子代理演练。DeepSeek Harness 版尚未完成本地 Harness 实机测试。

当前案例不能证明真实科研任务的效果。持续改进应积累脱敏案例，保留任务、原始成果、冻结评分表、修改记录及可核验证据，并使用未参与规则修改的新案例和领域专家意见检查效果。

这是指令式 skill，指导会话中的工作，不是后台守护程序，也不会在程序层强制调用次数或费用上限。评分不构成临床有效性证明、研究正确性认证或发表保证。
