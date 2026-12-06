# 人像场景导演

`portrait-prompt-director` 是一个 Codex Skill，帮助你把一句模糊的画面想法写成人像提示词。也可以用来拆解参考图、把服装或动作迁移到新场景，以及找出成图跑偏的原因。

## 使用

将整个项目文件夹放入 Codex 用户技能目录（通常为 `~/.codex/skills/portrait-prompt-director/`），或放入项目的 `.agents/skills/portrait-prompt-director/`。保留文件夹结构。

在 Codex 中可以这样调用：

> 用 $portrait-prompt-director，把「她下班后在便利店门口等人」想成三个拍法，再写出我选的那一版。

> 用 $portrait-prompt-director，看参考图，我想保留人物和动作，只换场景和机位。

> 用 $portrait-prompt-director，分析这张失败成图为什么看不出来她在照镜子，只改相关提示词。

## 项目内容

- [SKILL.md](SKILL.md) 提供判断顺序与交付规则。
- [场景与镜头示例](references/scene-design.md) 解释怎么从概念写到画面。
- [成图诊断](references/diagnosis.md) 用常见失误说明如何局部修订。

方法来自花花的人像提示词创作实践。这里收录的是独立编写的方法与示例。
