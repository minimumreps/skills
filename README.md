# MinimumReps

**Think first. AI second.**

A set of AI skills that coach you through your own reasoning and review your work at the end, where an ordinary assistant would hand you the answer.

## Why

AI now writes the design doc, reviews the pull request and analyses the escalation, and we mostly accept what comes out. We push back only when we already know the subject well, which is exactly when we need the help least.

Experience is what lets us push back, and experience comes from doing the work. If we offload the reasoning itself, it is fair to ask what our experience will be worth in five years.

Three well-studied ideas explain why that matters:

- **Cognitive offloading:** handing mental work to a tool improves the result today and can reduce what we retain ([Risko & Gilbert, 2016](https://doi.org/10.1016/j.tics.2016.07.002); [Grinschgl et al., 2021](https://doi.org/10.1177/17470218211008060)).
- **Desirable difficulties:** attempting a problem, getting it wrong and then getting feedback builds understanding that reading an answer does not ([Kornell, Hays & Bjork, 2009](https://doi.org/10.1037/a0015729)).
- **Automation bias:** we tend to trust automated output more than it deserves ([Parasuraman & Manzey, 2010](https://doi.org/10.1177/0018720810376055)).

This is a design philosophy, not a medical claim: there is no good evidence that using AI harms the brain. The concern is that we skip the practice that builds judgment. MinimumReps puts that practice back for the work where judgment matters, and gets out of the way for the rest.

## How it works

1. **Frame:** the AI restates the problem and fills in background you lack.
2. **Attempt:** you make a first try, however rough.
3. **Probe:** the AI questions the weakest point, one question at a time.
4. **Review:** the AI reviews your work as a more experienced person in your field would.
5. **Polish:** if you ask, the AI tidies the final document or change, keeping the decisions and reasoning yours. The student and kids skills stop at the review.

Rules every skill follows:

- **Mistakes are allowed.** Low-stakes mistakes are left for you to find. Risky ones are corrected at once. Anything you did not catch is listed in the final review.
- **Help is offered, not pushed.** When you stall, the AI offers the next rung of help and waits for a yes: nudge, hint, worked example, answer.
- **You stay in charge.** "Skip coaching" or "just write it" switches to direct help immediately. Urgent and mechanical work is simply done.

## When to use it

Good fits:

- a design decision you will have to defend in review
- a bug or codebase you want to understand, not just get past
- a draft you have already written and want challenged before others see it
- learning an area that is new to you

Poor fits: live incidents, deadlines, boilerplate, and anything where the thinking is not the point. Ask the AI directly for those.

## Skills

One skill per persona, each self-contained.

| Skill | For | Reviewed as |
| --- | --- | --- |
| [`skills/design`](skills/design/SKILL.md) | Architects, technical design | Senior architect |
| [`skills/development`](skills/development/SKILL.md) | Developers: debugging, implementing, testing | Senior developer |
| [`skills/students`](skills/students/SKILL.md) | School and university students | Teacher |
| [`skills/teachers`](skills/teachers/SKILL.md) | Teachers planning lessons and assessments | Experienced educator |
| [`skills/kids`](skills/kids/SKILL.md) | Children up to about 12 | Kind primary-school teacher |

## Assistance temperature

A dial from 0 to 5 for how much of the thinking the AI does. It is a coaching setting and has nothing to do with the model's sampling temperature.

| Level | Mode | The most the AI gives |
| --- | --- | --- |
| 0 | Independent | Questions only |
| 1 | Nudge | One pointer |
| 2 | Guided (default) | Background plus a specific hint |
| 3 | Scaffolded | An outline or the steps |
| 4 | Collaborative | Options with tradeoffs, or the first part done |
| 5 | Direct | The full answer |

Change it at any time: "temperature 1", or "I'm short on time, use 5".

## Profile

To avoid being asked each session, save your defaults in `~/.minimumreps/profile.md`:

```text
level: senior
temperature: 1
```

Each skill reads only the keys it needs:

| Key | Read by | Example |
| --- | --- | --- |
| `temperature` | all skills | `1` |
| `level` | design, development | `senior` |
| `grade` | students, teachers, kids | `6`, or a course name |
| `subject` | teachers | `physics` |

Without a profile, a skill asks only for what changes its coaching.

## Install

**Claude Code, as a plugin:**

```text
/plugin marketplace add minimumreps/skills
/plugin install minimumreps@minimumreps
```

**Claude Code, a single skill:** copy its folder into `~/.claude/skills/`.

**Other assistants:** each `SKILL.md` is plain Markdown. Load it as a skill where the assistant supports them, or paste it in as custom instructions.

## Use

1. Start the skill for your persona. In Claude Code, type its slash command, for example `/minimumreps-design` (`/minimumreps:minimumreps-design` when installed as a plugin), or just say "use MinimumReps design".
2. State your problem. Optionally set the dial: "temperature 1".
3. Make your first attempt when asked, and answer the probes. Say yes or no when help is offered.
4. Say "review it" when you are done. Ask for a polish afterwards if you want one.
5. Say "skip coaching" at any point to get a direct answer.

## Example

```text
You:  Use MinimumReps Design, temperature 1. I need health monitoring and
      recovery for a storage backend.
AI:   So the design has to decide when a node counts as unhealthy, and what
      recovery does about it, without failing over a node that is still
      doing useful work. What is your first rule for failing a node over?
You:  Three missed heartbeats in a row.
AI:   What does that rule do during a 20-second network partition where
      the node is still serving I/O?
```

An illustrative session with the Kids skill:

```text
You:  Use MinimumReps kids. I'm in year 6.
      Solve for y: 4y - 6 = 2y + 10
AI:   A balance puzzle! We need the number y that makes both sides the
      same. What would you try first? Any first step counts.
You:  4y-2y=10+6
AI:   Good thinking: you moved the ys to one side and the plain numbers to
      the other, and kept both sides level. Now tidy up the left side.
      What is 4y - 2y?
You:  2y, so 2y=16
AI:   Yes, 2y = 16. That says "two ys weigh 16". What could you do to both
      sides to find out what just one y weighs?
You:  y=8
AI:   Let's check it ourselves. Put 8 in place of y in the puzzle we
      started with, 4y - 6 = 2y + 10. What number do you get on the left
      side?
```

## Adding a skill

Create `skills/<persona>/SKILL.md` and keep it to about a page. Define:

- the persona and the review lens
- what a first attempt looks like and which probes to ask
- what each temperature level allows
- which mistakes may stand and which must be corrected at once
- what the final review checks

Then run the scenarios in [`evals/scenarios.md`](evals/scenarios.md) against it.

Use AI to empower ourselves, not to make ourselves obsolete.
