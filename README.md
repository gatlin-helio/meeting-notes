# meeting-notes

Claude Code skill：读取会议录音链接或逐字稿，自动识别会议类型，输出结构化笔记。

## 在 Helio 安装

本仓库根目录的 `SKILL.md` 已是 Helio 技能格式（YAML frontmatter: name + description）。在 Helio 里直接粘贴本仓库链接即可安装：

```
https://github.com/YoriHan/meeting-notes
```

安装后用自然语言触发（不是 `/命令`），例如「整理这个会议纪要 <链接>」「整理访谈 <逐字稿>」。

---

## 功能

**团队会议** → 主题分区摘要 + 人员 Todo + 待决策事项

**用户访谈** → 结构化访谈纲要 + 研发速查（Bug 表 / 认知偏差 / 功能需求优先级）

支持：飞书妙记、腾讯会议、直接粘贴逐字稿

## 安装

```bash
curl -o ~/.claude/commands/meeting-notes.md \
  https://raw.githubusercontent.com/YoriHan/meeting-notes/main/meeting-notes.md
```

安装后在 Claude Code 中输入 `/meeting-notes <会议链接或逐字稿>` 即可。

## 前置依赖

| 功能 | 依赖 |
|------|------|
| 飞书妙记 | `lark-cli` + 飞书授权 |
| 腾讯会议 | gstack browse，或直接粘贴逐字稿 |
| GitHub 上传访谈纲要 | `gh` + GitHub 授权（`gh auth login`） |

## 使用示例

```
/meeting-notes https://bytedance.feishu.cn/minutes/xxx
/meeting-notes https://meeting.tencent.com/xxx
/meeting-notes [直接粘贴逐字稿文本]
```

首次使用用户访谈模式时，会询问产品名和 GitHub 上传路径，之后自动记住。
