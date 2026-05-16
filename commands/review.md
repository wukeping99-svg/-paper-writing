---
description: 启动Academic Paper Reviewer模块，进行多视角论文审稿
argument-hint: 论文文件路径，选择审稿视角（格式/创新点/逻辑/假设/实证/结论/Devil's Advocate）
allowed-tools: ["Read", "Write", "Grep", "Glob", "Bash", "Skill", "Agent"]
---

# Academic Paper Reviewer Command

启动论文审稿模块，提供7视角评审。

## 7视角审稿

| 视角 | 说明 |
|------|------|
| format | 写作格式 |
| innovation | 写作创新点 |
| logic | 逻辑推理 |
| hypothesis | 研究假设可信性 |
| empirical | 实证设计 |
| conclusion | 研究结论 |
| devils-advocate | Devil's Advocate（唱反调） |

## 使用方法

```bash
/review [论文路径] --perspective [视角]
```

## Devil's Advocate

专门识别：
- 替代解释
- 策略漏洞
- 数据局限性
- 结论过度外推

## 输出

**0-100质量评分** + 详细问题清单