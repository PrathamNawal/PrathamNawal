### Hi, I'm Pratham 👋

I build the platforms that let ML and risk teams move fast — and I use agentic AI to prototype what I'm asking engineering teams to build next.

**Right now:** Senior PM, AI/ML Platform @ PayPal — backtesting and experimentation infra behind fraud, risk, and ML decisions for **400M+ consumers**, **50B+ decisions/day**. Before that, built GoKwik's risk platform from **70 → 2,500+ D2C merchants**. Started as a Data Scientist, published at ACM Multimedia (6% acceptance) before switching sides of the table.

I think the fastest way to write a good spec is to have already built a rough version of it. So alongside the day job, I ship small agentic systems end-to-end — brief, build, live deploy, honest eval — the same rigor I'd expect from any team I PM.

---

#### Platforms I've shipped

- **Simulation Platform** (PayPal) — centralized backtesting for features, models & rules; self-serve what-if analysis that replaced bespoke engineering pipelines for data scientists and risk analysts
- **Experimentation Platform** (PayPal) — spans checkout, Venmo, and merchant services; **5x'd experiment velocity** by fixing instrumentation hygiene and statistical rigor at the root
- **RTO Risk Intelligence + KwikFlows** (GoKwik) — ML risk engine and India's first no-code checkout workflow builder; **2,500+ merchants**, 80% M3 retention, validated via 50+ merchant interviews before a line of code shipped

#### Agents I've built, live, with the failure modes shown

| Project | What it does | The number that matters |
|---|---|---|
| [review-trust-agent](https://github.com/PrathamNawal/review-trust-agent) | Gathers evidence on a Yelp review for a human analyst | A newer trained model ranks filtered reviews better (AUROC 0.753 → 0.788) but finds only 8.4% of them at 87.8% accuracy, short of my 20% goal ([in review](https://github.com/PrathamNawal/review-trust-agent/pull/11), not yet live) |
| [harness2-lab](https://github.com/PrathamNawal/harness2-lab) | A support agent that rewrites its own instructions | Its self-improvement raised practice cases passed 64% → 77%, but unseen cases fell 75% → 64%, so I did not adopt the change ([write-up in review](https://github.com/PrathamNawal/harness2-lab/pull/4)) |
| [agentic-commerce-dispute-resolver](https://github.com/PrathamNawal/agentic-commerce-dispute-resolver) | 4-agent pipeline adjudicating AI-purchasing-agent disputes | Ships an explicit "what's real vs. stubbed" architecture doc |
| [olx-negotiation-copilot](https://github.com/PrathamNawal/olx-negotiation-copilot) | Multi-round negotiation agent that holds a walk-away price | Full brief → design → eval trail, not just a demo |
| [AIPMs](https://github.com/PrathamNawal/AIPMs) | 6-lab interactive course on how AI products actually work | Built for PMs who want the technical floor, not just the vibes |

Every one of these has a live link and a scorecard. No screenshots standing in for working software.

---

**Toolkit:** Platform PM (0→1, experimentation, risk/ML infra) · Python · agent orchestration · MLflow · Streamlit · Cursor AI · Claude Code

**Find me:** [Medium](https://medium.com/@prathamnawal) · [LinkedIn](https://www.linkedin.com/in/prathamnawal/) — or just try one of the agents above.
