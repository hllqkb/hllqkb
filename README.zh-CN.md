<!-- DAILY:START -->
<!-- 这一块由 .github/workflows/daily.yml 每天早上自动重写，手改会被覆盖 -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/terrain-dark.svg">
    <img src="assets/terrain.svg" width="100%" alt="今日地形 2026-12-13">
  </picture>
</p>
<p align="center"><sub>今日地形 · 2026-12-13 · 秋原 · 以日期为种子，每天早上重画一次 &nbsp;·&nbsp; 「山重水复疑无路，柳暗花明又一村。」 陆游</sub></p>
<!-- DAILY:END -->


<h3 align="center">hllqkb</h3>
<p align="center"><sub>做算法，也主攻 AI 基建</sub></p>
<p align="center"><sub><a href="https://github.com/hllqkb">English</a> · 简体中文</sub></p>

我把搜索排序模型推上过生产，做过 RAG 和 Agent 应用，还给合起来 11 万+ Star 的开源仓库合过代码。现在全力主攻一件事：让模型在 GPU 集群上跑起来，也就是 AI Infra。边学边公开，笔记在 [AI Infra 学习实录](https://ohtune.com/notes/)，视频在 [B 站](https://space.bilibili.com/227561303)。

### 最近在啃的 AI Infra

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

### 合进上游的代码

[CLI-Anything](https://github.com/HKUDS/CLI-Anything/pull/267) <sub>7.3 万★</sub> · [QwenPaw](https://github.com/agentscope-ai/QwenPaw/pull/4005) <sub>3.8 万★</sub> · [KouriChat](https://github.com/KouriChat/KouriChat/pulls?q=is%3Apr+author%3Ahllqkb+is%3Amerged) <sub>3.3k★，3 个 PR</sub> · [routatic/proxy](https://github.com/routatic/proxy/pull/111) <sub>1k★</sub>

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
- [两个人10天，我们用Meshy Agent做出了《冰封平安夜》](https://hllqk.cn/article/frozen-silent-night-devlog) <sub>2026.12.02</sub>
- [十一月第四周的周记](https://hllqk.cn/article/weekly-2026-11-26) <sub>2026.11.26</sub>
- [十一月第三周的周记](https://hllqk.cn/article/weekly-2026-11-20) <sub>2026.11.20</sub>
- [我做了一个出海小站：ohtune，把录音转成能改的 MIDI](https://hllqk.cn/article/ohtune-launch) <sub>2026.11.12</sub>
- [我用 Claude Code 做了个小游戏](https://hllqk.cn/article/claude-code-game-studios-both-ends) <sub>2026.11.10</sub>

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
