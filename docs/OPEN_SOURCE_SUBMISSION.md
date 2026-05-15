# 开源提交说明文档

## 1. 项目定位

项目名建议: `codex-workflow-guardrails`

这是一个给 Codex 用的 workflow skill，核心价值不是“帮用户生成某种业务产物”，而是把一套高频、有效、低噪音的 agent 工作纪律固化下来，让 Codex 在长任务中:

- 更简洁
- 更克制
- 更可控
- 更少上下文污染
- 更少盲 patch

## 2. 本次开源提交包含什么

本次提交包含一个完整、可分发、可安装的 skill 包，以及最小但完整的开源仓库元数据。

交付内容:

- `codex-workflow-guardrails/SKILL.md`
  这是一份中文生产版 skill 主说明，定义了这套方法的触发条件、执行顺序、debug 纪律、agent 协同方式和完成标准。

- `codex-workflow-guardrails/references/prompt-snippets.md`
  提供多种可直接复用的 prompt 版本，包括极简版、Chat 版、Codex 版、Chat + Codex 分工版、Agent 协调追加版和模型选择说明。

- `codex-workflow-guardrails/agents/openai.yaml`
  提供技能列表和默认提示所需的 UI 元数据。为兼容部分 Windows 编码路径，展示元数据使用 ASCII 文本。

- `README.md`
  对外说明项目价值、安装方式、适用人群、结构和兼容性注意事项。

- `LICENSE`
  采用 MIT 协议，降低复用门槛。

- `.gitignore`
  保持仓库清洁，避免无关文件进入版本控制。

## 3. 这次提交解决的问题

这个项目试图解决的不是“模型能力不够”，而是“模型工作方式失控”。

常见坏味道包括:

- 回答越来越长，真正结论被埋掉
- 改动范围不断外溢，开始顺手 cleanup、顺手重构、顺手格式化
- 同一个问题 patch 好几轮，却没有新的证据
- 任务一复杂就无限膨胀上下文
- 开多个 agent 后主线程失控，最后汇总质量下降

这份 skill 的目标，就是把这些坏味道压回去。

## 4. 核心设计原则

### 4.1 少废话

只保留这些信息:

- 当前判断
- 核心证据
- 主要风险
- 下一步动作

不鼓励长篇 narration，不鼓励把结论埋进大段分析。

### 4.2 少乱改

每一行改动都应满足二选一:

- 直接服务当前请求
- 直接服务必要验证

除此之外的改动，都应被视为高风险噪音。

### 4.3 少污染上下文

上下文是稀缺资源。这个 skill 倡导:

- 简单问题直接答
- 普通任务用短 task list
- 复杂任务再展开
- 能局部验证就先局部验证

### 4.4 先查再改

写任何东西前，先检查:

- 当前 branch
- staged changes
- untracked files
- 相关代码和调用链

### 4.5 根因优先

如果同一问题连续几次还没解决，就别再补丁叠补丁，而是回到:

- 输入是否正确
- 假设是否成立
- 调用链是否判断错
- 真正的故障面是不是更上游

## 5. 为什么用中文生产稿

这个 skill 的目标用户和原始方法论都明显偏中文工作流，因此主 skill 文本使用中文会更贴近真实语境，也更像“能直接拿来管模型”的工作说明。

同时，为了降低 Windows 编码路径里的乱码风险，`agents/openai.yaml` 仍然保留 ASCII UI 元数据。这样兼顾可读性和可安装性。

## 6. 安装与验证

### 安装方式

把 `codex-workflow-guardrails` 整个目录复制到:

- Windows: `C:\Users\<YourName>\.codex\skills\`
- Unix-like: `~/.codex/skills/`

安装后重启 Codex。

### 验证方式

在部分 Windows 环境中，建议使用 UTF-8 模式运行校验脚本:

```powershell
python -X utf8 path\to\quick_validate.py path\to\codex-workflow-guardrails
```

## 7. 仓库发布建议

### 仓库名

`codex-workflow-guardrails`

### 仓库描述

`A Chinese-first Codex skill for cleaner execution, root-cause debugging, and lower-context workflow control.`

### Topics

- codex
- skill
- agent
- workflow
- prompt-engineering
- debugging
- ai-agents
- open-source

## 8. 建议的首次提交信息

### Commit Title

```text
Open source the Codex workflow guardrails skill
```

### Commit Body

```text
- add the Chinese-first Codex workflow guardrails skill
- add reusable prompt snippets for Chat, Codex, and agent coordination
- add README, MIT license, and open-source submission docs
- package the project as a standalone installable skill repository
```

## 9. 建议的 GitHub 发布说明

可以直接作为首次发布说明或仓库置顶介绍使用:

```text
Codex Workflow Guardrails is a Chinese-first workflow skill for making Codex less noisy, less patch-happy, and more controllable in long tasks.

It focuses on five things:
1. inspect before editing
2. keep changes request-traceable
3. debug from root cause
4. keep the worktree clean
5. coordinate agents without losing control

This repo includes the installable skill, reusable prompt snippets, and the minimal open-source packaging needed to publish and reuse it.
```

## 10. 当前状态

当前仓库内容已经具备开源发布条件:

- skill 主体完整
- prompt 参考完整
- README 完整
- MIT 许可证已补齐
- 安装说明完整
- 开源提交说明完整

剩余可能的唯一阻塞项，是 GitHub 认证和远程仓库创建。
