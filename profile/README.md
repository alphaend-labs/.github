<p align="center">
  <a href="https://alphaendlabs.com"><img src="https://alphaendlabs.com/favicon.svg" width="96" alt="AlphaEnd Labs" /></a>
</p>

<h1 align="center">AlphaEnd Labs</h1>
<p align="center"><b>Where noise ends, alpha begins. · 噪声的尽头，是 Alpha 的开始。</b></p>

---

**AlphaEnd Labs** is a ten-person research lab applying large language models to quantitative factor discovery — searching wide, selecting hard, and keeping only the signal that survives out of sample.
We think quant should be more open: the field advances when the tools are shared, even if the alphas aren't. So we open-source the **method**, not the results — the code, the models and the papers are public: run them and mine your own.

**AlphaEnd Labs** 是一个十人规模的研究实验室，用大语言模型做量化因子挖掘 —— 广搜索、严筛选，只保留能在样本外存活下来的信号。
我们认为量化本该更开放：工具被共享，这个领域才会往前走，哪怕 Alpha 本身不共享。所以我们**开源方法，而不是结果** —— 代码、模型和论文都公开，跑起来，挖你自己的 Alpha。

### Research · 研究
- 📄 **CoCo-Alpha** — [Paper (arXiv 2612.23219)](https://arxiv.org/abs/2612.23219) · Model on [Hugging Face](https://huggingface.co/alphaend-labs/coco-alpha-4b-1.0) / [ModelScope](https://modelscope.cn/models/alphaendlabs/coco-alpha-4b-1.0) — A single 4B agent that learns to mine alphas by interacting with the market, distilling its own histories into alpha-skills and acting as its own teacher. On unseen CSI500 seeds it keeps an annualized excess return of 0.407 (IR 3.66) out of window, where the frontier-LLM baselines turn negative.
  4B 单体智能体，在与市场的交互中学会挖 Alpha：把交互历史总结成 alpha-skills，再以此做自己的老师。CSI500 未见种子上，窗口外年化超额收益仍有 0.407（IR 3.66），前沿大模型驱动的基线都转为负值。
- 📄 **FactorLLM 1.0** — [Technical report (PDF)](https://alphaendlabs.com/assets/factorllm-1.0-technical-report.pdf) · Models on [Hugging Face](https://huggingface.co/alphaend-labs) / [ModelScope](https://modelscope.cn/organization/alphaendlabs) · [Benchmark](https://github.com/alphaend-labs/factorllm-benchmark) — Qwen3.8-27B fine-tuned for factor mining, in three variants trained on research reports, factor libraries or backtest-screened distillation. Each improves on the base in different places; none wins everywhere.
  在 Qwen3.8-27B 上微调的因子挖掘模型，三个变体分别用研报、因子库和经回测筛选的强模型蒸馏数据训练；各自在不同维度上超过基座，没有哪个全面领先。

### What we build · 我们在开发什么
- 🔁 **[alpha-loop](https://github.com/alphaend-labs/alpha-loop)** — An LLM-driven loop for factor discovery: models propose hypotheses as executable factors; only signals that pass strict gates and random controls, and hold out of sample across years, join the library — where they keep being watched for decay.
  LLM 驱动的因子挖掘闭环：模型提出假设并写成可执行因子，过严格门槛和随机对照、跨年份样本外依然成立的才入库，入库后持续监控衰减。
- 🧱 **[alpha-kernel](https://github.com/alphaend-labs/alpha-kernel)** · Apache-2.0 — A contract layer and model benchmark on top of [Qlib](https://github.com/microsoft/qlib) that makes factor and model experiments on A-share data comparable, auditable and reproducible.
  建在 Qlib 之上的契约层和模型评测台，让 A 股上的因子与模型实验可比较、可审计、可复现。

- 📊 **[factorllm-benchmark](https://github.com/alphaend-labs/factorllm-benchmark)** · Apache-2.0 — An evaluation suite for LLM factor mining: 250 Chinese questions in three tiers, scored by formula matching, an LLM judge and Qlib backtests on alpha-kernel.
  面向 LLM 因子挖掘的评测集：250 道中文题分三档，用公式匹配、LLM 评审和基于 alpha-kernel 的 Qlib 回测打分。

**Next · 接下来** — intraday factors, portfolio construction, and end-to-end execution. 日内因子、组合构建，以及端到端执行。

### Approach · 方法
- **Breadth · 广度** — The edge isn't a cleverer idea; it's covering more of the hypothesis space in the time you have. 差距不在点子更妙，而在把假设空间铺得更开、验证得更快。
- **Discipline · 纪律** — A strong backtest is table stakes; the signal must hold across periods and universes, and not restate what you already own. 回测好看只是入场券，换时段、换票池仍要成立，且不是已有信号的另一种写法。
- **Out-of-sample · 样本外** — What you look at while researching and what you judge on must stay apart. 研究时能看的数据和验收数据必须分开。

### Links
🌐 [alphaendlabs.com](https://alphaendlabs.com) · 🤗 [Hugging Face](https://huggingface.co/alphaend-labs) · 🔷 [ModelScope](https://modelscope.cn/organization/alphaendlabs) · 📦 [PyPI](https://pypi.org/org/alphaend-labs/) · ✉️ hello@alphaendlabs.com
