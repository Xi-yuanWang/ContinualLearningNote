# Teaching continual learning

**90-minute seminar · 13 slides**

Open the [HTML lecture](continual_learning_presentation.html) and press **T** for the teaching sequence. Press **N** for speaker notes. The [classroom PDF](continual_learning_class.pdf) follows the same order and retains the full deck’s slide numbers.

| Minutes | Class pages | Full slides | Discussion |
|---|---|---|---|
| 0–10 | 1–3 | 1, 3, 4 | Define the training stream and held-out evaluations. Distinguish updating a model from choosing its next training data. |
| 10–25 | 4–5 | 10, 13 | Derive the EWC penalty from the old loss. Compare the information stored by EWC and replay. |
| 25–45 | 6–7 | 32–33 | Explain how feature overlap affects earlier predictions. Compare updates for orthogonal and overlapping features. |
| 45–60 | 8–9 | 64, 75 | Compare full sequence storage with fixed-size state. Identify the prediction error and write rate in the delta rule. |
| 60–68 | 10 | 98 | Trace how a document becomes an adapter. Design a test that isolates the contribution of the adapter. |
| 68–80 | 11–12 | 114, 126 | Identify who chooses the training data and who checks the results. Discuss how to detect shared errors in generation and evaluation. |
| 80–90 | 13 | 137 | Choose a method under a specified memory budget. Describe the evidence needed to assess adaptation and retention separately. |

## Section 1 · Regularization-Based Model

The full lecture covers regularization (10–11), replay (12–14), subspace projection and model editing (15–18), modules and prompts (19–20), plasticity renewal (21–23) and model merging (24). Slides 25–26 cover continual pretraining and compare the six branches.

For EWC, expand the old loss around its local minimum. The gradient vanishes and the constant drops out of the optimization. Retaining the diagonal of the Hessian yields a weighted penalty on parameter changes. Discuss what the diagonal approximation loses and how the original algorithm estimates curvature with diagonal Fisher information.

### Questions for the full lecture

- **Slide 11.** What does Variational Continual Learning carry forward? Its approximate distribution over weights becomes the prior for the next update.
- **Slide 14.** Ask which replay targets came from the model and which came from the data. The saved logits came from the model at storage time. The true label came from the data. The samples can differ.
- **Slides 15–18.** Stack old layer inputs as columns of X. Draw the dimensions before projecting. The left singular vectors of X are eigenvectors of XXᵀ. When a projector acts on input directions, it multiplies the weight update from the right. GPM removes protected directions. AlphaEdit selects directions that leave the protected keys unchanged, up to the numerical threshold.
- **Slide 23.** Read the utility update for one hidden unit. Identify its current activity, incoming and outgoing weights, then distinguish the instantaneous score from the running estimate.

## Optional discussion on amortized parameter updates

Use full slides 39–43 for a 15-minute extension. Start by asking what a learned optimizer produces at each step. On slides 40–41, trace the gradient into an update and then trace a conditioning signal into generated weights. Ask which computation must repeat when only the query changes.

On slide 42, separate the demonstrations used to generate an adapter from the queries used to evaluate it. On slide 43, compare each generated adapter with its corresponding baseline before looking at full multitask training. Ask what additional measurements would establish retention. Students should propose retesting earlier tasks after each update.

## Outer-loop lecture

Slides 112–136 include Shijia’s 40-minute lecture. Use the notes on each slide for the original Chinese script. The short classroom sequence uses the four designs on slide 114 and the discussion of self-evaluation on slide 126.

## Shorter option

For 45 minutes, use classroom pages 1–5 (15 minutes), 6–7 (15 minutes) and 11–13 (15 minutes).
