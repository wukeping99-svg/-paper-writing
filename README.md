# Paper Writing Plugin

经济金融会计类学术论文写作多智能体系统

## 概述

Paper Writing Plugin (PWP) 是一套部署在 Claude Code 上的多智能体学术研究系统，包含四大专项模块：
- Deep Research（深度文献研究）
- Academic Paper（学术论文写作）
- Academic Paper Reviewer（论文审稿）
- Academic Pipeline（全流程编排）

## 安装

```bash
cc --plugin-dir ~/.claude/plugins/academic-research-skills
```

## 使用

```bash
/deep-research [主题] --mode [模式]
/academic-paper [主题] --module [模块]
/review [论文路径] --perspective [视角]
/pipeline [主题] --stage [阶段]
```

## 模块

### Deep Research（13代理，7种模式）

| 模式 | 说明 |
|------|------|
| full | 全模式：系统检索 |
| quick | 快速模式 |
| prisma | PRISMA系统综述 |
| socratic | 苏格拉底引导式 |
| fact-check | 事实核查 |
| literature-review | 文献综述 |
| peer-review | 同行评审 |

### Academic Paper（12代理，1种模式：完整标准框架8模块）

1. 摘要 & 关键词
2. 引言（四段式）
3. 文献综述（分维度）
4. 理论机制与假设
5. 研究设计
6. 实证结果
7. 结论与政策建议
8. 参考文献

### Academic Paper Reviewer（7代理）

| 视角 | 说明 |
|------|------|
| format | 写作格式 |
| innovation | 创新点 |
| logic | 逻辑推理 |
| hypothesis | 假设可信性 |
| empirical | 实证设计 |
| conclusion | 研究结论 |
| devils-advocate | Devil's Advocate |

### Academic Pipeline（1代理，10阶段+2关卡）

| 阶段 | 内容 |
|------|------|
| 1 | 理解研究问题 |
| 2 | 文献搜索与整理 |
| 2.5 | 完整性核验关卡（人工确认） |
| 3 | 文献综述写作 |
| 4 | 研究设计与方法论 |
| 4.5 | 核验关卡（人工确认） |
| 5 | 数据收集与处理 |
| 6 | 分析执行 |
| 7 | 结果解读与论证 |
| 8 | 完整论文起草 |
| 9 | Devil's Advocate审稿 |
| 10 | 终稿修订与输出 |

## 文件结构

```
academic-research-skills/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── deep-research/
│   ├── academic-paper/
│   ├── academic-paper-reviewer/
│   └── academic-pipeline/
├── commands/
│   ├── deep-research.md
│   ├── academic-paper.md
│   ├── review.md
│   └── pipeline.md
├── agents/
│   ├── deep-research/（13个）
│   ├── academic-paper/（12个）
│   ├── academic-paper-reviewer/（7个）
│   └── academic-pipeline/（1个）
├── hooks/
├── .gitignore
└── README.md
```

## 关键设计

- **人机协作**：AI是副驾，研究者是驾驶员
- **关卡设计**：第2.5和第4.5阶段需人工确认才能推进
- **Devil's Advocate**：专门对冲确认偏误风险

## GitHub

https://github.com/academic-research-skills/paper-writing