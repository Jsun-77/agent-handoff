# agent-handoff

一个用于跨对话交接的 Codex Skill。把当前项目和工作进度整理成一份 Markdown，让新对话能读懂项目、找到资料并接着推进。

交接文档从项目用途、核心流程和阶段目标写起，再说明本次任务的进度、卡点和接手第一步。文档会保留仍然有效的决策和约束，并标明关键成果的验证范围。适用于代码项目、调研和文档工作。

## 安装到 Codex

使用 Node.js 22.20 或更新版本，在终端运行以下命令。

```powershell
npx skills add Jsun-77/agent-handoff --skill agent-handoff -a codex -g -y
```

命令会把 Skill 安装到 Codex 的个人目录，可在各个项目里使用。[Skills CLI 安装文档](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

安装后可在 Codex 桌面端的 **Skills** 中查看 `agent-handoff`。如果列表还没刷新，重启 Codex。[Codex Skill 文档](https://learn.chatgpt.com/docs/build-skills)

## 使用

在准备结束的对话里发送这句话，也可以补充下个对话的工作重点和保存位置。

```text
用 $agent-handoff 为当前项目生成交接文档，重点写清现在的卡点和接手第一步。
```

Codex 生成 Markdown 并返回文件链接。把文档交给新对话，再告诉它本轮要继续哪项工作。

```text
请读附件中的交接文档，先了解项目和当前状态，再从接手第一步继续。
```

## 文件结构

```text
agent-handoff/
├── SKILL.md
├── references/
│   └── handoff-template.md
└── README.md
```
