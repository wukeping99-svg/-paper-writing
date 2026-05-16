---
name: Academic Paper Module
description: This skill should be used when the user needs to write or draft an academic paper in economics, finance, or accounting. Provides complete standard framework with 8 modules including abstract, introduction, literature review, theoretical mechanism, research design, empirical results, conclusion, and references.
version: 0.1.0
---

# Academic Paper Module

提供经济金融会计类学术论文写作能力，采用完整标准框架。

## 1种写作模式：完整标准框架（8模块）

| 模块 | 内容要求 |
|------|---------|
| 1. 摘要 & 关键词 | 一段式，浓缩五要素（研究背景+问题+方法+结论+创新），无背景废话、无引用、无图表 |
| 2. 引言 | 四段式：现实/政策背景→文献简评→问题与意义→内容结构 |
| 3. 文献综述 | 分维度梳理，按主题分块，归纳共识/分歧/局限 |
| 4. 理论机制与假设 | 经典理论+作用机制+主/调节/中介假设 |
| 5. 研究设计 | 样本+变量定义+模型设定 |
| 6. 实证结果 | 描述性+基准+稳健性+异质性拓展 |
| 7. 结论与政策建议 | 结论逐条+政策启示+局限与展望 |
| 8. 参考文献+附录 | GB/T 7714格式，附录放公式/变量表 |

## 12个代理

1. ap_full_draft_agent - 全文起草代理
2. ap_abstract_keywords_agent - 摘要关键词代理
3. ap_introduction_agent - 引言代理
4. ap_literature_review_agent - 文献综述代理
5. ap_theory_hypothesis_agent - 理论机制与假设代理
6. ap_research_design_agent - 研究设计代理
7. ap_empirical_results_agent - 实证结果代理
8. ap_conclusion_agent - 结论与政策建议代理
9. ap_references_agent - 参考文献代理
10. ap_revision_agent - 修改辅导代理
11. ap_ai_disclosure_agent - AI披露声明代理
12. ap_figure_verify_agent - 图表核实代理

## 核心要求

- 摘要：一段式，五要素齐全，无废话
- 引言：讲清为什么要写这篇文章，补足前人短板
- 文献综述：拒绝流水账，分维度归纳
- 假设：主假设+调节假设+中介假设，清晰可检验
- 实证：描述性→基准→稳健性→异质性拓展

## 参考文献

- references/paper_framework.md - 完整标准框架详细规范
- references/writing_style.md - 写作风格指南
- references/citation_format.md - 引用格式