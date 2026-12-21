# 王文涛 · FuzzyLogic112

**AI 应用开发 · 跨境电商运营 · 浏览器扩展**

我做工具，帮运营人员从评论里找出商品问题，算清一笔订单的利润，再把商品文案和视频做出来。模型负责归纳和起草，代码负责计算，调价、上架和投放由人确认。

I build tools for e-commerce operations, video editing and everyday tasks in the browser.

[体验运营工作台](https://fuzzylogic112.github.io/xborder-workbench-demo/) · [试剪 15 秒动画](https://fuzzylogic112.github.io/canvasreel-studio/) · [浏览器扩展](#浏览器扩展) · [开源贡献](#开源贡献)

## 代表作品

| 项目 | 可以试什么 |
|---|---|
| [XBorder · 跨境运营工作台](https://github.com/FuzzyLogic112/xborder-workbench-demo) | 点击「运行全链路」，跟着一只虚构随行杯比较供应商报价，再去[生图工坊](https://fuzzylogic112.github.io/xborder-workbench-demo/#/studio)回放六种镜头、下载套图。 |
| [CanvasReel Studio · 无限画布](https://github.com/FuzzyLogic112/canvasreel-studio) | 在[画布](https://fuzzylogic112.github.io/canvasreel-studio/)上替换《灯塔与纸船》的镜头版本，调整音轨，导出自己的剪辑。生成使用预制样本，合成在浏览器内完成。 |
| [Review AI · 评论分析](https://github.com/FuzzyLogic112/review-ai-case-study) | 从[五条评论](https://github.com/FuzzyLogic112/review-ai-case-study/blob/main/docs/example.md)追溯杯盖漏水问题，判断哪些性能可以写进商品详情。另有 [36 条虚构评论评测](https://github.com/FuzzyLogic112/review-ai-case-study/blob/main/docs/evaluation.md)，该样本差评分类 F1 为 0.800。 |
| [Ops Copilot · 选品与定价](https://github.com/FuzzyLogic112/crossborder-ops-copilot) | 在[定价面板](https://fuzzylogic112.github.io/crossborder-ops-copilot/)把收纳包从 0.35 kg 改成 0.6 kg，比较保本价和贡献利润。另有[离线广告成本决策原型](https://github.com/FuzzyLogic112/crossborder-ops-copilot/pull/1)。 |

[<img src="https://raw.githubusercontent.com/FuzzyLogic112/xborder-workbench-demo/main/preview.png" width="49%" alt="XBorder 虚构商品演示，点击打开工作台">](https://fuzzylogic112.github.io/xborder-workbench-demo/)
[<img src="https://raw.githubusercontent.com/FuzzyLogic112/canvasreel-studio/main/docs/images/film.gif" width="49%" alt="灯塔与纸船动画预览，点击播放有声成片">](https://fuzzylogic112.github.io/canvasreel-studio/film/paper-boat.mp4)

[打开 XBorder](https://fuzzylogic112.github.io/xborder-workbench-demo/) · [播放《灯塔与纸船》](https://fuzzylogic112.github.io/canvasreel-studio/film/paper-boat.mp4) · [查看分镜与制作脚本](https://github.com/FuzzyLogic112/canvasreel-studio/blob/main/docs/CASE.md)

## 浏览器扩展

两款扩展均支持 Chrome 和 Edge。下载发布包并解压后，在扩展管理页开启开发者模式，加载包含 `manifest.json` 的目录。

**[报名前检](https://github.com/FuzzyLogic112/apply-check)** · [下载 v0.1.0](https://github.com/FuzzyLogic112/apply-check/releases/tag/v0.1.0) · [查看材料匹配示例](https://github.com/FuzzyLogic112/apply-check/blob/main/store/01.png)

对照招聘公告原文核对截止时间、材料清单和邮件主题，在浏览器本地合并 PDF、打包 ZIP，由本人确认并投递。[39 份公告回放记录](https://github.com/FuzzyLogic112/apply-check/blob/main/公告测试记录.md)列出了各份公告核对过的字段。样本参与过调试，结果不能预测新公告的准确率。

**[网页信息整理与 AI 笔记](https://github.com/FuzzyLogic112/cn-lead-harvester)** · [下载 v2.2.0](https://github.com/FuzzyLogic112/cn-lead-harvester/releases/tag/v2.2.0) · [查看侧边栏示例](https://github.com/FuzzyLogic112/cn-lead-harvester/tree/main/cn-lead-harvester-store-kit/screenshots)

在侧边栏整理当前网页的公开信息，导出 CSV。基于 [B2B Lead Scraper](https://github.com/jeremymartinezq/B2B-Lead-Scraper) 改造，支持可选的 AI 摘要和飞书推送。启用这些功能会向配置的服务发送相关数据。

## 开源贡献

### 已合并的外部 PR

| 项目 | 改动 |
|---|---|
| [KubeMask #127](https://github.com/wonderg/kubemask/pull/127) | 为 `kubemask ask` 接入 DeepSeek，补充响应截断、只返回推理内容等异常场景的测试。 |
| [Aletheore #1928](https://github.com/Aletheore/Aletheore/pull/1928) | 增加 `verify --json`，让 CI 能逐条读取引用校验结果，保留默认文本输出和退出码。 |
| [mcp-hitl-guard #43](https://github.com/harsha6107/mcp-hitl-guard/pull/43) | 增加只读 XLSX 搜索，限制工作表和行的读取范围，拒绝宏和外部链接。 |
| [DeskcommCRM #5989](https://github.com/melgarafael/DeskcommCRM/pull/5989) | 让 LGPD 请求详情标签跟随界面语言，补充葡萄牙语和西班牙语测试。 |
| [Sharkode #58](https://github.com/challmy/Sharkode/pull/58) | 对齐中英文贡献指南，说明如何报告连接问题并避免公开 IP 地址和网络名称；获[中英文贡献者名单署名](https://github.com/challmy/Sharkode#community-contributors)。 |
| [Ridgehop #281](https://github.com/Joaquincuevas/ridgehop/pull/281) | 新增[简体中文贡献指南](https://github.com/Joaquincuevas/ridgehop/blob/main/CONTRIBUTING.zh-CN.md)，从英文指南加入语言切换入口，获[更新日志署名](https://github.com/Joaquincuevas/ridgehop/blob/main/CHANGELOG.md#unreleased)。 |

**已提交，尚未合并**（2026-12-20） · [sqlite-utils 的行数限制修复](https://github.com/simonw/sqlite-utils/pull/1082) · [Remotion 的 Three.js 渲染配置说明](https://github.com/remotion-dev/remotion/pull/14260) · [查看实时 PR 状态](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AFuzzyLogic112+-user%3AFuzzyLogic112&type=pullrequests)

**功能提案** · [多智能体任务交接 #85](https://github.com/ldjx7/multi-agent-account-manager/issues/85)，让接手的智能体知道哪些步骤已完成、哪些操作需要批准。

## 更多项目与写作

- **数据与自动化**　[AMZRank 榜单对比](https://fuzzylogic112.github.io/amzrank-web/demo.html) · [每日数据管道](https://github.com/FuzzyLogic112/Auto-Data-Pipeline) · [AI 情报工作流](https://github.com/FuzzyLogic112/ai-intelligence-hub-demo)
- **创作与检索**　[白板视频流水线](https://github.com/FuzzyLogic112/whiteboard-studio) · [AgentVerse 工具索引](https://github.com/FuzzyLogic112/agentverse-hub) · [消费决策指南](https://github.com/FuzzyLogic112/shuangxiugou-guide)
- **非官方中文指南**　[《Claude 红皮书》](https://fuzzylogic112.github.io/claude-red-book/) · [《Codex 蓝皮书》](https://fuzzylogic112.github.io/codex-blue-book/)，两本均为 2026-09-03 的 v0.1.0 快照。

我在 CSDN 拆解开源项目与 AI 工具。开发时使用 AI 编码工具辅助实现，自己负责需求拆解、数据口径、测试与验收。常用 Python、TypeScript、Playwright、GitHub Actions 和 MCP。
