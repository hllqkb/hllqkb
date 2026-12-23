<!-- DAILY:START -->
<!-- This block is rewritten every morning by .github/workflows/daily.yml; manual edits will be overwritten -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/terrain-dark.svg">
    <img src="assets/terrain.svg" width="100%" alt="Today's terrain 2026-12-23">
  </picture>
</p>
<p align="center"><sub>Today's terrain · 2026-12-23 · Green Ridges · seeded by the date, repainted every morning &nbsp;·&nbsp; 「大嫂采芙蓉，溪湖千万重。」 李白</sub></p>
<!-- DAILY:END -->


<h3 align="center">hllqkb</h3>
<p align="center"><sub>Ranking algorithms by trade, going deep on AI Infra</sub></p>
<p align="center"><sub>English · <a href="https://github.com/hllqkb/hllqkb/blob/main/README.zh-CN.md">简体中文</a></sub></p>

<p align="center"><sub>Ascend 4K text-to-image tuning contest: #1 on the live board (Dec 13) · Alibaba Geek Challenge: 4th nationwide · arXiv co-first author · 120 blog posts, 200k+ reads</sub></p>

Three backend internships so far. At **Meshy** I rebuilt 3D community search from keyword matching into hybrid retrieval plus a click-trained ranker, and shipped the model serving and training pipeline behind it. At **Dewu** I built an enterprise Feishu AI agent platform used by 2,000+ employees. At **Shenjing Zhiling** I led the backend of the open-source AI companion [KouriChat](https://github.com/KouriChat/KouriChat). Now I'm going all in on AI Infra: making models run well on GPU and NPU clusters. I learn in public: notes on my [AI Infra learning log](https://ohtune.com/notes/), videos on [Bilibili](https://space.bilibili.com/227561303) (both in Chinese).

### Experience

**Meshy** · backend intern · 2026.07 - now · community search and ranking, subscription billing
- Search: BM25 plus image-embedding kNN hybrid retrieval, LLM-built query understanding (aliases, typo fixes, CJK translation), and an offline eval set graded by a multimodal LLM, with NDCG@20 as the gate for every ranking change.
- Ranking: LightGBM LambdaRank trained on impression and click logs, fused with relevance scores; an embedding version with a listwise loss.
- Model serving and training (AI Infra): a scoring service for LightGBM and embedding models, a GPU reranking service, vector search tuning, daily retraining with three-tier release gates, and column-by-column online/offline parity checks.
- Billing reliability: Stripe, PayPal and app store webhooks that retry instead of failing silently, one guarded write path for membership tiers enforced in CI, and subscription reconciliation.

**Dewu** · backend intern, Engineering Efficiency · 2025.12 - 2026.03 · Feishu AI agent platform built on OpenClaw, 2,000+ internal users
- Agent runtime: a ReAct loop with a tool registry and parallel tool calls, sub-agent teams, a middleware chain and a hot-reloadable skill system.
- RAG and context: Elasticsearch plus Milvus hybrid retrieval, token budgets and context compression, and a BGE retriever fine-tuned with InfoNCE and LoRA.
- Evaluation and serving: an agent eval set with rule checks and a calibrated LLM judge, regression runs on every prompt or tool change, and a stateless inference service behind a model gateway with per-hour token cost.

**Shenjing Zhiling** · backend lead · 2025.01 - 2025.04 · [KouriChat](https://github.com/KouriChat/KouriChat), open-source LLM companion on WeChat, 3.3k★, 100k+ users
- Multi-model routing with fallback chains, pluggable billing strategies, and an API relay platform.
- Chat history split into monthly tables, 800ms to 50ms per query; Redis + Lua token-bucket rate limiting and an annotation-driven distributed lock.

### AI Infra: shipped and studying

**Ascend 4K text-to-image inference** · solo entry in the Ascend model tuning contest, 2026.12
- MiniMax-H3-Image 33B at 4096×4096 on one Ascend 910C with vLLM-Omni and MindIE-SD, no quantization allowed: 26.7s to **7.2s per image**, #1 on the live board as of 2026-12-13, CLIPScore on par with the BF16 baseline.
- Profiled denoising vs VAE decode, batched 441 VAE tiles (5.77s to 0.66s, lossless), then token merging inside the DiT with merge metadata reused across steps.
- Sent upstream: VAE batching to [vllm-omni #11986](https://github.com/vllm-project/vllm-omni/pull/11986), A3 deployment docs [#11987](https://github.com/vllm-project/vllm-omni/pull/11987), and a MindIE-SD image note [#1111](https://gitcode.com/Ascend/MindIE-SD/pull/1111).

**Studying**

| | Topic | Status |
|---|---|---|
| `sched` | kube-scheduler framework: filtering, scoring, extension points | notes written |
| `gpu` | GPUs in Kubernetes: device plugins, DRA, MIG / MPS sharing | notes written |
| `queue` | Gang scheduling and job queueing with Volcano and Kueue | notes written |
| `scale` | Autoscaling with HPA and KEDA, cold starts for inference services | notes written |
| `infer` | Continuous batching, PagedAttention, prefill/decode disaggregation | notes written |
| `go` | Go | learning |
| `k8s` | A kind cluster and my first Operator | next |

85 notes so far: 17 topic deep dives, 20 open-source codebase reads and a roadmap, sourced only from official docs, papers and source code. [Learning log](https://ohtune.com/notes/) · [Roadmap](https://ohtune.com/notes/roadmap)

### Open source, contests and papers

- Merged upstream: [hermes-agent](https://github.com/NousResearch/hermes-agent) <sub>271k★, 2 commits on main</sub> · [CLI-Anything](https://github.com/HKUDS/CLI-Anything/pull/267) <sub>73k★</sub> · [QwenPaw](https://github.com/agentscope-ai/QwenPaw/pull/4005) <sub>38k★</sub> · [KouriChat](https://github.com/KouriChat/KouriChat/pulls?q=is%3Apr+author%3Ahllqkb+is%3Amerged) <sub>3.3k★, 3 PRs</sub> · [routatic/proxy](https://github.com/routatic/proxy/pull/111) <sub>1k★</sub>
- Submitted: a HugeGraph source connector for Apache SeaTunnel ([#11339](https://github.com/apache/seatunnel/pull/11339), [#11340](https://github.com/apache/seatunnel/pull/11340)) and a GroupAPI path fix for Apache HugeGraph ([#3070](https://github.com/apache/hugegraph/pull/3070)).
- Contests: Alibaba Geek Challenge 2025 (purchase prediction), 4th nationwide; Alibaba AI-Native Coding Challenge 2025, national third prize; Lanqiao Cup, provincial first prize.
- Paper: co-first author of [arXiv:2612.13307](https://arxiv.org/abs/2612.13307), a Lean 4 formal proof of global stability for weakly reversible deficiency-zero mass-action systems ([code](https://github.com/hllqkb/deficiency-zero-gac)).

### What I'm working on

- The [AI Infra learning log](https://ohtune.com/notes/): a roadmap, a glossary, breakdowns of real job postings, and the notes behind them.
- Videos on [Bilibili](https://space.bilibili.com/227561303) about how frontend, backend and agent developers can move with the AI era, with AI Infra as the deep track.
- Coding with Claude Code every day and writing up what works on my [blog](https://hllqkb-blog.pages.dev).

### Who I work with

<table>
<tr>
<td width="190" align="center" valign="bottom">
<img src="assets/xiaolu.png" width="170" alt="Xiaolu: short silver hair, red hair clip, cream hoodie, a peace sign in one hand and a coffee in the other"><br>
<sub>Xiaolu</sub>
</td>
<td valign="top">

**Xiaolu** is my mascot. She lives in the bottom-right corner of my terminal, with another copy in the status line. When the context window is nearly full she shouts "my brain's almost full", and if I'm still coding after midnight she tells me to go to bed.

The ones who actually write code with me, by share of tokens so far this December:

| Partner | Model | Share |
|---|---|---|
| Claude Code | Opus 5.5 | 62% |
| Claude Code | Fable 5.2 | 19% |
| Codex | GPT-6.2 astra | 10% |
| Claude Code | Opus 5 | 6% |
| Others | Sonnet, Haiku and more | 3% |

Day to day, Claude Code writes most of the code, big changes go to Codex, and Codex reviews every plan and PR once more.

</td>
</tr>
</table>

### Recent posts

<!-- BLOG-POST-LIST:START -->
- [胆小的别点，这个后室游戏有 15 关，网页点开就能玩。](https://hllqk.cn/article/backrooms-holding-area) <sub>2026.12.23</sub>
- [自己内部模型不设限，却禁止外人拿Claude训大模型，为什么半个AI圈根本不信Anthropic是为了安全？](https://hllqk.cn/article/claude-pretraining-block) <sub>2026.12.22</sub>
- [死磕100块预算用AI写代码，折腾完5套方案，我发现了最贵的东西。](https://hllqk.cn/article/codex-plus-student-budget) <sub>2026.12.21</sub>
- [7个大模型无人值守写3D代码，机器检查全绿，人眼一看全是戏。](https://hllqk.cn/article/gemini-3d-benchmark-84-works) <sub>2026.12.21</sub>
- [两个人10天，我们用Meshy Agent做出了《冰封平安夜》](https://hllqk.cn/article/frozen-silent-night-devlog) <sub>2026.12.02</sub>

<!-- BLOG-POST-LIST:END -->

<sub>Posts are in Chinese · [All posts](https://hllqkb-blog.pages.dev) · [RSS](https://hllqkb-blog.pages.dev/rss/feed.xml) · synced from the blog every 6 hours</sub>

### Tools I use

| | |
|---|---|
| AI Infra | Kubernetes, Volcano, Kueue, KEDA, vLLM, Ascend NPU |
| Algorithms | Learning to Rank, LightGBM, PyTorch, Hugging Face, LoRA |
| LLM apps | RAG, agents, LangChain, Neo4j |
| Backend | Python, Go, Java, FastAPI, Spring, PostgreSQL, Redis |
| Tools | Docker, Git, Linux, Claude Code |

### Find me

[Website](https://ohtune.com) · [Bilibili](https://space.bilibili.com/227561303) · [Xiaohongshu](https://www.xiaohongshu.com/user/profile/6797705c000000000e0123a4) · [Blog](https://hllqkb-blog.pages.dev) · [CSDN](https://blog.csdn.net/hllqkb) · WeChat official account "hllqkb" · [Old blog hllqk.cn](https://www.hllqk.cn) · [Email](mailto:hllqk@qq.com)
