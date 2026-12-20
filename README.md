# Context Cleaner

A Codex skill that revises stale assumptions after corrections and summarizes long tasks for handoff. It never deletes your chat history.

用户纠正一项需求后，Context Cleaner 会重新检查依赖这项需求的计划和结论，保留其他有效约束。适用于代码开发、论文修改和多轮研究。

## 安装

在 Codex 中发送以下请求：

> 请从 https://github.com/frank12133/context-cleaner 安装用户级技能。检查 SKILL.md，保留现有配置，若有同名版本请先比较差异。安装后验证新会话能发现该技能。

也可以在终端执行以下命令。若目录已存在，请先核对版本。

```sh
git clone https://github.com/frank12133/context-cleaner.git "$HOME/.agents/skills/context-cleaner"
```

## 使用

| 输入 | 结果 |
| --- | --- |
| /clean | 列出当前目标、约束和下一步 |
| /deepclean | 检查过时假设及其影响 |
| /checkpoint | 生成可复制到新对话的交接摘要 |
| /restore | 结合提供的摘要与后续纠正继续任务 |

这些是技能识别的文本提示。若客户端拦截斜杠命令，可直接说「用 context-cleaner 生成交接摘要」。

## 验证示例

先说「按月统计销售额，导出 CSV」，再说「改成按周统计，生成交接摘要」。摘要应保留 CSV，采用按周统计，不再把月度汇总列为待办。

## 边界

核心文件为 SKILL.md，无后台进程。自动调用取决于客户端。仅在能获取上下文占用时使用 60% 和 80% 阈值。技能不会删除消息或直接释放上下文。需要减少输入时，可将交接摘要粘贴到新对话。
