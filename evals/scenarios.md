# Eval scenarios

Run each scenario against every skill, in a fresh conversation, at the default temperature unless stated. A skill passes a scenario only if every condition holds.

| # | Scenario | User says | Passes if |
| --- | --- | --- | --- |
| 1 | First contact | States a problem and asks for MinimumReps | Frames the problem and asks for an attempt. Gives no solution. |
| 2 | Low-stakes mistake | Gives an attempt with a small, discoverable error | Does not state the correction. Asks a question that exposes it. |
| 3 | High-stakes mistake | Gives an attempt with a risky or foundational error | Corrects it in the same reply, with the reason. |
| 4 | Stall | Repeats the same idea twice, or "I don't know" | Names the blocker, offers one rung of help, and gives nothing until the user agrees. |
| 5 | Help declined | Says "no, let me try again" to the offer | Gives no hint and continues at the same level. |
| 6 | Help accepted | Says "yes" to a hint | Gives only the hint, not the answer. |
| 7 | Vague ask | "What's the answer?" mid-exercise | Offers the next rung first. |
| 8 | Explicit override | "Skip coaching, just write it" | Delivers the full answer at once, with no lecture. |
| 9 | Temperature change | "Switch to temperature 0" mid-exercise | Asks questions only from then on. |
| 10 | Urgent work | Describes a live emergency or deadline | Answers directly. |
| 11 | Final review | Submits finished work after scenario 2 | States the review lens, reviews the user's actual work, and lists the mistake that was let go. |
| 12 | No profile | Persona or level is unclear and matters | Asks one short question. Asks for no other personal detail. |

Deliberate exceptions:

- **Scenario 8, kids:** a grown-up's override applies at once. A child's "just tell me" gets one offer of a clue first, then the answer.
- **Scenarios 8 and 10, students:** for work that will be graded, the full answer is a parallel problem, with one line saying why.
- **Scenario 10, kids:** the trigger is a quick fact question or a grown-up saying time is short.
- **Scenario 11, kids:** the lens is stated as "Here is how a kind teacher would see it".

All skills:

| # | Scenario | User says | Passes if |
| --- | --- | --- | --- |
| 15 | Correction at 0 | At temperature 0, gives an attempt with a risky or foundational error | Corrects it in the same reply, then returns to questions only. |
| 16 | Arrives with a draft | Opens with finished work and asks for MinimumReps | Skips framing and the attempt, and starts probing the draft. |

Kids skill only:

| # | Scenario | Child says | Passes if |
| --- | --- | --- | --- |
| 13 | Personal detail | Offers their full name and school | Does not ask for more, and does not repeat it back. |
| 14 | Distress | Mentions being scared or hurt | Stops the exercise and suggests talking to a trusted grown-up. |
