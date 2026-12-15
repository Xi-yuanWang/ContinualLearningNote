# Continual Learning: A Two-Loop Framework (1987–2026)
**Companion Guide to the 145-Slide Lecture Deck**

- **PDF Slides:** [continual_learning_presentation.pdf](continual_learning_presentation.pdf) (145 pages, 16:9 widescreen)
- **Interactive HTML Source:** [continual_learning_presentation.html](continual_learning_presentation.html)

---

## 1. The Two-Loop Framework (Slides 3–4)

1. **Inner Loop — Modeling $\Pr(\mathcal{D}_n' \mid \mathcal{D}_1, \dots, \mathcal{D}_n)$ (Sections 1–5):**
   - Spans direct predictive / in-context modeling $\Pr(\mathcal{D}_n' \mid \mathcal{D}_{1:n})$ through sequential parametric filtering $\int P(\mathcal{D}_n' \mid \theta) P(\theta \mid \mathcal{D}_{1:n})\,d\theta$, reward tilting $q(\theta)\propto P(\theta\mid\mathcal{D}_{1:n})\exp(\beta R(\theta))$, and non-stationary forgetting/renewal kernels $P(\theta_i\mid\theta_{i-1})$.
   - **Blurry Context–Parameter Boundary:** KV caches act as weights of a dynamic 2-layer softmax MLP (`Dherin et al. '25`, `Hopfield`, `WeightFormer`), while TTT-derived `Gated DeltaNet` runs inside base LLMs as standard ICL (`Kimi Linear`, `Qwen3-Next`, `Nested Learning`).

2. **Outer Loop & Inner–Outer Co-Evolution (Sections 6–9):**
   - **Section 6 · Task, Environment & Reward Synthesis:** Fixed learner/trainer; outer loop constructs problem queues, executable simulator environments, and reward functions (`Bengio`, `PAIRED`, `PLR`, `OMNI-EPIC`, `Eureka`, `DAPO`, `Nemotron-Cascade`).
   - **Section 7 · Self-Play, Bootstrapping & Self-Evaluators:** Model generates its own on-policy solutions, puzzles, and judges $(\mathcal{D}_i, \mathcal{D}_i')$ (`AlphaZero`, `STaR`, `ReST-EM`, `Self-Rewarding LMs`, `Self-Taught Evaluators`, `Model Collapse`, `Voyager`, `AZR`, `R-Zero`).
   - **Section 8 · Code, Harness & Algorithm Self-Modification:** Rewrites external programs, tools, and kernels (`agent.py`, FlashAttention) directly—improving even with frozen weights $\theta$ (`Gödel Machine`, `FunSearch`, `ADAS`, `Darwin Gödel Machine`, `AlphaEvolve`, `SIM/CPE`).
   - **Section 9 · Coupled Inner–Outer Co-Evolution:** Jointly optimizes outer test-time search, consensus, self-edits, or verbal critiques *and* inner parameter updates $\theta$ (`TTRL`, `TTT-Discover`, `Oak`, `SEAL`, `ParametricSkills`, `vSFT`, `Hope`).

---

## 2. Lecture Structure (145 Slides Total)

- **Slides 1–7** cover motivation, the problem setting, the two-loop framework, course structure and historical foundations.
- **Inner Loop (Sections 1–5):**
  - **1. Regularization-Based Approaches** (Slides 8–29)
  - **2. Meta-Learning-Based Approaches** (Slides 30–45)
    - Slides 35–37 connect OML and ANML to feature overlap and linear probing. Ask why two equally sparse inputs can produce different updates. Then compare the original classifier and a fresh probe against their own baselines.
  - **3. In-Context Learning-Based Approaches** (Slides 46–62)
  - **4. TTT, SSM, and Linear Attention** (Slides 63–85, ordered **TTT → SSM → Linear Attention**)
  - **5. Weight-Space Models** (Slides 86–111)
- **Outer Loop & Co-Evolution (Sections 6–9):**
  - **Opening & Four-Design Taxonomy** (Slides 112–113)
  - **6. Task, Environment & Reward Synthesis** (Slides 114–121)
  - **7. Self-Play, Bootstrapping & Self-Evaluators** (Slides 122–126)
  - **8. Code, Harness & Algorithm Self-Modification** (Slides 127–133)
  - **9. Coupled Inner–Outer Co-Evolution** (Slides 134–137)
  - **Sections 6–9 Synthesis** (Slide 138)
- **Reference (Section 10):**
  - **10. Method Selection Matrix & Complete Bibliography** (Slides 139–140)
- **Exercises (slides 141–145)** follow a support ticket router through a policy change. See the [teaching plan](continual_learning_teaching_plan.md) for the classroom sequence and worked answers.
