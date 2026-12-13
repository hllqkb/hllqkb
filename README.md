<!-- DAILY:START -->
<!-- This block is rewritten every morning by .github/workflows/daily.yml; manual edits will be overwritten -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/terrain-dark.svg">
    <img src="assets/terrain.svg" width="100%" alt="Today's terrain 2026-12-13">
  </picture>
</p>
<p align="center"><sub>Today's terrain · 2026-12-13 · Autumn Plain · seeded by the date, repainted every morning &nbsp;·&nbsp; 「山重水复疑无路，柳暗花明又一村。」 陆游</sub></p>
<!-- DAILY:END -->


<h3 align="center">hllqkb</h3>
<p align="center"><sub>Ranking algorithms by trade, going deep on AI Infra</sub></p>
<p align="center"><sub>English · <a href="https://github.com/hllqkb/hllqkb/blob/main/README.zh-CN.md">简体中文</a></sub></p>

I have shipped a search ranking model to production, built RAG and agent applications, and had code merged into open-source projects with 110k+ stars combined. Now I'm going all in on one thing: making models run well on GPU clusters, a.k.a. AI Infra. I learn in public: notes on my [AI Infra learning log](https://ohtune.com/notes/), videos on [Bilibili](https://space.bilibili.com/227561303) (both in Chinese).

### AI Infra I'm digging into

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

### Merged upstream

[CLI-Anything](https://github.com/HKUDS/CLI-Anything/pull/267) <sub>73k★</sub> · [QwenPaw](https://github.com/agentscope-ai/QwenPaw/pull/4005) <sub>38k★</sub> · [KouriChat](https://github.com/KouriChat/KouriChat/pulls?q=is%3Apr+author%3Ahllqkb+is%3Amerged) <sub>3.3k★, 3 PRs</sub> · [routatic/proxy](https://github.com/routatic/proxy/pull/111) <sub>1k★</sub>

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
- [两个人10天，我们用Meshy Agent做出了《冰封平安夜》](https://hllqk.cn/article/frozen-silent-night-devlog) <sub>2026.12.02</sub>
- [十一月第四周的周记](https://hllqk.cn/article/weekly-2026-11-26) <sub>2026.11.26</sub>
- [十一月第三周的周记](https://hllqk.cn/article/weekly-2026-11-20) <sub>2026.11.20</sub>
- [我做了一个出海小站：ohtune，把录音转成能改的 MIDI](https://hllqk.cn/article/ohtune-launch) <sub>2026.11.12</sub>
- [我用 Claude Code 做了个小游戏](https://hllqk.cn/article/claude-code-game-studios-both-ends) <sub>2026.11.10</sub>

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
