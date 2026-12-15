# Teaching continual learning through a routing decision

**90 minutes · Graduate machine learning seminar · 20 slides**

I would open with a vote. “A customer support team has improved its router’s accuracy by five percentage points. Who would ship it?” Count the hands. Ask one volunteer what they would need to know before voting. Keep their question on the board until the final decision.

The class follows a fictional help desk as it adds a Returns queue. By the end, each student should be able to measure retention on unchanged cases, explain how one update can affect an old prediction, and defend a release decision with an independent test.

## Before class

Students should know dot products, gradient descent and train/test splits. Bring a board and ask students to work in pairs. Give each pair two columns headed **What changed?** and **What stayed fixed?** Add a third column, **What evidence would change your mind?**, after the first vote.

Open the [HTML deck](continual_learning_presentation.html) and press **T** to start at the title. Use the arrows to follow the 20 stops. **T** again returns to ordinary navigation at the current slide. **N** shows answers on the projected screen, so keep notes closed while pairs work. Use the [classroom PDF](continual_learning_class.pdf) for offline teaching. Its pages follow the order below and retain the full deck’s slide numbers. All ticket data are invented for the exercise.

## Run of class

| Minutes | Class pages | Full slides | What I would do |
|---|---|---|---|
| 0–6 | 1–2 | 1, 141 | Take the opening vote. Read the customer’s message aloud. Ask for the destination last month and this month. Have a pair invent a ticket that should still go to Billing. |
| 6–14 | 3–4 | 3, 4 | Draw two boxes. Put the router update in one. Put the choice of practice cases and the audit in the other. Ask students to point to the part that can change the score without changing the router. |
| 14–25 | 5–6 | 10, 142 | Ask whether the queue ID is supplied at inference. Give one side of the room all 300 tickets and the other only the 200 unchanged tickets. Let them calculate silently for one minute, then compare verdicts. |
| 25–34 | 7–8 | 11, 15 | Circle the importance weight in EWC. Compare two equal moves with weights 9 and 1. Then give pairs a replay budget of ten tickets. Ask what they would preserve if the budget fell to zero. |
| 34–45 | 9–10 | 35, 36 | Ask what OML learns before online updates. Draw the old feature vector along the horizontal axis. Have a volunteer project the new vector onto it. Ask for the change in score and whether that change helps a negative example. |
| 45–55 | 11–12 | 37, 143 | Have one student propose retraining the whole encoder. Give their partner the probe results and ask for a cheaper first test. Pause for a two-minute written answer and a short stretch. |
| 55–67 | 13–15 | 64, 75, 144 | Point to the memory state and ask what it carries forward. On the board, write +1 and then −1 for the same key. Work the two rules, repeat the correction, then ask what a false correction would do. |
| 67–73 | 16 | 98 | Trace one policy document into an adapter. Ask what happens if the document is deleted but the adapter remains loaded. Design a comparison with the adapter on and off. |
| 73–81 | 17–18 | 113, 123 | Give one partner responsibility for generating practice tickets. The other must audit the router. Ask how a shared mistake in the policy could fool both. Have them name an independent source of correct labels. |
| 81–90 | 19–20 | 139, 145 | Give pairs two minutes to choose a permitted update. Revisit the opening vote under the stated thresholds. Take two short defenses, then collect individual exit tickets. |

## Board work and answer key

### 1. Separate a policy change from forgetting

The returned headphones move from Billing to Returns. A duplicate charge on an item the customer kept stays with Billing. Ask, “If the model remembers yesterday’s answer perfectly, which customer gets sent to the wrong team?” Use that example to separate obsolete labels from genuine retention failures.

On slide 3, label the old and new training streams D₁ and D₂. Draw the independent evaluation set outside both. On slide 10, the answer set grows and no task ID arrives with the query. This is class-incremental evaluation. If only writing style changed and the queues stayed fixed, students could instead study domain shift.

### 2. Make the class disagree about the same update

| Evaluation set | Before | After | Change |
|---|---:|---:|---:|
| All 300 tickets under the new policy | 170/300 = 56.7% | 235/300 = 78.3% | +21.7 percentage points |
| Unchanged Billing and Shipping tickets | 170/200 = 85% | 145/200 = 72.5% | −12.5 percentage points |
| New Returns queue | 0/100 | 90/100 | +90 percentage points |

Calculate changes from counts before rounding. The old router could never output Returns. Both votes can be reasonable until the team defines its release criteria. If a student calls the drop “12.5% forgetting,” ask for the denominator and the baseline. The drop is 12.5 percentage points from the previous checkpoint. Peak-to-final forgetting would require the earlier peak.

For EWC, the same displacement has nine times the penalty on the more important coordinate. For replay, ask which stored labels have become stale. A returned-item example with yesterday’s label can teach exactly the wrong rule.

### 3. Connect feature overlap to the probe

Draw the old feature vector (1, 0). The new unit vector (0.6, 0.8) overlaps it by 0.6. With a fixed encoder, a bias-free linear score and a single gradient step that raises the new score by 0.4, the old score rises by 0.6 × 0.4 = 0.24. Draw (0, 1) and (1, 0) as two equally sparse alternatives. Ask which gives zero change. Only the first is orthogonal to the old vector.

On slide 143, the deployed router loses 12.5 points on the unchanged tickets. The new probe loses one point, from 92% to 91%. Ask “Could the coordinates rotate while the classes stay separable?” Yes. A fresh classifier could learn the rotated boundary. Test a refitted classifier with the encoder frozen and a matched set of output choices. Inspect mistakes going to Returns separately. A two-way probe has an easier task than a three-way router. Never train on the audit tickets.

### 4. Follow one correction into memory

Write the values in order. Ask the class to fill the last column before discussing version control.

| Rule | Start | Write +1 | Correct to −1 | Repeat −1 |
|---|---:|---:|---:|---:|
| Add each incoming value | 0 | 1 | 0 | −1 |
| Add the error, target minus current state | 0 | 1 | −1 | −1 |

With one unit key, a full write and no decay, the second rule already stores the correction after one step. Repetition adds zero error. Ask what could go wrong if the correction came from an unreliable source. Then move to slide 98. Compare a clean session with the old adapter, a clean session without it and a clean session with the revised adapter. Keep the base model and test questions fixed.

### 5. Close the two loops

One group creates a pair of practice tickets that differ only in whether the item was returned. A second group checks fresh cases against the policy and the actual resolution. Ask why the same generator should not supply all of the test labels. A mistaken rule can make its practice examples and answer key agree.

**Exit ticket.** Write three sentences. Would you release? What would you change without retaining raw tickets? Who would check it, on what data?

**Sample answer.** “I would hold the release because 72.5% falls below the 80% retention threshold, even though Returns reaches 90% against a target of 85%. I would try a versioned policy instruction with synthetic examples contrasting duplicate charges and returns. An independent reviewer should check fresh resolved cases from all queues against both thresholds.”

Award one point for each sentence that answers its question with evidence. A student who recommends release based on the overall score should revisit slide 142. On the current set, 160 correct unchanged routes would meet the threshold, so the gap is 15 tickets. Use a fresh audit for the next release decision.

## If time changes

For 45 minutes, use classroom PDF pages 1–6 (12 minutes), 9–12 (15 minutes), 15 (6 minutes) and 17–20 (12 minutes). Skip the derivation of the memory rule and work the scalar example directly.

For a follow-up seminar, assign one section per pair. Choose replay and projection (14–19), in-context feedback (49–52), sequence memory (74–81), adapters (93–100) or evaluator design (122–126). Each pair must say what persists, identify a likely failure on the ticket example and propose a test that would expose it.

