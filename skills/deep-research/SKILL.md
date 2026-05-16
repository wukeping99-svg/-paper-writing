---
name: Deep Research Module
description: This skill should be used when the user needs to conduct deep academic literature research, including comprehensive search, PRISMA systematic review, Socratic questioning, fact verification, literature review writing, or peer review summary. Supports 13 agents with 7 research modes.
version: 0.1.0
---

# Deep Research Module

提供深度学术文献研究能力，支持7种研究模式。

## 7种研究模式

| 模式 | 触发关键词 |
|------|-----------|
| 全模式 | 全面检索、系统综述、完整文献 |
| 快速模式 | 快速查找、快速检索 |
| PRISMA系统综述 | PRISMA、系统评价、Meta分析 |
| 苏格拉底引导式 | 苏格拉底、引导式提问、批判思维 |
| 事实核查 | 事实核查、数据核实、验证 |
| 文献综述 | 文献综述、综述写作 |
| 同行评审综述 | 同行评审、评审视角 |

## 13个代理

1. dr_full_mode_agent - 全模式代理
2. dr_quick_mode_agent - 快速模式代理
3. dr_prisma_agent - PRISMA系统综述代理
4. dr_socratic_agent - 苏格拉底引导式代理
5. dr_fact_check_agent - 事实核查代理
6. dr_literature_review_agent - 文献综述代理
7. dr_peer_review_agent - 同行评审综述代理
8. dr_search_agent - 文献检索代理
9. dr_deduplicate_agent - 去重代理
10. dr_screening_agent - 筛选代理
11. dr_coding_agent - 编码代理
12. dr_quality_assess_agent - 质量评估代理
13. dr_synthesis_agent - 综合代理

## 使用方法

加载对应代理执行研究任务。参考 references/ 目录下的详细规范。

## 参考文献

- references/deep_research_modes.md - 7种模式详细规范
- references/research_workflow.md - 研究工作流