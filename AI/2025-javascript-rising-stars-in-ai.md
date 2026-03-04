# 2025 Javascript Rising Stars in AI

本文将以BestOfJs发布的 [2025 Javascript Rising stars](https://risingstars.js.org/2025/en#section-ai) 为起点，聚焦其中最受欢迎的 Top 10 AI 相关项目，逐一介绍它们是什么、解决什么问题，并进行横向对比与差异分析，助力你在快速演进的AI浪潮中，更高效地完成后续的技术选型。

### 一、是什么
- n8n：面向技术团队的工作流自动化平台（可视化编排 + 可插代码），大量第三方继承，支持自托管/云。
- Dyad：偏“本地优先”的开源AI应用生成器（vibe coding），从需求生成、改代码、继承后端并可导出部署。
- Stagehand：面向Web的AI浏览器自动化框架（自然语言 + 代码的混合控制，降低选择器的脆弱性）。
- Mastra：Typescript的Agent应用框架，提供agents\workflow\memory\RAG\evals\observability等一系列能力。
- Flowise：面向LLM的可视化（低代码）Agent工作流构建器，拖曳式搭建并可部署。
- Vercel AI SDK：一个Typescript工具包，旨在帮助开发者使用React\Next\Vue\Svelte\Nodejs等构建AI驱动的应用程序。
- AI Chatbot：多功能、可二次开发的Next.js chat模板，内置常见产品化能力（鉴权、数据持久化、文件存储等），用于快速落地聊天应用。
- Bolt.new：偏“云端托管”的AI应用生成器（vibe coding），主打从对话到可运行产品。
- Midscene.js：基于视觉模型的跨平台UI自动化（Web/iOS/Android），更偏向看图操作的UI agent。
- VoltAgent：Typescript的Agent工程平台，内置工程化能力、可观测可调试平台、多agent。

### 二、分类与定位差异
1. 通用自动化/集成工作流
代表：n8n
能做什么： 企业、团队的业务流程自动化
主要解决痛点：多系统集成、事件驱动/定时任务、可视化编排、可控的工程扩展

2. LLM可视化编排
代表：Flowise
能做什么：LLM工作流、agent、聊天应用
主要解决痛点：快速搭建原型\演示，降低开发门槛

3. LLM接入SDK
代表：Vercel AI SDK
能做什么：在你自己的Web、移动端应用中接入，偏应用层基础设施

4. Agent工程框架
代表：Mastra、VoltAgent
能做什么：可上线的Agent系统
差异：VoltAgent更侧重可观测/运维平台，将agent工作流程可视化为交互流程图，展示多agent交互、工具使用模式、决策流程。Mastra更侧重工作流编排。

5. UI自动化
代表：Stagehand、Midscene.js
能做什么：让AI会“点按钮、填表、抓取页面、跑用例”
主要解决痛点：传统UI自动化易碎、纯LLM agent不可控；需要可复现、更稳定的UI操作。
差异：Stagehand侧重浏览器，Midscene.js支持多平台UI自动化

6. Vibe coding工具
代表：Dyad、Bolt.new
差异：Dyad本机运行，更重隐私、企业内网、离线场景；Bolt.new浏览器内运行

7. 应用模板
代表：Vercel AI Chatbot
能做什么：完整的chatbot产品骨架，fork二次定制化。
