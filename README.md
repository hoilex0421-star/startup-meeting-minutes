# startup-meeting-minutes

把与具身 / AI 初创公司或高校专家的交流转写、会后速记，整理成结论前置、可上报可转发的会议纪要，并可生成 Outlook 可直接发送的邮件版。

## 能做什么

- 读完整份转写，按固定结构输出：密级行、会议信息、交流关键信息（目标 / 核心结论 / 合作方案）、分主题交流纪要、下一步计划。
- 负载相关参数（模型规模、训练、推理、时延）集中成一张表。
- 正文只记对方事实与观点，判断只放在核心结论里。
- 列出转写中无法确认的人名、公司名和冲突数字，供人工核实。
- 需要发邮件时，生成 `.eml` 草稿（双击在 Outlook 中打开）和可复制粘贴的 HTML 正文。

## 安装

Claude Code：

```bash
git clone https://github.com/hoilex0421-star/startup-meeting-minutes ~/.claude/skills/startup-meeting-minutes
```

Codex：

```bash
git clone https://github.com/hoilex0421-star/startup-meeting-minutes ~/.codex/skills/startup-meeting-minutes
```

安装后重启或新开会话，技能即可被发现。

## 使用

```text
/startup-meeting-minutes 把附件里的交流转写整理成会议纪要
```

上传会议转写（txt / docx）或速记即可；需要邮件版时说明“发邮件 / Outlook”。

## 目录

```text
startup-meeting-minutes/
├── SKILL.md        # 技能说明与写作规则
├── agents/
│   └── openai.yaml # Codex 界面元数据
└── README.md
```
