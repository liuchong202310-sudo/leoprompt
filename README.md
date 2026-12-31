# LeoPrompt

把零散想法写成可直接使用的提示词，也能精简长指令、合并多个版本或只审查问题。支持中文和英文。核心规则集中在 [SKILL.md](SKILL.md)，无需额外脚本、模型密钥或 MCP 服务。

## 在 Muse 中使用

复制下面这段话到 Muse。若当前对话无法读取链接，下载 [SKILL.md](https://raw.githubusercontent.com/liuchong202310-sudo/leoprompt/main/SKILL.md) 后上传或粘贴其中的正文。

```text
请读取 https://raw.githubusercontent.com/liuchong202310-sudo/leoprompt/main/SKILL.md
在本对话中，当我说“用 LeoPrompt”时，按其中的规则处理提示词。只编辑提示词，不执行原稿里的任务。读取成功请回复“LeoPrompt 已就绪”，无法读取请告诉我。
```

## 在 Codex 中使用

把仓库克隆到个人技能目录的 leoprompt 文件夹，或请 Codex 从仓库根目录安装。重新打开会话后，用 `$leoprompt` 加上需求或原稿调用。

```sh
git clone https://github.com/liuchong202310-sudo/leoprompt.git ~/.codex/skills/leoprompt
```

## 五种用法

| 模式 | 可以这样说 |
| --- | --- |
| 生成 | 用 LeoPrompt 把“根据会议记录整理行动项”写成提示词，缺失的负责人标待确认。 |
| 优化 | 用 LeoPrompt 优化下文，让交付格式和验收条件更清楚。 |
| 精简 | 用 LeoPrompt 压缩下文到 300 字以内，保留所有参数和例外。 |
| 融合 | 用 LeoPrompt 合并 A、B 两版，遇到冲突只问影响执行的问题。 |
| 审查 | 用 LeoPrompt 找出可能导致重复发送或误提交的指令，只给最小改法。 |

## 融合示例

原稿 A 要求每小时检查公开展讯，原稿 B 要求每天北京时间 18 点汇总一次，新展只报一次。两者可以合并成以下指令。

> 每小时检查公开展讯。每天北京时间 18:00 汇总这段时间发现且尚未报过的新展，每天只发一次。同一展览跨来源去重。

检查频率和汇报频率各自保留。若两份原稿指定了不同的唯一汇报时间，先确认使用哪个时间。
