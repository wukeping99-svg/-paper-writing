---
description: 启动Deep Research模块，进行深度文献研究
argument-hint: 研究主题、关键词、选择研究模式（全模式/快速模式/PRISMA/苏格拉底/事实核查/文献综述/同行评审）
allowed-tools: ["Read", "Write", "Grep", "Glob", "Bash", "Skill", "Agent"]
---

# Deep Research Command

启动深度文献研究模块。

## 使用方法

```bash
/deep-research [研究主题] --mode [模式]
```

## 7种模式

| 模式 | 说明 |
|------|------|
| full | 全模式：全面系统检索 |
| quick | 快速模式：快速定位 |
| prisma | PRISMA系统综述 |
| socratic | 苏格拉底引导式 |
| fact-check | 事实核查 |
| literature-review | 文献综述写作 |
| peer-review | 同行评审综述 |

## 输出

- 文献清单
- 质量评估
- 综述报告

请指定研究主题和模式。