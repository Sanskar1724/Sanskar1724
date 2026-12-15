<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/wallpaper.svg?v=24681944" width="100%" alt="Sanskar Chandawar, a student coding on a hilltop under a starry twilight sky"/>

<p align="center">
I'm an enthusiastic developer who loves exploring new technologies, solving problems, and turning ideas into reality.
I'm passionate about <b>Data Engineering</b>, <b>AI/LLMs</b>, and <b>software development</b>, always experimenting with new tools and pushing myself to become a better engineer.
I believe in learning by building, improving through challenges, and creating technology that makes a real-world impact.
</p>

<p align="center">
<a href="https://www.linkedin.com/in/sanskar-chandawar"><img src="https://img.shields.io/badge/LinkedIn-connect-38bdf8?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=08111f" alt="LinkedIn"/></a>
<a href="https://x.com/Sankiyy17"><img src="https://img.shields.io/badge/X-follow-e2e8f0?style=for-the-badge&logo=x&logoColor=white&labelColor=08111f" alt="X (Twitter)"/></a>
<a href="https://forgeaistudio.vercel.app"><img src="https://img.shields.io/badge/Forge_AI_Studio-visit-a78bfa?style=for-the-badge&labelColor=08111f" alt="Forge AI Studio"/></a>
<a href="mailto:sanskarchandawar3@gmail.com"><img src="https://img.shields.io/badge/Email-say_hi-34d399?style=for-the-badge&logo=gmail&logoColor=white&labelColor=08111f" alt="Email"/></a>
<img src="https://komarev.com/ghpvc/?username=Sanskar1724&label=Profile%20views&color=fb923c&style=for-the-badge" alt="Profile views"/>
</p>

<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/stats.svg?v=2e9c2e73" width="100%" alt="9 open-source pull requests (5 merged, 4 in review), 4 live demos, 11 public datasets benchmarked, 1 research paper"/>

<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/h-projects.svg?v=9f4b4395" width="100%" alt="Projects"/>

<table>
<tr>
<td width="50%" valign="top">
<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/social/card-finsight.svg?v=d37eb4db" width="100%" alt="FinSight AI dashboard and grounded assistant"/>
<h3><a href="https://github.com/Sanskar1724/FinSight_AI">FinSight AI</a></h3>

A personal finance workspace for India where the AI calculates first and writes second.

🔬 **Research** on five public benchmarks
- Computing with code lifts **FinQA from 48.7% to 71.0%**; 82.6% correct when two methods agree
- Routing with bge-m3 reaches **93.4% on Banking77** (vs 65.5%)
- Retrieval scores **nDCG@10 0.410 on FiQA** (vs 0.236 for BM25)

<details><summary>Memory and agent results</summary>

- Conversation memory lifts ConvFinQA follow-ups from 48% to 63% and doubles fully correct conversations (21% → 42%)
- Router + specialists match one agent on TAT-QA (43.3% vs 46.3%, within noise) with 22% fewer tokens

</details>

🏭 **Engineering:** `Decimal` finance engine, rate-limited auth, migrations, 77 tests, CI for lint, types, and build.

`React 19` `TypeScript` `FastAPI` `PostgreSQL` `PWA`
</td>
<td width="50%" valign="top">
<a href="https://paytrust-rssd.onrender.com"><img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/social/card-paytrust.svg?v=85b049a9" width="100%" alt="PayTrust AI, the permission layer for agentic commerce, live demo"/></a>
<h3><a href="https://github.com/Sanskar1724/PayTrust_AI">PayTrust AI</a></h3>

The permission layer for **agentic commerce**: before an AI agent pays, it answers `ALLOW`, `ASK_USER`, or `DENY`. ▶ [**Live demo**](https://paytrust-rssd.onrender.com)

🛒 **Agentic commerce**, end to end
- Agents ask first through an **MCP server** or the Python SDK; spending rules act as the user's mandate
- Tested end to end in **Razorpay test mode**: decision → order → paid, with verified webhooks

<details><summary>Security and the fraud model</summary>

- Closed merchant-name spoofing and callback SSRF; every approval re-checks the mandate, so a revoked agent can't be approved
- Advisory fraud model on IEEE-CIS: **ROC-AUC 0.842, recall 0.823** on a time-based split. Precision is 9%, which is why it advises and never decides alone

</details>

🏭 **Engineering:** deterministic policy engine with the LLM advisory-only, outbox jobs with retries, HMAC-verified idempotent webhooks, 240+ tests in CI.

`Python` `FastAPI` `React` `PostgreSQL` `MCP` `Razorpay`
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://huggingface.co/spaces/EquilStable/MarginGraph"><img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/social/card-margingraph.svg?v=d17ae0ba" width="100%" alt="MarginGraph, live demo"/></a>
<h3><a href="https://github.com/Sanskar1724/MarginGraph">MarginGraph</a></h3>

Recommends add-ons that customers will buy and that keep the retailer profitable.

🔬 **Research** on five real retail datasets
- LightGBM hits **38.1% Hit@10** on 4,480 UCI baskets and holds up on Ta Feng, Dunnhumby, and Instacart
- A 30-day checkout replay earns **+24% add-on profit** over the ranker alone, with 0 margin-floor breaks vs 164
- 📄 Written up as a 19-page preprint: [*Margin-Aware, Constrained Recommendation of Checkout Add-Ons*](https://github.com/Sanskar1724/MarginGraph/blob/main/paper/main.pdf)

<details><summary>Per-dataset results and caveats</summary>

- Ta Feng +8.3 pts, Dunnhumby +9.8, Instacart +4.1 (once past purchases fill the pool first), a tie on small Olist
- +19% profit across 5 seeds; cost and stock are simulated
- LLM rankers were tested and documented as a no-go

</details>

🏭 **Engineering:** MILP optimizer enforces a 15% margin floor, served through FastAPI with CI at p50 22 ms.

`Python` `LightGBM` `PuLP` `FastAPI` `Gradio`
</td>
<td width="50%" valign="top">
<a href="https://campus-ops-chi.vercel.app"><img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/social/card-campusops.svg?v=2464705a" width="100%" alt="CampusOps, live demo"/></a>
<h3><a href="https://github.com/Sanskar1724/CampusOps">CampusOps</a></h3>

An academic agent that reads college email, timetables, and documents, then answers on web, Telegram, and email.

🔬 **Retrieval**
- **Hybrid search** (embeddings + keywords) over PDFs, photos, and spreadsheets
- **Vision OCR** turns timetable photos and portal PDFs into searchable records

🏭 **Engineering:** one agent core for every channel, deterministic LLM fallback, JWT auth, Docker, 62 tests.

`Python` `FastAPI` `Next.js` `PostgreSQL` `pgvector`
</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/h-opensource.svg?v=c153eaf8" width="100%" alt="Open source"/>

Code I've contributed to widely used AI and data projects, reviewed by their maintainers.

| | Project | What I built | Status |
|:---:|---|---|---|
| <img src="https://github.com/Nixtla.png?size=80" width="40" height="40" alt="Nixtla"/> | **[NeuralForecast](https://github.com/Nixtla/neuralforecast)**<br><sub>Nixtla deep-learning forecasting · 4.3k ★</sub> | Made in-sample forecasting about 6x faster (500 series: 3.33 s → 0.56 s) by predicting series of the same length in one batch instead of one at a time, with identical outputs and a regression test. | ✅ **Merged**<br>[#1794](https://github.com/Nixtla/neuralforecast/pull/1794)<br>🚀 Shipped in [v3.4.1](https://github.com/Nixtla/neuralforecast/releases/tag/v3.4.1) |
| <img src="https://github.com/HKUDS.png?size=80" width="40" height="40" alt="HKUDS"/> | **[LightRAG](https://github.com/HKUDS/LightRAG)**<br><sub>Graph-based RAG framework · 40.8k ★</sub> | Made documents built from your own chunks self-describing: the stored document now keeps the exact chunk set and the settings to split it back, chunks can only be added to documents created this way (not to uploaded files), and a rolled-back edit leaves no trace. Implements the maintainer's design in #3873, with 11 new or extended tests. | ✅ **Merged**<br>[#4843](https://github.com/HKUDS/LightRAG/pull/4843) |
| <img src="https://github.com/docling-project.png?size=80" width="40" height="40" alt="docling-project"/> | **[Docling](https://github.com/docling-project/docling)**<br><sub>Document conversion for AI · 70.9k ★</sub> | Made Excel Accounting and non-dollar currency formats (€, £, ₹ and locale tags) render the way Excel shows them instead of as raw numbers, and patched a missing separator in openpyxl's built-in Accounting format. | ✅ **Merged**<br>[#5534](https://github.com/docling-project/docling/pull/5534) |
| <img src="https://github.com/HKUDS.png?size=80" width="40" height="40" alt="HKUDS"/> | **[LightRAG](https://github.com/HKUDS/LightRAG)**<br><sub>Graph-based RAG framework · 40.8k ★</sub> | Fixed table chunking for RAG: when a large HTML table is split at row boundaries, merged (`rowspan`) cells are now carried into every chunk, so later rows keep their columns. Hardened against malformed and hostile HTML over four review rounds with the maintainer. | ✅ **Merged**<br>[#4610](https://github.com/HKUDS/LightRAG/pull/4610) |
| <img src="https://github.com/UKGovernmentBEIS.png?size=80" width="40" height="40" alt="UKGovernmentBEIS"/> | **[Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai)**<br><sub>UK AI Security Institute's LLM evaluation framework</sub> | Made the log-analysis dataframes (`samples_df`, `messages_df`, `events_df`) ready for pandas 3 and 4 by removing a deprecated in-place call, with a regression test for serial and parallel runs. | ✅ **Merged**<br>[#6383](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6383) |

<details>
<summary><b>🔍 In review: 4 pull requests</b> (click to expand)</summary>

| | Project | What I built | Status |
|:---:|---|---|---|
| <img src="https://github.com/huggingface.png?size=80" width="40" height="40" alt="huggingface"/> | **[🤗 Transformers](https://github.com/huggingface/transformers)**<br><sub>Hugging Face · 169k ★</sub> | Ported **FlexGlue**, a new image keypoint-matching model: config, model, two image processors, weight conversion, docs and 184 tests (~3.5k lines). It matches the original model to within 0.00012 px. | 🔍 In review<br>[#50777](https://github.com/huggingface/transformers/pull/50777) |
| <img src="https://github.com/hiyouga.png?size=80" width="40" height="40" alt="hiyouga"/> | **[LlamaFactory](https://github.com/hiyouga/LlamaFactory)**<br><sub>LLM fine-tuning framework · 76k ★</sub> | Added live training telemetry to the new v1 trainer: elapsed and remaining time, seconds per step and tokens per second in every log entry, plus a saved end-of-run summary, so runs and hardware setups can be compared automatically. Unit and end-to-end tests included. | 🔍 In review<br>[#11001](https://github.com/hiyouga/LlamaFactory/pull/11001) |
| <img src="https://github.com/Eventual-Inc.png?size=80" width="40" height="40" alt="Eventual-Inc"/> | **[Daft](https://github.com/Eventual-Inc/Daft)**<br><sub>Distributed DataFrame engine · 5.8k ★</sub> | Added an Arrow-native **ADBC** backend to `read_sql` and `write_sql` for PostgreSQL and SQLite, tested on the local and Ray runners. | 🔍 In review<br>[#7710](https://github.com/Eventual-Inc/Daft/pull/7710), [#7711](https://github.com/Eventual-Inc/Daft/pull/7711) |

</details>

<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/h-recognition.svg?v=d18ad0e2" width="100%" alt="Recognition"/>

🏛️ **Member of the [ETH Zurich Computer Vision and Geometry Lab](https://huggingface.co/ETH-CVG) organization on Hugging Face.** The FlexGlue authors invited me after my Transformers port.

🤝 **Built a LightRAG fix together with maintainer [danielaskdd](https://github.com/danielaskdd)**, who added commits to my PR before merging it ([#4610](https://github.com/HKUDS/LightRAG/pull/4610)).

<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/h-stack.svg?v=31bd3636" width="100%" alt="Skills"/>

<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/skills.svg?v=f90c0608" width="100%" alt="Skills: LLM evals, RAG, LLM APIs, PyTorch, LightGBM, PySpark, Databricks, Python, TypeScript, React, FastAPI, Docker and more"/>

<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/h-explore.svg?v=643ca70f" width="100%" alt="Exploring next"/>

<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/explorations.svg?v=f6349058" width="100%" alt="Exploring next: agent orchestration, agentic systems, Apache Iceberg, agentic commerce"/>

<img src="https://raw.githubusercontent.com/Sanskar1724/Sanskar1724/main/assets/h-activity.svg?v=9f6ff0e5" width="100%" alt="Activity"/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-3d-contrib/profile-night-rainbow.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="profile-3d-contrib/profile-green-animate.svg"/>
  <img src="profile-3d-contrib/profile-night-rainbow.svg" width="100%" alt="GitHub contribution graph"/>
</picture>
