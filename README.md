### 王文涛 · AI Workflow Builder

**AI 应用与自动化工作流构建者，聚焦跨境电商运营。**
AI workflow builder for cross-border e-commerce.

我把公开数据、商品评论和运营 SOP 做成可检查的分析、报告与决策支持工具。模型负责整理和生成草稿，数字来自工具计算，改价、上架、投放等关键动作保留人工确认。

#### 聚焦

- **跨境电商运营**：Amazon 榜单快照与排名变动、评论/VOC 分析、选品评分、贡献利润测算、Listing 草稿
- **AI 工作流**：公开数据采集、结构化输出、评测、Excel/报告导出、脱敏公开展示
- **工具研究与中文写作**：Agent、MCP 与 AI 编码工具的拆解和可复用指南

#### 精选项目

| 项目 | 解决什么 |
|---|---|
| [crossborder-ops-copilot](https://github.com/FuzzyLogic112/crossborder-ops-copilot) | 跨境运营副驾驶：六维度选品评分与硬性淘汰、贡献利润、竞品快照对比、Listing 策略草稿，CLI / MCP / 面板三入口。仓库当前不附带商品与竞品数据；第三方费率、估算占位值与使用者自备数据分开标注，不代表真实店铺业绩 |
| [amzrank-web](https://github.com/FuzzyLogic112/amzrank-web) | Amazon 美/日/德/英公开榜单快照工具：Playwright 采集、历史对比、Excel 报表；公开实例当前暂停，虚构快照界面不标记，对外展示前须清除 |
| [review-ai-case-study](https://github.com/FuzzyLogic112/review-ai-case-study) | 脱敏案例：评论清洗、AI 结构化分析、VOC、竞品对比与 Listing 草稿；36 条虚构标注小样本实测，不外推为生产准确率 |
| [ai-intelligence-hub-demo](https://github.com/FuzzyLogic112/ai-intelligence-hub-demo) | n8n 公开数据源采集与 LLM 分析的脱敏静态展示，只含白名单字段和原文链接 |
| [agentverse-hub](https://github.com/FuzzyLogic112/agentverse-hub) | 中文 AI Skills、MCP、CLI、智能体与工作流索引，带筛选、对比和链接健康核验 |
| [whiteboard-studio](https://github.com/FuzzyLogic112/whiteboard-studio) | 中文文稿到白板视频的本地流水线：分镜可人工修正，外部服务失败时分级降级并留痕 |
| [shuangxiugou-guide](https://github.com/FuzzyLogic112/shuangxiugou-guide) | 公开资料证据分级与消费决策工具：来源可追溯、评分可复算、数据完整性校验 |

#### 开源贡献

- [DeskcommCRM #5989](https://github.com/melgarafael/DeskcommCRM/pull/5989)：LGPD 请求详情标签国际化，补葡语/西班牙语测试与 release 片段，**已合并**。
- [mcp-hitl-guard #43](https://github.com/harsha6107/mcp-hitl-guard/pull/43)：只读、有界、拒绝宏与外部链接的 XLSX 搜索，虚构样本测试；**已提交，等待维护者 review**。

#### 写作

- [《Claude 红皮书》](https://fuzzylogic112.github.io/claude-red-book/)（v0.1.0，2026-09-03 快照）：Claude / Claude Code / Claude API 非官方中文指南，围绕项目记忆、Skills、Subagents、Hooks、MCP 与交付工作流。
- [《Codex 蓝皮书》](https://fuzzylogic112.github.io/codex-blue-book/)（v0.1.0，2026-09-03 快照）：OpenAI Codex 非官方中文指南，命令、配置、沙箱与审批模式对照公开源码整理。
- CSDN 上持续拆解开源项目与 AI 工具。

#### 常用工具

Python · Playwright · GitHub Actions · Excel/CSV · n8n · Dify/RAG · DeepSeek 与 LangChain 的项目级使用 · Markdown 文档与静态站

#### 工作方式

我使用 AI 编码工具辅助实现，本人负责问题定义、需求拆解、数据口径、验收标准、测试和结果复核。项目 README 会标明真实数据、估算值、虚构样本、已验证结果和仍存在的限制；没有验证过的，不写成已完成。
