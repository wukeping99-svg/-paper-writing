---
name: Academic Pipeline Module
description: This skill should be used when the user needs to orchestrate the full academic research workflow from problem identification to final paper output. Provides 10-stage pipeline with mandatory human confirmation checkpoints at stage 2.5 and 4.5.
version: 0.1.0
---

# Academic Pipeline Module

提供全流程学术研究编排能力，10阶段流水线，2个人工确认关卡。

## 10阶段流水线

| 阶段 | 内容 | 责任人机协作 |
|------|------|------------|
| 1 | 理解研究问题 | AI辅助 |
| 2 | 文献搜索与整理 | AI辅助 |
| **2.5** | **完整性核验关卡** | **人工确认** |
| 3 | 文献综述写作 | AI辅助 |
| 4 | 研究设计与方法论 | AI辅助 |
| **4.5** | **完整性核验关卡** | **人工确认** |
| 5 | 数据收集与处理 | AI辅助 |
| 6 | 分析执行 | AI辅助 |
| 7 | 结果解读与论证 | AI辅助 |
| 8 | 完整论文起草 | AI辅助 |
| 9 | Devil's Advocate审稿 | AI辅助 |
| 10 | 终稿修订与输出 | AI辅助 |

## 关键设计：人机协作

- **AI角色**：副驾，负责辅助、扩展与校验
- **研究者角色**：驾驶员，决定研究方向、判断可信度、做出最终决策
- **关卡意义**：研究者确认关键节点后，流程才往下推进

## 第2.5关卡：文献完整性核验

在进入文献综述写作前，研究者需确认：
- [ ] 核心文献是否覆盖完整？
- [ ] 主要理论视角是否涵盖？
- [ ] 研究方法是否掌握？

## 第4.5关卡：研究设计核验

在进入数据分析前，研究者需确认：
- [ ] 研究假设是否合理？
- [ ] 识别策略是否有效？
- [ ] 数据可得性是否满足？

## 1个编排代理

- ap_pipeline_orchestrator - 流水线编排代理

## 参考文献

- references/pipeline_workflow.md - 流水线详细工作流
- references/checkpoint_guide.md - 关卡核验指南
- references/human_ai_collaboration.md - 人机协作原则