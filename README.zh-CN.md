<!-- DAILY:START -->
<!-- 这一块由 .github/workflows/daily.yml 每天早上自动重写，手改会被覆盖 -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/terrain-dark.svg">
    <img src="assets/terrain.svg" width="100%" alt="今日地形 2026-12-23">
  </picture>
</p>
<p align="center"><sub>今日地形 · 2026-12-23 · 青峦 · 以日期为种子，每天早上重画一次 &nbsp;·&nbsp; 「大嫂采芙蓉，溪湖千万重。」 李白</sub></p>
<!-- DAILY:END -->


<h3 align="center">hllqkb</h3>
<p align="center"><sub>做算法，也主攻 AI 基建</sub></p>
<p align="center"><sub><a href="https://github.com/hllqkb">English</a> · 简体中文</sub></p>

<p align="center"><sub>昇腾 4K 文生图调优赛 12-13 实时榜第 1 · 阿里极客挑战赛全国第 4 · arXiv 共同一作 · 博客 120 篇、全网 20 万+ 阅读</sub></p>

三段后端实习：在 **Meshy** 把 3D 社区搜索从关键词匹配做成混合召回加点击率精排，连同背后的模型推理服务和训练发布流水线一起上线；在**得物**做内部 2000+ 人在用的企业级飞书 AI Agent 平台；在**深境之灵**当开源 AI 陪伴系统 [KouriChat](https://github.com/KouriChat/KouriChat) 的后端负责人。现在全力主攻 AI Infra：让模型在 GPU 和 NPU 集群上跑起来、跑得快。边学边公开，笔记在 [AI Infra 学习实录](https://ohtune.com/notes/)，视频在 [B 站](https://space.bilibili.com/227561303)。

### 实习经历

**Meshy** · 后端开发实习生 · 2026.07 至今 · 社区搜索与排序、订阅计费支付
- 搜索：BM25 关键词加作品图片向量 kNN 的混合召回，LLM 标注出别名、拼错纠正和中日韩翻译做查询理解，多模态 LLM 打分建离线评估集，NDCG@20 作为所有排序改动的准入门槛。
- 精排：曝光点击日志训 LightGBM LambdaRank，再和相关性分融合；embedding 版用 listwise loss。
- 模型推理服务与训练发布（AI Infra）：独立打分服务承载 LightGBM 和 embedding 模型，GPU 重排服务，向量检索调优，Databricks 每日重训加三档发布闸门，离在线逐列对拍。
- 计费支付可靠性：Stripe、PayPal、应用商店回调改成出错就让平台重投，会员档位写入收口到一个入口并用 CI 检查兜住，订阅对账。

**得物** · 后端开发实习生 · 效能技术部 · 2025.12 - 2026.03 · 基于 OpenClaw 二开的飞书 AI Agent 平台，内部 2000+ 用户
- Agent Runtime：ReAct 循环、工具注册中心和并行调用，子 Agent 协作，中间件链和可热更新的技能系统。
- RAG 与上下文工程：Elasticsearch 加 Milvus 双路召回，Token 预算和上下文压缩，InfoNCE 加 LoRA 微调 BGE。
- 评测与服务：规则断言加校准过的 LLM 评委的 Agent 评测集，改提示词和工具前后都跑回归；无状态推理服务加模型网关，按小时出 Token 成本。

**深境之灵** · 后端负责人 · 2025.01 - 2025.04 · [KouriChat](https://github.com/KouriChat/KouriChat)，接入微信的开源 LLM 陪伴系统，3.3k★、累计 10 万+ 用户
- 多模型路由和降级链，可插拔的计费策略，配套 AI 对话 API 中转平台。
- 聊天记录按月分表，查询 800ms 降到 50ms；Redis + Lua 令牌桶限流，注解式分布式锁组件。

### AI Infra：做过的和在啃的

**昇腾 4K 文生图推理优化** · 昇腾平台模型适配调优挑战赛（文生图专题），个人参赛，2026.12
- 单卡昇腾 910C 上用 vLLM-Omni 和 MindIE-SD 跑 MiniMax-H3-Image 33B 出 4096×4096 图，不准量化：单张 26.7s 压到 **7.2s**，2026-12-13 实时榜第 1，CLIPScore 和 BF16 基线持平。
- profiler 拆出去噪和 VAE 解码各占多少，先把 441 个 VAE 分块合批解码（5.77s 降到 0.66s，无损），再在 DiT 中间层做 Token Merging、跨去噪步复用合并元数据。
- 回馈上游：VAE 合批提到 [vllm-omni #11986](https://github.com/vllm-project/vllm-omni/pull/11986)，A3 部署文档 [#11987](https://github.com/vllm-project/vllm-omni/pull/11987)，MindIE-SD 镜像版本说明 [#1111](https://gitcode.com/Ascend/MindIE-SD/pull/1111)。

**在啃的东西**

| | 主题 | 进度 |
|---|---|---|
| `sched` | kube-scheduler 调度框架：过滤、打分、扩展点 | 已记笔记 |
| `gpu` | GPU 进 k8s：设备插件、DRA，MIG / MPS 切分 | 已记笔记 |
| `queue` | Volcano、Kueue 组调度和作业排队 | 已记笔记 |
| `scale` | HPA、KEDA 扩缩容，推理服务冷启动 | 已记笔记 |
| `infer` | Continuous Batching、PagedAttention、PD 分离 | 已记笔记 |
| `go` | Go 语言 | 在学 |
| `k8s` | kind 搭集群，写第一个 Operator | 下一步 |

已经记下 85 篇笔记：17 篇专题、20 个开源项目精读加 1 条学习路线，只读官方文档、论文和开源仓库。[学习实录](https://ohtune.com/notes/) · [学习路线](https://ohtune.com/notes/roadmap)

### 开源、竞赛与论文

- 合进上游：[hermes-agent](https://github.com/NousResearch/hermes-agent) <sub>27 万★，2 个提交进主干</sub> · [CLI-Anything](https://github.com/HKUDS/CLI-Anything/pull/267) <sub>7.3 万★</sub> · [QwenPaw](https://github.com/agentscope-ai/QwenPaw/pull/4005) <sub>3.8 万★</sub> · [KouriChat](https://github.com/KouriChat/KouriChat/pulls?q=is%3Apr+author%3Ahllqkb+is%3Amerged) <sub>3.3k★，3 个 PR</sub> · [routatic/proxy](https://github.com/routatic/proxy/pull/111) <sub>1k★</sub>
- 提交中：给 Apache SeaTunnel 的 HugeGraph Source 连接器（[#11339](https://github.com/apache/seatunnel/pull/11339)、[#11340](https://github.com/apache/seatunnel/pull/11340)），Apache HugeGraph 的 GroupAPI 路径修复（[#3070](https://github.com/apache/hugegraph/pull/3070)）。
- 竞赛：2025 阿里极客挑战赛（购买行为预测）全国第 4 名；2025 阿里 AI 原生编程挑战赛全国三等奖；蓝桥杯省一等奖。
- 论文：[arXiv:2612.13307](https://arxiv.org/abs/2612.13307) 共同一作，弱可逆零亏量质量作用系统全局稳定性的 Lean 4 形式化证明（[代码](https://github.com/hllqkb/deficiency-zero-gac)）。

### 最近在做什么

- [AI Infra 学习实录](https://ohtune.com/notes/)：学习路线、名词表、真实招聘拆解，背后是这些笔记。
- 在 [B 站](https://space.bilibili.com/227561303) 讲 AI 时代前端、后端、Agent 开发者怎么转，AI Infra 是往深里走的那条线。交流群 QQ 439341625「码到成功」。
- 每天用 Claude Code 写代码，好用的做法写进[博客](https://hllqkb-blog.pages.dev)。
- 顺手帮人改简历、搭网站，详情在 [ohtune.com](https://ohtune.com)。

### 和谁一起干活

<table>
<tr>
<td width="190" align="center" valign="bottom">
<img src="assets/xiaolu.png" width="170" alt="小鹭：银白短发、红发夹、奶白卫衣，一手比耶一手端咖啡"><br>
<sub>小鹭</sub>
</td>
<td valign="top">

**小鹭**是我的看板娘，住在终端右下角，状态栏里也有一个她，上下文快满了会喊「脑子快装满了」，凌晨还在写就提醒我该睡了。

真正陪我写代码的是这几位，按十二月到目前的 token 占比：

| 搭档 | 模型 | 占比 |
|---|---|---|
| Claude Code | Opus 5.5 | 62% |
| Claude Code | Fable 5.2 | 19% |
| Codex | GPT-6.2 astra | 10% |
| Claude Code | Opus 5 | 6% |
| 其他 | Sonnet、Haiku 等 | 3% |

日常是 Claude Code 主写，改动大的交给 Codex 写，方案和 PR 再让 Codex 审一遍。

</td>
</tr>
</table>

### 新近文章

<!-- BLOG-POST-LIST:START -->
- [胆小的别点，这个后室游戏有 15 关，网页点开就能玩。](https://hllqk.cn/article/backrooms-holding-area) <sub>2026.12.23</sub>
- [自己内部模型不设限，却禁止外人拿Claude训大模型，为什么半个AI圈根本不信Anthropic是为了安全？](https://hllqk.cn/article/claude-pretraining-block) <sub>2026.12.22</sub>
- [死磕100块预算用AI写代码，折腾完5套方案，我发现了最贵的东西。](https://hllqk.cn/article/codex-plus-student-budget) <sub>2026.12.21</sub>
- [7个大模型无人值守写3D代码，机器检查全绿，人眼一看全是戏。](https://hllqk.cn/article/gemini-3d-benchmark-84-works) <sub>2026.12.21</sub>
- [两个人10天，我们用Meshy Agent做出了《冰封平安夜》](https://hllqk.cn/article/frozen-silent-night-devlog) <sub>2026.12.02</sub>

<!-- BLOG-POST-LIST:END -->

<sub>[全部文章](https://hllqkb-blog.pages.dev) · [RSS 订阅](https://hllqkb-blog.pages.dev/rss/feed.xml) · 列表每 6 小时从博客自动同步</sub>

### 常用的东西

| | |
|---|---|
| AI Infra | Kubernetes、Volcano、Kueue、KEDA、vLLM、昇腾 NPU |
| 算法 | Learning to Rank、LightGBM、PyTorch、Hugging Face、LoRA |
| 大模型应用 | RAG、Agent、LangChain、Neo4j |
| 后端 | Python、Go、Java、FastAPI、Spring、PostgreSQL、Redis |
| 工具 | Docker、Git、Linux、Claude Code |

### 找到我

[个人站 ohtune.com](https://ohtune.com) · [B 站](https://space.bilibili.com/227561303) · [小红书](https://www.xiaohongshu.com/user/profile/6797705c000000000e0123a4) · [博客](https://hllqkb-blog.pages.dev) · [CSDN](https://blog.csdn.net/hllqkb) · 公众号「hllqkb」 · QQ 群 439341625 · [旧博客 hllqk.cn](https://www.hllqk.cn) · [邮箱](mailto:hllqk@qq.com)
