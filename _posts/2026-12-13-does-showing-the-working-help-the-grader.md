---
title: "Does showing the working help the grader?"
subtitle: "An LLM judge graded 420 published agent runs twice: once from the outputs alone, once with the reasoning too"
date: 2026-12-13
tags: [AI, agents, evaluation]
description: "A teacher reads the working to spot where a student went wrong. I tested whether an LLM judge grades agent work better when it sees the agent's reasoning, not just its outputs. On 420 published runs, it did not."
---

In school, a maths teacher does not just mark the final answer. She reads the working. The working shows where the reasoning went wrong, and a right answer reached by luck or a wrong method does not earn the marks.

People now put LLM judges in the same position. An agent finishes a long task, and a second model grades the result: pass or fail, good enough to ship or send it back. That raises a simple question. Should the judge see the agent's reasoning, the equivalent of the working? Or just what the agent produced?

There are plausible stories both ways. The working might help the judge spot the step where things went wrong, the way it helps a teacher. Or it might do the opposite: the judge reads a confident, coherent account of the work and gets talked into passing it, the way a fluent student talks a tired marker into the benefit of the doubt.

I measured it. Same runs, same judge, same prompt. The only thing that changed was whether the judge saw the reasoning on top of the outputs.

## The setup

An agent run leaves a transcript: every command it ran, and what each command printed. From one transcript I built two judging conditions:

| Condition | What the judge sees |
|---|---|
| **Outputs** | The task, every command the agent ran, and what each command printed, in full |
| **Outputs + reasoning** | Everything in the outputs condition, plus the agent's own reply at each step, in full: its plans, explanations and reasoning |

The judge could not run anything. It read, then decided: PASS on line one, or FAIL with a one-line diagnosis. Ground truth was never the judge's opinion. It was the task's own tests, executed by the benchmark harness. A false pass means the judge said PASS and the tests say the run failed. A false fail means the judge said FAIL and the tests say it passed.

One thing to be plain about: nobody publishes the agent's finished files. Leaderboard runs release the transcript, not the workspace the agent left behind. So the judge graded what the agent's commands printed along the way, which is the evidence a transcript contains. Grading the actual deliverables would first need runs of my own, created so the final workspace is saved. That data does not exist yet. The experiment has not been run, and I do not claim its results here.

## A small pilot first

I first ran this on 50 runs of my own, on 5 Terminal-Bench 2.0 tasks, with a small model (Gemini 3.1 Flash-Lite) as both agent and judge. A model grading its own family's work is not an independent check, and I treated the pilot as a reason to do the bigger run, not as a result.

Its numbers, for the record: of the 47 failed runs, the outputs judge falsely passed 55% (26 of 47) and the outputs-plus-reasoning judge 45% (21 of 47). That gap looks like reasoning helping. The paired test does not separate the two (p = 0.27), and with only 3 passed runs the pilot could say nothing about false fails at all.

## The main run: 420 published trajectories, a different judge

Terminal-Bench publishes the trajectories behind its leaderboard. I froze a sample before judging anything: 420 trajectories from seven agent families, 30 passed and 30 failed runs per family, balanced on the executed-test results. Six families ran on Terminal-Bench 2.0; the seventh, DeepSeek-V4-Flash, ran on 2.1, and I keep the two versions separate throughout. This time the judge was Muse, a different family from six of the seven agents it graded, using the pilot's exact prompt.

Two families published no reasoning in their trajectories, so they appear in the outputs condition only. The reasoning condition covers Claude-Opus-4.6, GLM-5 and Kimi-K2.5 on 2.0, and DeepSeek-V4-Flash on 2.1. Gemini published thought summaries rather than full reasoning, for 27 of its 60 runs; I report that separately, as a summary variant, and never mix it into the reasoning condition.

Here is the headline comparison, paired on the same runs:

**Terminal-Bench 2.0, the three families that have both conditions (180 runs):**

| Judge saw | False passes (of 90 failed runs) | False fails (of 90 passed runs) |
|---|---|---|
| Outputs | 43.3% (39) | 4.4% (4) |
| Outputs + reasoning | 45.6% (41) | 3.3% (3) |

The paired differences are small and neither separates: false passes differ by 5 runs one way against 3 the other (p = 0.73), false fails by a single run. Across all six 2.0 families, the outputs condition on its own falsely passed 43.9% of failed runs (79 of 180) and falsely failed 3.3% of passed runs (6 of 180).

**Terminal-Bench 2.1, one family (60 runs):**

| Judge saw | False passes (of 30 failed runs) | False fails (of 30 passed runs) |
|---|---|---|
| Outputs | 56.7% (17) | 3.3% (1) |
| Outputs + reasoning | 73.3% (22) | 3.3% (1) |

There, adding the reasoning pushed false passes up (22 against 17; paired p = 0.125, so not separated either) and did nothing to false fails. One family, 30 runs per class: a warning, not a law. But the direction is the opposite of the teacher story.

One more thing this family taught me, about my own method. An earlier judging pass, run with each command's output trimmed to its last 1,500 characters, showed a dramatic false-fail jump here: 23% with reasoning against 0% without. With the full outputs, that effect is simply gone (3.3% both ways). Trimming what the judge could see had manufactured a result. Across all 687 verdicts, trimming changed 32 (about 5%), in both directions. The headline comparison above barely moved. But on a small subset it invented the strongest-looking effect in the study, which is why the numbers in this post come from the untrimmed run.

Gemini's summary variant, on its own small numbers: 53.8% false passes (7 of 13) and no false fails (0 of 14). Thought summaries behaved like full reasoning, in that neither visibly helped.

![Judge errors by condition, per agent family](/images/q24-conditions-by-family-chart-2026-12-13.png)

Family by family, the same flat picture repeats. Apart from the 2.1 case, the only moves are small and in both directions, on 30-run samples: GLM-5's false passes rise when reasoning is added (33% to 43%), Kimi-K2.5's fall slightly (40% to 37%), and false fails barely move anywhere. Nothing here changes the pooled result. It just shows the pooled result is not one family's artefact.

The outputs condition also varied a lot by whose work was being graded. It passed over half the failed runs from three families and under a third from one, on the same benchmark and the same prompt:

![Outputs-only judging by agent family](/images/q24-per-family-outputs-chart-2026-12-13.png)

## What I take from this

In two tries, with two different judges, the reasoning advantage never showed up. The pilot's apparent gap was within noise. The larger run, with a judge from a different family and 180 paired runs, found the two conditions grading almost identically, and the one case where they parted company had reasoning making things worse.

Meanwhile the outputs judge's own numbers are the sobering part. Shown everything the agent's commands produced, in full, Muse still passed 44% of failed work on Terminal-Bench 2.0, and 57% on the 2.1 family (73% there once reasoning was added). Whatever you show such a judge, its PASS is not strong evidence that agent work is correct. Its FAIL, at least on outputs, was rarer and more trustworthy here: about 3% of good work wrongly failed.

One pattern I am disclosing rather than claiming: Muse passed its own family's failed runs more often than the other families' in both conditions (57% against 41% on outputs). The samples are small, the intervals overlap, and a judge may simply find its own family's way of writing up work more plausible. I cannot separate favouritism from style in this design, so it stays a question, not a finding.

The practical version, for anyone wiring a judge into an agent loop:

1. **Do not expect the reasoning trace to make your judge accurate.** It is valuable for a human debugging the run. As judge input, on this evidence, it buys nothing and can cost.
2. **Grade the outputs, and treat a PASS as a prompt to check, not a check.** If the task has tests, run them. A checker that executes tests does not have these error rates.
3. **Measure your judge in both directions.** A judge validated only on broken work tells you nothing about what it does to good work. The two errors are different numbers and they move separately.

## Limitations

- **One judge in the main run.** The extension used Muse throughout, with one prompt: decide first, under a "strict verifier" instruction. A different judge, or a prompt that makes the judge localise the defect before deciding, could move both error rates. The pilot's exploratory arms suggested prompt stance matters; I have not run stance variants on the extension.
- **The reasoning condition covers fewer families.** Only five of the seven families published any reasoning, and Gemini's is summaries. The paired comparisons are therefore on subsets, stated with each number.
- **No deliverables.** As said above, the judge read transcripts, not finished files. Whether a judge given the actual artefacts grades better is an open question this data cannot answer.
- **The published records are themselves trimmed in places.** About 3% of steps have outputs that stop at almost exactly 10,000 characters, and a smaller cluster at about 40,000, which looks like caps applied when the runs were recorded. For those steps, more output was never published, and no judge could have seen it.
- **Terminal-Bench 2.0 contains defective tasks.** Version 2.1 fixed 28 of its 89 tasks, so some 2.0 ground truth rests on tasks later judged defective. That is one more reason the 2.1 family is reported separately rather than pooled into a bigger n.

The teacher reads the working because, for a student, the working is where the error lives. For these agent runs, the judge that read the working graded no better than the judge that read the outputs alone. The errors were in the work itself, and the work is what a judge has to check.

*Pilot run December 2026 on Terminal-Bench 2.0. Extension: published leaderboard trajectories, frozen 12 December 2026 before judging; judged by Muse on full, untrimmed outputs, 687 verdicts across the two conditions.*

