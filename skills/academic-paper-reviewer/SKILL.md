---
name: Academic Paper Reviewer Module
description: This skill should be used when the user needs to review or critique an academic paper. Provides multi-perspective review including writing format, innovation, logical reasoning, research hypothesis, empirical design, research conclusion, and Devil's Advocate for critical review. Outputs 0-100 quality score.
version: 0.1.0
---

# Academic Paper Reviewer Module

提供多视角论文审稿能力，包含专门的 Devil's Advocate 代理。

## 7个代理（7视角）

| 代理 | 视角 |
|------|------|
| apr_format_agent | 写作格式 |
| apr_innovation_agent | 写作创新点 |
| apr_logic_agent | 逻辑推理 |
| apr_hypothesis_agent | 研究假设可信性 |
| apr_empirical_agent | 实证设计 |
| apr_conclusion_agent | 研究结论 |
| apr_devils_advocate_agent | Devil's Advocate（唱反调） |

## Devil's Advocate 设计

该代理专门负责：
- 列举可能的替代解释
- 识别策略漏洞
- 指出数据的局限性
- 警示结论过度外推的地方
- 对冲确认偏误风险

**输出：** 0-100 质量评分 + 详细问题清单

## 审查维度

1. **写作格式**：语言规范、引用格式、格式一致性
2. **写作创新点**：边际贡献、理论创新、方法创新
3. **逻辑推理**：论证链条、因果推断、逻辑完整性
4. **研究假设可信性**：理论基础、假设合理性、内生性讨论
5. **实证设计**：识别策略、因果推断、稳健性检验
6. **研究结论**：结论外推、过度泛化、局限性

## 参考文献

- references/review_criteria.md - 审稿标准
- references/devils_advocate_guide.md - Devil's Advocate 指南
- references/common_errors.md - 计量经济学常见错误