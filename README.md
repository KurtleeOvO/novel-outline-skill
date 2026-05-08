# Novel Outline Skill

Claude Skill: 将已完成的小说/故事生成结构化大纲总结。

## 功能

输入一篇已完成的小说或故事（文本或文件路径），自动生成包含以下三部分的大纲：

1. **故事大纲** — 按章节/幕划分，列出核心事件、冲突转折、情节推进
2. **人物图谱** — 主要/次要角色表、角色关系、成长线
3. **主题分析** — 核心主题、象征隐喻、写作手法

## 安装

将整个 `novel-outline` 目录复制到 `~/.claude/skills/` 下：

```bash
git clone https://github.com/KurtleeOvO/novel-outline-skill.git ~/.claude/skills/novel-outline
```

## 使用

在 Claude Code 中直接说：

- "帮我生成小说大纲"
- "总结一下这个故事"
- "分析这个小说的结构"

或者使用斜杠命令：

```
/novel-outline
```

然后提供小说文本或文件路径即可。

## 自适应输出

根据文本长度自动调整详细程度：

| 长度 | 策略 |
|------|------|
| 短篇（<1万字） | 精简输出，重点在结构和主题 |
| 中篇（1-10万字） | 标准输出 |
| 长篇（>10万字） | 按卷/部划分，每部分独立总结 |

## 目录结构

```
novel-outline/
├── SKILL.md                    # Skill 定义（触发条件、流程、原则）
├── README.md                   # 本文件
└── references/
    └── output-format.md        # 输出格式模板
```

## License

MIT
