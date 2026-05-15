# Codex Workflow Guardrails

中文开源 skill。目标很简单: 让 Codex 在长任务里少废话、少乱改、少污染上下文，先查再改，按根因 debug，必要时再协调 agents。

## 这是什么

这是一个面向 Codex 的 workflow skill，不是业务功能 skill。

它不负责“帮你生成某类结果”，而是负责约束 Codex 的工作方式:

- 简单问题直接答
- 复杂任务先列 task list 再执行
- 写任何东西前先看 branch 和 worktree
- 只做和请求直接相关的改动
- debug 时先找根因，不盲 patch
- 保持仓库干净，不制造垃圾
- 需要并行时再派 sub-agent，主线程负责控场

## 适合谁

适合这些场景:

- 你觉得 Codex 回答越来越啰嗦
- 你觉得 Codex 越改越散，patch 停不下来
- 你想把 Chat 和 Codex 分工得更清楚
- 你需要一套能长期复用的 agent 工作纪律
- 你想把“少废话、少乱改、少污染上下文”的方法固定成 skill

## 仓库结构

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── docs
│   └── OPEN_SOURCE_SUBMISSION.md
└── codex-workflow-guardrails
    ├── SKILL.md
    ├── agents
    │   └── openai.yaml
    └── references
        └── prompt-snippets.md
```

## 安装

把 `codex-workflow-guardrails` 整个目录复制到你的 Codex skills 目录:

- Windows: `C:\Users\<YourName>\.codex\skills\`
- Unix-like: `~/.codex/skills/`

复制后重启 Codex。

## 使用

当你想约束 Codex 的工作方式时，让它使用这个 skill，或者直接复用 `references/prompt-snippets.md` 里的提示词。

推荐触发语:

- “别乱改，先查再改”
- “让 Codex 简洁一点”
- “帮我管住 agent workflow”
- “给我一套 Chat + Codex 的分工规则”
- “把这套方法应用到当前任务”

## 设计原则

- 少废话: 输出只保留决策、验证、风险、下一步
- 少乱改: 每一行修改都能追溯到请求或验证
- 少污染: 不往 repo 里留无用文件、无用 patch、无用格式化
- 先查再改: 先看现场，再动手
- 根因优先: 同一问题连续几次不过，就停止堆 patch

## 兼容性说明

- skill 正文是中文生产稿，适合中文工作流
- `agents/openai.yaml` 使用 ASCII UI 元数据，以降低 Windows 编码路径下的乱码风险
- 在部分 Windows 环境里，校验脚本需要用 `python -X utf8` 运行

## License

MIT
