---
description: 启动Academic Paper模块，撰写完整标准框架论文
argument-hint: 研究主题、核心变量、研究方法，选择写作模块
allowed-tools: ["Read", "Write", "Grep", "Glob", "Bash", "Skill", "Agent"]
---

# Academic Paper Command

启动学术论文写作模块，采用完整标准框架。

## 完整标准框架（8模块）

1. 摘要 & 关键词
2. 引言（四段式）
3. 文献综述（分维度）
4. 理论机制与研究假设
5. 研究设计
6. 实证结果（描述性+基准+稳健性+异质性拓展）
7. 结论与政策建议
8. 参考文献+附录

## 使用方法

```bash
/academic-paper [研究主题] --module [模块名]
```

## 模块选择

- abstract: 摘要关键词
- introduction: 引言
- literature_review: 文献综述
- theory: 理论机制与假设
- design: 研究设计
- empirical: 实证结果
- conclusion: 结论与政策建议
- references: 参考文献

## 输出

完整标准框架论文稿件