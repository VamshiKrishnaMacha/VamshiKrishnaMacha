# Portfolio design system — cinematic engineering case studies

**Owner:** Vamshi Krishna Macha · **Version:** 1.0

This is the publishing standard for the public engineering portfolio and MSc Financial Engineering project collection. The purpose is to help a first-time reader understand a project in 30 seconds, a technical reviewer inspect the implementation in five minutes, and an interviewer explore its decisions and limitations in depth.

## 1. Visual identity

| Token | Value | Application |
|---|---|---|
| Ink | #07111F | Cinematic hero / dark diagrams |
| Slate | #14263B | Technical panels |
| Porcelain | #F4F7FB | Primary text on dark backgrounds |
| Muted | #A9BFD3 | Labels and secondary information |
| Mint | #5EEAD4 | Retrieval, inference, primary action |
| Ice | #93C5FD | Computer vision, research, infrastructure |
| Amber | #FDBA74 | Data engineering and event flow |
| Violet | #C4B5FD | Deep learning and optimization |

Use high contrast, generous spacing, a small number of meaningful colors, and clear visual hierarchy. Each project has a different subject-specific illustration, rather than reusing the same generic banner. Use platform-compatible Markdown, SVG, GIF, existing screenshots, and linked videos. Do not depend on custom JavaScript or CSS inside a README.

## 2. Narrative architecture

The public README is the product-story layer. Preserve existing useful sections, application configuration and navigation; do not discard reproducibility instructions or upstream attribution.

| Chapter | Reader question | Deliverable |
|---|---|---|
| 01 — Hero | What is this? | Concise problem-oriented headline, purpose, source/demo buttons |
| 02 — Problem | Why does it matter? | A realistic scenario and failure mode; do not invent customer impact |
| 03 — Solution | How does the project address it? | Before/after storyboard or clear conceptual demonstration |
| 04 — Mechanism | What happens inside? | Architecture/data flow, real module names, inputs and outputs |
| 05 — Evidence | What actually exists? | Real screenshot, example output, notebook or code link; provenance |
| 06 — Evaluation | How would I trust it? | Metrics with source/configuration, validation limitations |
| 07 — Engineering | What trade-offs were made? | Security, reliability, scaling, failure cases and known gaps |
| 08 — Reproduce | How can I try it? | Prerequisites, precise commands, repository tree |
| 09 — Explore | Where do I go next? | Related projects, technical documentation, terms and contact |

## 3. Visual media standard

- **Hero:** 1280 × 560 conceptual or actual imagery with a single focal point; short headline in readable text.
- **Storyboards:** use 3–4 scenes: problem, mechanism, output, interpretation. The storyboard must make sense without animation.
- **Architecture:** original SVG or Mermaid with explicit component and data-flow labels. Motion is optional and must not be necessary to understand the diagram.
- **Evidence:** real screenshots or recorded demonstrations must be clearly distinguished from simulated or illustrative imagery. Never label conceptual detection boxes as actual model inference.
- **Charts:** show units, parameter values, provenance, baseline and conditions. Mark historical results as reported and simulations as synthetic.
- **Video:** link to an existing verified video file or published demo when available. Do not promise autoplay or embed an unverified video URL. Avoid republishing private professional media.
- **Accessibility:** descriptive alt text, meaningful captions, readable type, no flashing motion. Provide textual equivalents and stable links.
- **Optimization:** prefer lightweight self-contained assets; no tracking scripts or copied corporate brand images.

## 4. Project families and media direction

| Repository / family | Problem-to-solution visual | Evidence source | Technical depth |
|---|---|---|---|
| Road Safety AI | Road scene → task routing → annotated scene → review | Existing hero.mp4, model/app files | YOLO, NMS, confidence thresholds, Docker, MLflow |
| Intelligent Road Infrastructure | Dataset → detector → comparison → inference | Existing checkpoints, documented results | CeyMo/RDD2022, IoU, mAP, validation |
| RAG LLMOps | PDF → chunks → embedding → retrieved context → answer | Existing Gradio / LangSmith screenshots, notebook | MiniLM, Chroma top-3, Groq, retrieval diagnostics |
| Spark analytics | Source entities → Parquet → joins → grouped KPIs | main.py, source modules | PySpark, columnar storage, joins, windows |
| Hospital streaming | Synthetic event → anomalies → producer → Event Hubs | Generator implementation | Kafka protocol, schemas, event-time quality |
| Financial engineering | Volatility shock → estimates → posterior → filtered state | Independent Python demo, analytical curves | ARCH/GARCH, MCMC, Kalman, uncertainty |
| Movie recommender | Selected movie → similarity scores → ranked candidates | Streamlit app and artifacts | Content-based ranking, top-k, REST integration |
| Iris and digit notebooks | Feature representation → estimator → evaluation | Notebook source and reported outputs | Classical ML, CV, regression, optimization |
| CNN educational notebook | Abstract tensors → convolution blocks → loss/evaluation | Notebook source, no personal imagery necessary | CNN, optimization, responsible AI |
| Cognifyz and Oasis internships | Business question → data → model or exploration → insight | Project notebooks | EDA, regression, classification, NLP |
| Interactive tutorials | Content → Flask rendering → execution service | Upstream source; fork attribution | Software architecture, Docker, localization |
| Profile and portfolio sites | Project discovery → source/evidence → technical detail | Links to all public projects | Recruiter navigation and evidence mapping |

## 5. Quality gates

Before publishing a change:
- Inspect current README, relevant implementation, links and assets.
- Preserve YAML front matter, existing working buttons and repository trees.
- Distinguish implemented functionality, reported outcomes, synthetic illustrations and proposed extensions.
- Do not expose API credentials, personal information from datasets or restricted coursework.
- Check paths, anchors, SVG validity, and default branch after committing; browser preview is a separate check.
- Keep complex terminology tied to evidence and explain it in plain language first.
- Do not claim hiring outcomes, production SLAs, benchmarks or certifications that are not supported.

## 6. Design references

These are design inspiration, not copied artwork or endorsements.

- [Apple](https://www.apple.com/) — focused product imagery, short headlines, clear calls to action.
- [Google AI](https://ai.google/) — separate product, build, research and responsibility information pathways.
- [GitHub README documentation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) — useful, usable project introduction.
- [GitHub formatting documentation](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) — supported image and navigation patterns.

## 7. Reusable starting point

See [CASE-STUDY-TEMPLATE.md](CASE-STUDY-TEMPLATE.md) for a structured README scaffold. The template is a guide, not a requirement to create duplicate content or fake visuals. Customize the story to the actual project.

[Back to profile](../../README.md) · [Technical project directory](../TECHNICAL-PROJECT-DIRECTORY.md)
