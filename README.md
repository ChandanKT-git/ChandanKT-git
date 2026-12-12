# Chandan K T

**B.Tech CSE (AI/ML) · GSoC '26 Contributor @ Open Science Labs · Applied AI, ML Systems & Full-Stack**

<samp><a href="https://linkedin.com/in/chandan-k-t/">LinkedIn</a> · <a href="mailto:cktofficial24@gmail.com">Email</a> · <a href="https://github.com/ChandanKT-git">GitHub</a></samp>

Building applied AI systems, verifiable ML/RAG pipelines, and full-stack developer tools in Python and TypeScript. Focused on grounded retrieval, model explainability, calibration, and reliable backend engineering.

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/ChandanKT-git/skin-lesion-classifier">DermaAI (<code>skin-lesion-classifier</code>)</a></b> · <a href="https://dermaai.139.84.144.176.sslip.io/">Live Demo</a><br><br>
      Calibrated 7-class dermoscopy triage &amp; model-audit workstation fusing DINOv2-LoRA and ConvNeXt-Tiny (5-fold lesion-grouped CV on HAM10000, 0.943 macro ROC-AUC), with QualityGate, OOD domain gating, multi-backbone Grad-CAM consensus, and Visual RAG.<br><br>
      <code>PyTorch</code> <code>DINOv2-LoRA</code> <code>FastAPI</code> <code>Next.js 16</code> <code>SQLite WAL</code>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/ChandanKT-git/intake-weave">intake-weave</a></b><br><br>
      Local-first referral operations &amp; source-evidence review workbench. Bounded LangGraph pipeline with fail-closed source-span provenance (SHA-256, Unicode offsets, PDF/OCR bounding boxes), append-only review overlays, optional local Ollama/FAISS/PaddleOCR mode, and a 100-case benchmark.<br><br>
      <code>Python</code> <code>FastAPI</code> <code>LangGraph</code> <code>Next.js 16</code> <code>SQLite</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/ChandanKT-git/FoundryAI">FoundryAI</a></b><br><br>
      Autonomous AI software engineering platform with a 5-stage streaming pipeline (PRD → Architecture → Code → Tests → Review), multi-model routing via LiteLLM, seccomp-sandboxed test runner, live Unix-socket backend runtime, and 3-pane IDE workspace.<br><br>
      <code>JavaScript</code> <code>Node.js</code> <code>React</code> <code>LiteLLM</code> <code>Seccomp</code>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/ChandanKT-git/CA-Copilot">CA AI CoPilot (<code>CA-Copilot</code>)</a></b> · <a href="https://ca-copilot-hazel.vercel.app/">Live Demo</a><br><br>
      Two-stage Hybrid RAG (<code>bge-small-en-v1.5</code> ONNX + Okapi BM25 + RRF + cross-feature reranker) and deterministic Indian Tax Engine (AY 2025-26) for Form 16/26AS extraction, TDS discrepancy detection, and SSE Q&amp;A with Gemini/Groq failover.<br><br>
      <code>Python</code> <code>FastAPI</code> <code>React 19</code> <code>MongoDB</code> <code>AWS S3</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/ChandanKT-git/keystra">Keystra</a></b><br><br>
      CS typing and active-recall platform generating domain passages and PDF-grounded exercises via Groq + Instructor structured outputs with Langfuse observability, real-time caret telemetry, and keyboard error heatmaps.<br><br>
      <code>React 19</code> <code>FastAPI</code> <code>MongoDB</code> <code>Groq</code> <code>Langfuse</code>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/ChandanKT-git/speech-command-recognition">Speech Command Recognition</a></b><br><br>
      End-to-end PyTorch acoustic classification on Google Speech Commands v0.02 (108k recordings, 40-band MFCCs) with 7 controlled ablations (76.64% test accuracy, 0.7616 macro F1), phonetic error analysis, and a Streamlit demo.<br><br>
      <code>PyTorch</code> <code>MFCC</code> <code>Python</code> <code>Streamlit</code>
    </td>
  </tr>
</table>

---

## Open Source & Experience

- **Google Summer of Code '26 — [Open Science Labs (HiperHealth)](https://github.com/opencarestack/hph-medvision-channel)**: Built the `hph-medvision-channel` PyTorch ViT pipeline (TransformerCAM/AttentionRollout explainability, ModelRegistry, SNOMED confidence calibration, integration tests) and contributed ASGI security/CI improvements to [`hiperhealth`](https://github.com/opencarestack/hiperhealth).
- **[darnitdevorg/darnit](https://github.com/darnitdevorg/darnit)** — 5 merged PRs: Codex/OpenCode/Cursor skill installation ([#852](https://github.com/darnitdevorg/darnit/pull/852)), OSPS baseline & threat-model fixes ([#827](https://github.com/darnitdevorg/darnit/pull/827), [#899](https://github.com/darnitdevorg/darnit/pull/899)), and sieve typing/config tests ([#832](https://github.com/darnitdevorg/darnit/pull/832), [#968](https://github.com/darnitdevorg/darnit/pull/968)).
- **[kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp)** — Resolved GlobalSearch color-contrast violations to meet WCAG 2.1 AA ([#5514](https://github.com/kubernetes-sigs/headlamp/pull/5514)).
- **[gc-os-ai/pyaptamer](https://github.com/gc-os-ai/pyaptamer)** — Refactored MCTS search to Python `logging` with Ruff enforcement & dataset doc fixes ([#477](https://github.com/gc-os-ai/pyaptamer/pull/477), [#538](https://github.com/gc-os-ai/pyaptamer/pull/538)).
- **[learning-unlimited/ESP-Website](https://github.com/learning-unlimited/ESP-Website)** — Batch survey import and AdminCore test coverage ([#5149](https://github.com/learning-unlimited/ESP-Website/pull/5149), [#5110](https://github.com/learning-unlimited/ESP-Website/pull/5110)).

---

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Languages & Core** | Python, TypeScript, JavaScript, SQL, Bash, Java |
| **AI, ML & Retrieval** | PyTorch, DINOv2 / LoRA, Grad-CAM, LangGraph, Hybrid & Visual RAG (BM25 + RRF + FAISS), Instructor, Groq, Gemini, Langfuse |
| **Web & Backend** | FastAPI, Django, Next.js 16, React 19, Node.js, Tailwind CSS, WebSockets / SSE |
| **Data, Testing & Infra** | PostgreSQL, MongoDB, SQLite WAL, AWS S3, Parquet, Docker, Pytest, Playwright, Ruff |

---

## GitHub Stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=ChandanKT-git&show_icons=true&count_private=true&theme=github_dark&bg_color=00000000&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=ChandanKT-git&show_icons=true&count_private=true&theme=default&bg_color=00000000&hide_border=true" />
    <img src="https://github-readme-stats.vercel.app/api?username=ChandanKT-git&show_icons=true&count_private=true&theme=github_dark&bg_color=00000000&hide_border=true" alt="Chandan K T GitHub Stats" height="165" />
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=ChandanKT-git&layout=compact&theme=github_dark&bg_color=00000000&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=ChandanKT-git&layout=compact&theme=default&bg_color=00000000&hide_border=true" />
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ChandanKT-git&layout=compact&theme=github_dark&bg_color=00000000&hide_border=true" alt="Top Languages" height="165" />
  </picture>
</p>
