# 王文涛 · FuzzyLogic112

**AI 应用与自动化工作流开发者｜跨境电商运营**  
I build tools for e-commerce operations and visual storytelling.

我把公开榜单、商品评论和广告报表转成运营人员能复核的决策依据。模型负责归纳和起草，代码负责计算，调价、上架和投放由人确认。我也开发视频创作工具，把脚本、分镜和剪辑放在同一张画布上。

[体验运营工作台](https://fuzzylogic112.github.io/xborder-workbench-demo/)　·　[试剪动画](https://fuzzylogic112.github.io/canvasreel-studio/)　·　[阅读评论报告](https://github.com/FuzzyLogic112/review-ai-case-study/blob/main/docs/example.md)　·　[试算定价](https://fuzzylogic112.github.io/crossborder-ops-copilot/)　·　[对比榜单](https://fuzzylogic112.github.io/amzrank-web/demo.html)

## 代表作品

| 项目 | 可以验证的问题 |
|---|---|
| [XBorder · 运营工作台](https://github.com/FuzzyLogic112/xborder-workbench-demo) | 从选品到上架准备有哪些步骤？比较报价、起草 Listing、准备套图，再核对广告利润。 |
| [CanvasReel Studio · 无限画布](https://github.com/FuzzyLogic112/canvasreel-studio) | 一段脚本如何变成短片？切换镜头版本、编排音轨，在浏览器里合成视频。 |
| [Review AI · 评论分析](https://github.com/FuzzyLogic112/review-ai-case-study) | 哪些差评值得先处理？从评论编号追溯到商品改进建议和英文文案。 |
| [Ops Copilot · 选品与定价](https://github.com/FuzzyLogic112/crossborder-ops-copilot) | 运费上涨后还能达到目标利润吗？用网页、CLI 或 MCP 复算。 |
| [AMZRank · 榜单监测](https://github.com/FuzzyLogic112/amzrank-web) | 排名回升是反弹还是持续增长？切换比较日期，核对三天的变化。 |

[![XBorder 工作台演示，使用虚构数据](https://raw.githubusercontent.com/FuzzyLogic112/xborder-workbench-demo/main/preview.png)](https://fuzzylogic112.github.io/xborder-workbench-demo/)

**试一次完整流程**　点击「运行全链路」，查看虚构随行杯的调研与供应商报价，再选择「生成产品套图」。[生图工坊](https://fuzzylogic112.github.io/xborder-workbench-demo/#/studio) 支持六种预生成镜头回放和 ZIP 下载。

### CanvasReel Studio · 灯塔与纸船

[![灯塔与纸船 · 15 秒原创动画预览](https://raw.githubusercontent.com/FuzzyLogic112/canvasreel-studio/main/docs/images/film.gif)](https://fuzzylogic112.github.io/canvasreel-studio/film/paper-boat.mp4)

[打开可编辑画布](https://fuzzylogic112.github.io/canvasreel-studio/) · [看有声成片](https://fuzzylogic112.github.io/canvasreel-studio/film/paper-boat.mp4) · [查看分镜与制作脚本](https://github.com/FuzzyLogic112/canvasreel-studio/blob/main/docs/CASE.md)

三个镜头，一段原创配乐。在线版用固定样本回放生成过程，剪辑和合成在浏览器内完成。

## 工程与评测

[Review AI 评测记录](https://github.com/FuzzyLogic112/review-ai-case-study/blob/main/docs/evaluation.md) · 36 条人工标注的虚构评论，差评分类 F1 为 0.800，结构化输出 36/36。结果仅描述该样本。

其他作品　[AI 情报工作流](https://github.com/FuzzyLogic112/ai-intelligence-hub-demo) · [AgentVerse 工具索引](https://github.com/FuzzyLogic112/agentverse-hub) · [白板视频流水线](https://github.com/FuzzyLogic112/whiteboard-studio) · [消费决策指南](https://github.com/FuzzyLogic112/shuangxiugou-guide)

## 开源贡献

- [KubeMask #127](https://github.com/wonderg/kubemask/pull/127)：为 `kubemask ask` 接入 DeepSeek，补齐模型参数、错误处理和离线测试，**已合并**。
- [DeskcommCRM #5989](https://github.com/melgarafael/DeskcommCRM/pull/5989)：LGPD 请求详情标签国际化，补葡语/西班牙语测试与 release 片段，**已合并**。
- [mcp-hitl-guard #43](https://github.com/harsha6107/mcp-hitl-guard/pull/43)：只读、有界、拒绝宏与外部链接的 XLSX 搜索，虚构样本测试；**已合并**。

## 写作

- [《Claude 红皮书》](https://fuzzylogic112.github.io/claude-red-book/)（v0.1.0，2026-09-03 快照）：Claude / Claude Code / Claude API 非官方中文指南，围绕项目记忆、Skills、Subagents、Hooks、MCP 与交付工作流。
- [《Codex 蓝皮书》](https://fuzzylogic112.github.io/codex-blue-book/)（v0.1.0，2026-09-03 快照）：OpenAI Codex 非官方中文指南，命令、配置、沙箱与审批模式对照公开源码整理。
- CSDN 上持续拆解开源项目与 AI 工具。

## 常用工具

Python · Playwright · GitHub Actions · Excel/CSV · n8n · Dify/RAG · DeepSeek 与 LangChain 的项目级使用 · Markdown 文档与静态站

## 工作方式

我使用 AI 编码工具辅助实现，本人负责问题定义、需求拆解、数据口径、验收标准、测试和结果复核。项目 README 会标明真实数据、估算值、虚构样本、已验证结果和仍存在的限制；没有验证过的，不写成已完成。
