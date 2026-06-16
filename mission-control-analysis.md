---
updated: 2026-06-12
id: missioncontrolanalysis
type: note
status: active
relationships:
  references: []
  related-to: []
  leads-to: []
  next-action: []
  blocked-by: []
sections:
  - id: 核心能力
    title: 核心能力
    level: 2
  - id: 技术栈
    title: 技术栈
    level: 2
  - id: 与你的-product-opportunity-agent-对比
    title: 与你的 Product Opportunity Agent 对比
    level: 2
  - id: 战略启示
    title: 战略启示
    level: 2
  - id: 行动建议
    title: 行动建议
    level: 2
---
# 竞品情报报告: crshdn/mission-control (Autensa)

> 生成时间: 2026-06-12
> 工具: competitive-intel skill v1.0 (last30days + crawl4ai + Playwright)

---

## 概览

**产品:** Autensa (原名 mission-control)
**口号:** "The World's First Autonomous Product Engine"
**Stars:** 2,077 | **语言:** TypeScript | **许可:** MIT
**网址:** https://autensa.com | **GitHub:** https://github.com/crshdn/mission-control
**Demo:** https://missioncontrol.ghray.com

**一句话:** AI agents 自动研究你的市场、生成功能、你滑一下确认、自动写代码提 PR。

---

## 核心能力

| 阶段 | 描述 |
|------|------|
| 1. 研究 | AI agents 分析你的代码库、扫描线上站点、研究市场（竞品、趋势、用户反馈） |
| 2. 构思 | 研究结果喂给构思 agents，生成带评分的功能点子 |
| 3. 决策 | 用户像刷 TikTok 一样左滑右滑（Swipe UI）决定做哪些功能 |
| 4. 构建 | 自动创建分支 → 实现功能 → 提 PR |

支持 Convoy Mode（大功能拆成 DAG 子任务，3-5 个 agent 并行干活）、费用追踪、checkpoint 恢复。

---

## 技术栈

| 维度 | 细节 |
|------|------|
| 前端 | Next.js + Tailwind CSS |
| 后端 | Node.js/TypeScript |
| 部署 | Docker + docker-compose |
| 基础设施 | 需要 OpenClaw Gateway（另外安装） |
| 依赖 | OpenAI API / Claude API |

---

## 与你的 Product Opportunity Agent 对比

| 维度 | Autensa | 你的方向 |
|------|---------|---------|
| 定位 | 自动产品开发引擎 | 自动市场研究 |
| 输入 | GitHub repo + URL | 产品关键词 |
| 输出 | 代码 PR | 研究报告 |
| 目标用户 | 开发者/技术团队 | 电商卖家/创业者 |
| 复杂度 | 极高（全栈+CI/CD） | 聚焦数据+洞察 |
| 市场验证 | 2k stars + 活跃开发 | 刚起步 |

---

## 战略启示

1. **Swipe UI 是个好设计** — 把 AI 生成的结果变成"刷一下"的决策体验，降低决策成本
2. **他们做的是"从研究到代码"的全链路**，你做的是"从数据到洞察"的研究层 — 这是不同的市场
3. **MIT 开源 + Demo 免费** — 他们靠企业版付费，你可能更适合做 SaaS 或按报告付费
4. **OpenClaw Gateway 是他们的基础设施层** — 你不需要这个，你的壁垒是数据源和领域知识

---

## 行动建议

1. 你不需要做他们做的事 — 你的优势是**电商/汽车配件领域的数据+洞察**
2. 但他们的 Swipe UI 概念可以借鉴到你的报告展示层
3. Moniter 他们的 GitHub star 增长速度，判断市场对这个方向的热情

