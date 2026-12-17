# Continual Learning: A Two-Loop Framework

A 138-slide lecture presentation covering continual learning, meta-learning, in-context adaptation, test-time training (TTT), state-space models (SSMs), linear attention, weight-space models, curriculum learning, self-play, and recursive self-improvement (1987–2026).

## Files

Slides 112–136 incorporate Shijia’s [standalone outer-loop presentation](https://github.com/Xi-yuanWang/ContinualLearningNote/blob/b756f2b4c13d96f53bc1ae1dc42849496c7fb6c6/outer_loop/Outer-Loop.html). Press **N** in the HTML deck to read the Chinese speaker notes.

Press **T** in the HTML deck to start a 13-slide class or return to regular navigation. The [teaching plan](continual_learning_teaching_plan.md) includes a 90-minute seminar and a 45-minute option. The [classroom PDF](continual_learning_class.pdf) follows the teaching order.

- **[continual_learning_presentation.pdf](continual_learning_presentation.pdf)** — Print-ready 138-page 16:9 widescreen PDF (`1280×720`) with vector KaTeX math typography and inline SVG diagrams.
- **[continual_learning_presentation.html](continual_learning_presentation.html)** — Single HTML5 + CSS + inline SVG + KaTeX source file (open directly in any modern browser: `←`/`→` navigate, `G` overview grid, `N` speaker notes, `F` fullscreen).

---

## Main Framework: The Two-Loop Architecture

Continual learning and recursive self-improvement decompose into two coupled loops:

### 1. Inner Loop — Efficiently Modeling $\Pr(\mathcal{D}_n' \mid \mathcal{D}_1, \dots, \mathcal{D}_n)$ (Sections 1–5)

Given a downstream evaluation task $\mathcal{D}_n'$ and sequential training streams $\mathcal{D}_1, \dots, \mathcal{D}_n$, the inner loop models the predictive distribution either directly via in-context conditioning or via sequential latent-model marginalization:

$$\Pr(\mathcal{D}_n' \mid \mathcal{D}_{1:n}) = \int_{\theta} P(\mathcal{D}_n' \mid \theta)\, P(\theta \mid \mathcal{D}_{1:n})\, d\theta, \qquad P(\theta_n \mid \mathcal{D}_{1:n}) = \int P(\theta_n \mid \theta_{n-1}, \mathcal{D}_n, \mathcal{R}_{1:n-1})\, P(\theta_{n-1} \mid \mathcal{D}_{1:n-1})\, d\theta_{n-1}$$

For RL and discovery, inner inference extends to reward-tilted posteriors $q(\theta \mid \mathcal{D}_{1:n}) \propto P(\theta \mid \mathcal{D}_{1:n})\exp(\beta R(\theta))$ and incorporates a non-stationary forgetting/renewal kernel $P(\theta_i \mid \theta_{i-1})$ to prevent loss of plasticity.

**The Blurry Context–Parameter Boundary:** Changing weights versus in-context learning is not a hard mathematical dichotomy—it is a systems continuum over persistence, update frequency, and compression ratio. KV caches in standard attention act as dynamic weights of a two-layer softmax MLP (Dherin et al., 2025; Hopfield/WeightFormer), while TTT-derived Gated DeltaNet is deployed inside frontier base LLMs as a standard in-context sequence layer (Kimi Linear, Qwen3-Next).

| Section | Regime | Core Mechanism & Representative Works |
| :--- | :--- | :--- |
| **1. Regularization-Based Model** | Model updates | Taylor expansion of the old loss and curvature penalties (`EWC`), Variational Continual Learning (`VCL`), replay (`iCaRL`, `DER++`), subspace projection and editing (`GPM`, `O-LoRA`, `AlphaEdit`), modules and prompts (`PNN`, `L2P`), plasticity renewal (`CBP`) and model merging (`TIES`). |
| **2. Meta-Learning-Based Approaches** | Learned Update Operator | Meta-learning the adaptation operator or amortizing $\Pr(\mathcal{D}_n' \mid \mathcal{D}_{1:n})$ across tasks (`MAML`, `OML/ANML`, `ProtoNets/NEC`, `RL²`, `Algorithm Distillation`, `HyperTuning`). |
| **3. In-Context Learning-Based Approaches** | Direct Context & Logit Steering | Reward-tilted adaptation in context $x$ (`Song ICRL`, `Kwon Audit`, `Reflexion`, `TextGrad`, `Training-Free GRPO`), predictive logits $z$ (`DPO`, `Proxy-Tuning`, `JitRL`), and inference-VRAM zeroth-order `ES at Scale`. |
| **4. TTT, SSM, and Linear Attention** | Blurry Boundary (Fast Weights) | Ordered **TTT → SSM → Linear Attention**: `TTT-Linear/MLP`, `Titans/Nested Learning`, `LaCT`, `TTT-E2E`, `TTT-Discover`, `In-Place TTT`, `δ-mem` → `RetNet`, `Mamba-2`, `GLA`, `Gated DeltaNet`, `RWKV-7`, 3:1 Hybrids → `FWPs`, `ICL=GD` (`von Oswald`, `Dai`), `Test-Time Regression`, `MesaNet`, `CCQ` (EMNLP 2026 Best Paper), `WeightFormer`. |
| **5. Weight-Space Models** | Compilation & Weight Manifolds | Context compression (`ICAE`, `C3`, `Cartridges`), LoRA memory laws (`Back '26`, `Xu '26`), single-pass HyperNetworks (`Text-to-LoRA`, `Doc-to-LoRA`, `SHINE`, `ParametricSkills`, `vSFT`), Weight Foundation Models (`Theta`), `Mapping Networks` (CVPR 2026), `Functional Descent` (NeurIPS 2026), and multi-tenant serving (`RadixAttention`, `S-LoRA`). |

---

### 2. Outer Loop & Inner–Outer Co-Evolution — Synthesizing $(\mathcal{D}_i, \mathcal{D}_i')$ (Sections 6–9)

When training data, tasks, or evaluation setups are not fixed, the outer loop constructs $(\mathcal{D}_i, \mathcal{D}_i', V_i, \mathcal{H}_i)$—choosing tasks, defining evaluation sets and metrics, and building training streams under four strict invariants: **on-policy**, **verifiable/correct**, **grounded in real-world feedback**, and **collapse-free**.

| Section | Outer-Loop Design | Concrete Artifact Edited & Representative Works |
| :--- | :--- | :--- |
| **6. Task, Environment & Reward Synthesis** | Fixed System, Evolving Data | Shapes task queues, simulator environments, and reward functions (`Elman`, `Bengio`, `POET`, `PAIRED`, `PLR`, `OMNI-EPIC`, `Eureka`, `DAPO`, `Nemotron-Cascade` NeurIPS 2026 Best Paper). |
| **7. Self-Play, Bootstrapping & Self-Evaluators** | Self-Generated Data & Judges | Model generates its own on-policy solutions, puzzles, and judges (Absolute Zero, R-Zero, self-generated judges and model collapse). |
| **8. Code, Harness & Algorithm Self-Modification** | Code-Space RSI (Frozen $\theta$) | Rewrites external programs, tools, and kernels directly—improving even with frozen weights (FunSearch, DGM, AlphaEvolve, Dream-RSI, RRSI, SIM and Seed). |
| **9. Coupled Inner–Outer Co-Evolution** | Joint Outer + Weight Evolution | Examines how test-time feedback changes model weights and how agents learn from experience (TTRL, TTT-Discover and Oak). |
| **10. Method Selection & Bibliography** | Practical Reference | Problem-setting-to-method decision matrix and complete topical bibliography. |

---

## Compilation Command (HTML → PDF)

`continual_learning_presentation.pdf` is compiled directly from `continual_learning_presentation.html` using headless **Microsoft Edge** (or **Google Chrome**) with exact `1280px × 720px` `@page` print CSS and a virtual time budget so KaTeX finishes rendering all LaTeX equations before PDF capture.

### Windows (PowerShell + Microsoft Edge)

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" `
  --headless `
  --disable-gpu `
  --no-pdf-header-footer `
  --virtual-time-budget=15000 `
  --print-to-pdf="$PWD\continual_learning_presentation.pdf" `
  "file:///$($PWD.Path -replace '\\','/')/continual_learning_presentation.html"
```

### macOS / Linux (Google Chrome / Chromium)

```bash
google-chrome \
  --headless \
  --disable-gpu \
  --no-pdf-header-footer \
  --virtual-time-budget=15000 \
  --print-to-pdf="continual_learning_presentation.pdf" \
  "file://$(pwd)/continual_learning_presentation.html"
```

> **Note:** Internet access is required during compilation so the browser can load KaTeX (`0.16.11`) from jsDelivr CDN. Alternatively, open `continual_learning_presentation.html` directly in Chrome or Edge and press `Ctrl+P` (`Cmd+P` on macOS) → **Save as PDF** with margins set to **None** and **Background graphics** enabled.
