<p align="center">
  <img src="assets/header.svg" width="100%" alt="A terminal runs “ollama run garvit-821”, pulls the model, and asks “who are you?”. The model answers: I'm Garvit, full-stack & AI engineer, founder of stratrade.in. I build products end to end: from PostgreSQL row-level security and Edge Functions to RAG copilots and local-LLM tools." />
</p>

<p align="center">
  <a href="https://gpdev.in"><img src="assets/badge-portfolio.svg" height="30" alt="Portfolio: gpdev.in" /></a>
  <a href="https://stratrade.in"><img src="assets/badge-startup.svg" height="30" alt="Startup: stratrade.in" /></a>
  <a href="https://www.linkedin.com/in/garvit-prakash/"><img src="assets/badge-linkedin.svg" height="30" alt="LinkedIn: garvit-prakash" /></a>
  <a href="https://x.com/GarvitPrakash_"><img src="assets/badge-x.svg" height="30" alt="X: @GarvitPrakash_" /></a>
  <a href="mailto:garvitprakash82101@gmail.com"><img src="assets/badge-email.svg" height="30" alt="Email Garvit" /></a>
</p>

## 🧠 Model card

<table>
  <tr>
    <td width="36%" align="center" valign="middle">
      <img src="Loading%20-%20Kirokaze%20Pixel.gif" width="100%" alt="Pixel-art coding animation" />
      <br /><sub><i>inference preview: the model, at work</i></sub>
    </td>
    <td width="64%" valign="middle">

| Model | `Garvit-821` |
|:--|:--|
| **Developed by** | Garvit Prakash · Delhi, India (IST) |
| **Model type** | Human · full-stack & AI engineer |
| **Currently serving** | Founder & Full-Stack Engineer, [Stratrade](https://stratrade.in) (Feb 2026 –) · Tech Lead & Co-Lead, [Genesis](https://genesishacks.com) (May 2025 –) |
| **Previous checkpoint** | [gpdev.in](https://gpdev.in) studio (Aug 2024 – Oct 2026): websites for the Embassy of Senegal in India and the NCORE Foundation |
| **Pre-training** | coding since 2022 · BCA @ GGSIPU, Delhi (2026 – 2029) |
| **Activity** | 1200+ GitHub contributions in the last year |
| **Status** | 🟢 open to Software Engineering / AI internships |

</td>
  </tr>
</table>

**✅ Intended use**

- **Building** products end to end: from PostgreSQL row-level security and Edge Functions to RAG copilots and local-LLM tools.
- **Researching** whether language models induce new rules or just retrieve ones they already know ([see below](#-research)).
- **Leading** tech at Genesis, a hackathon & developer community. Co-organized Hackers Occupied Pune 2026, a 24-hour hackathon at VIT Pune.

## 📊 Evaluation results

> [!NOTE]
> Statuses are exact: live means live, in development means in development, concept means concept.

| Benchmark | Task | Stack | Status |
|:--|:--|:--|:--|
| [📈 **Stratrade**](https://stratrade.in) | Non-custodial research & paper-trading workstation for crypto, NSE/BSE, MCX, US stocks and FX, with a RAG copilot on Gemma 4 | React · TypeScript · Vite · Supabase · Razorpay | `live · paper trading` broker routing in development |
| [🧩 **Lumina**](https://marketplace.visualstudio.com/items?itemName=GarvitPrakash.lumina-ai-agent) | Local-first AI coding agent for VS Code: ghost-text completion, Cmd+K refactors, workspace RAG, automatic test-and-fix loop ([repo](https://github.com/Garvit-821/Lumina)) | TypeScript · Ollama · RAG | `published on the Marketplace` |
| [⚖️ **Legal Cortex**](https://github.com/Garvit-821/Private-Legal-Research-Agent) | Offline, privacy-first legal research & drafting for Indian law, with line-level citations | FastAPI · LangChain · Ollama · RAG · AWS S3 | `open source · in development` |
| [🔭 **OpenTrace**](https://github.com/Garvit-821/OpenTrace) | Self-hosted LLM behaviour evaluation & observability: what changed in this model, and can I ship it? | Python · FastAPI · PostgreSQL · Celery · React | `in development · PRD public` |
| [💬 **Obsidian Chat**](https://github.com/Garvit-821/Obsidian-Chat) | Real-time multi-room chat with presence, typing indicators and rate limiting | Node.js · Socket.IO · React · Prisma · SQLite | `open source` |
| [🏁 **HackHub**](https://hackhub.gpdev.in) | Hackathon management platform | | `beta · landing page` |
| [🧠 **C.O.R.E**](https://github.com/Garvit-821/C.O.R.E) | AI hiring platform: resume generator, portfolio builder, mock interviews, shortlisting | | `concept · design docs` |

## 📄 Research

> **Fluid Intelligence vs. Crystallized Priors: Quantifying the Limits of Latent Chain-of-Thought in Abstract Spatial Reasoning**<br />
> Garvit Prakash (sole author) · Department of Computer Applications, IITM · manuscript in preparation, 2026

Can a language model induce a rule it has never seen, or does it retrieve one it already knows? Under matched inference-time compute, the paper compares native chain-of-thought, program synthesis, self-refinement and iterative program repair on ConceptARC, and asks whether any advantage survives when grids grow past 20 × 20. It introduces the **Spatial Invariance Ratio**:

$$\rho_{\text{OOD}} = \frac{\text{Accuracy}(S_{\text{OOD}})}{\text{Accuracy}(S_{\text{in}})}$$

Near 1, the rule was really learned. Near 0, it was scale-specific pattern matching. Results ship with the preprint, not before.

## 🧩 Architecture

<p align="center">
  <img src="assets/architecture.svg" width="100%" alt="The Transformer diagram from Attention Is All You Need, redrawn as Garvit-821. Bottom to top: your idea, idea embedding, positional encoding (Delhi, IST), then N blocks (N = 1200+ commits a year) of multi-project attention with four heads (Stratrade, Lumina, Legal Cortex, OpenTrace), test and refactor, ship forward (React, TypeScript, Supabase, FastAPI), review and harden (RLS, AES-256-GCM, rate limits); then cut to an MVP, pick what matters, shipped product. Beside it, a config.json for Garvit821ForShipping: 4 attention heads, hidden_act execution, eos_token shipped." />
</p>

## 🧬 Training data

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,py,html,css,bash,react,vite,tailwind,threejs,nodejs,express,fastapi,supabase,postgres,sqlite,prisma,firebase,vercel,netlify,cloudflare,aws,docker,git&perline=12" alt="Core stack: TypeScript, JavaScript, Python, HTML5, CSS3, Bash, React, Vite, Tailwind CSS, Three.js, Node.js, Express, FastAPI, Supabase, PostgreSQL, SQLite, Prisma, Firebase, Vercel, Netlify, Cloudflare, AWS, Docker, Git" />
</p>

<details>
<summary><b>📂 Full corpus: every tool here is in a real project or in my research</b></summary>
<br />

| Shard | Tokens |
|:--|:--|
| `languages` | TypeScript · JavaScript · Python · SQL · HTML5 · CSS3 · Bash |
| `frontend` | React · Vite · Tailwind CSS · Three.js · GSAP · Recharts · TradingView Lightweight Charts |
| `backend` | Node.js · Express.js · FastAPI · REST APIs · WebSockets · Socket.IO · SSE · Webhooks · Supabase Edge Functions |
| `databases` | PostgreSQL (Supabase, row-level security) · SQLite · Prisma · Firebase Firestore |
| `ai-llm` | RAG · LangChain · Ollama · Embeddings · Vector search · Gemini / Gemma · AI agents · Tool calling · Prompting |
| `research` | ConceptARC / ARC-AGI evaluation · Program synthesis with sandboxed execution · Chain-of-thought & iterative self-refinement · Inference-time compute scaling · OOD generalization |
| `security` | AES-256-GCM · Row-level security · bcrypt · Rate limiting · CSP / HSTS · Telegram Bot API |
| `cloud-tools` | Vercel · Netlify · AWS S3 · Cloudflare Workers AI · Docker · Git · GitHub · pytest · n8n · Zapier |
| `held-out` | *learning, not shipped yet:* LlamaIndex · pgvector · Chroma · MongoDB · Redis · CUDA · Azure · GCP · Next.js · Flask · C++ · API gateways |

</details>

## 📈 Live telemetry

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api?username=Garvit-821&show_icons=true&bg_color=0d1117&title_color=7c3aed&icon_color=7c3aed&text_color=c9d1d9&hide_border=true&cache_seconds=0" width="49%" alt="GitHub stats for Garvit-821" />
  <img src="https://streak-stats.demolab.com?user=Garvit-821&background=0d1117&ring=7c3aed&fire=7c3aed&currStreakNum=c9d1d9&currStreakLabel=7c3aed&sideNums=c9d1d9&sideLabels=7c3aed&dates=8b949e&hide_border=true&cache_seconds=0" width="49%" alt="Contribution streak for Garvit-821" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Garvit-821&bg_color=0d1117&color=c9d1d9&title_color=7c3aed&line=7c3aed&point=7c3aed&area=true&hide_border=true&cache_seconds=0" width="100%" alt="Contribution activity graph for Garvit-821" />
</p>

## ⚠️ Limitations & biases

- **Strong bias toward shipping.** Picks a working MVP over a perfect spec, every time. Execution > perfection.
- **Allergic to vague status labels.** If it says live, it's live. If it's a concept, it says concept.
- **Context window overflow.** Side-project ideas arrive faster than they can be evicted to `~/Projects`.
- **Out of scope:** slide decks that never turn into software.

## 🔌 Get started with this model

```python
from humans import AutoBuilder

garvit = AutoBuilder.from_pretrained("Garvit-821")

garvit.generate(
    prompt="I have a bold AI idea…",
    temperature=0.7,       # creative, not chaotic
    max_new_tokens=None,   # stops when it ships
)
# → "Love it. Let's build the MVP."
```

Open to Software Engineering / AI internships, and to founders and builders with LLM-native ideas.

| Method | Endpoint | Route |
|:--|:--|:--|
| `POST` | `/hire` | [garvitprakash82101@gmail.com](mailto:garvitprakash82101@gmail.com) |
| `GET` | `/portfolio` | [gpdev.in](https://gpdev.in) |
| `GET` | `/startup` | [stratrade.in](https://stratrade.in) |
| `GET` | `/community` | [genesishacks.com](https://genesishacks.com) |
| `WS` | `/live` | [LinkedIn](https://www.linkedin.com/in/garvit-prakash/) · [X](https://x.com/GarvitPrakash_) |

## 📎 Citation

```bibtex
@misc{garvit821,
  author = {Prakash, Garvit},
  title  = {Garvit-821: An Execution-First Model for Shipping AI Products},
  url    = {https://github.com/Garvit-821},
  note   = {Founder @ Stratrade. Weights not released; collaboration is.}
}
```

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="Next-token probabilities after “let's”: build 0.62 (sampled), ship 0.31, talk 0.07. So: let's build. End of text." />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Garvit-821&label=inference%20requests%20served&color=7C3AED&style=flat" alt="Profile views" />
</p>
