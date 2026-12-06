# Report

This file is written by `p3 report --write` (p3 0.2.0, 2026-11-23 14:27 UTC). Do not edit it by hand: it is written again whenever new runs are scored.

## Results on agent-architecture

Scored full runs (quick runs and --only runs left out); each cell is the mean over the runs, with the range in brackets.

### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 1.00 | 0 | 0.68 (0.65-0.69) | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.44 (0.33-0.50) |
| `c1-skills` | 1 | 1.00 | 0 | 0.73 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.67 |
| `c2-review` | 1 | 1.00 | 0 | 0.90 | 0 | 0.00 | - | - | 1.00 | 0.00 | 1.00 | 0 | 0.50 |
| `c3-split` | 1 | 1.00 | 0 | 0.87 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.33 |
| `final` | 2 | 1.00 | 0 | 0.89 (0.88-0.90) | 0 | 1.00 | 0 | 0 | 0.92 | 0.00 | 0.90 (0.80-1.00) | 0 | 0.58 (0.50-0.67) |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 562.0k (460.9k-668.3k) | 27.6k (24.7k-31.7k) | 2.6 (2.5-2.7) | 1 (0-2) | 0.56 (0.54-0.61) |
| `c1-skills` | 1 | 1.51M | 47.5k | 4.5 | 3 | 0.89 |
| `c2-review` | 1 | 3.02M | 109.9k | 10.5 | 4 | 2.21 |
| `c3-split` | 1 | 3.69M | 166.0k | 17.4 | 7 | 3.41 |
| `final` | 2 | 3.12M (2.65M-3.60M) | 135.7k (125.7k-145.7k) | 13.9 (12.6-15.3) | 6 | 2.52 (2.30-2.75) |

### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 134.8k (132.9k-136.9k) | 4.9k (4.5k-5.2k) | 0.6 (0.6-0.7) | 0 | 0.17 (0.17-0.18) |
| `c1-skills` | 1 | 136.2k | 6.2k | 0.8 | 0 | 0.19 |
| `c2-review` | 1 | 266.5k | 16.3k | 1.9 | 2 | 0.37 |
| `c3-split` | 1 | 516.6k | 23.2k | 2.7 | 2 | 0.51 |
| `final` | 2 | 462.0k (375.7k-548.2k) | 23.4k (18.2k-28.7k) | 2.7 (2.1-3.3) | 1.5 (1-2) | 0.49 (0.40-0.58) |

### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 257.7k (233.5k-270.9k) | 6.6k (6.4k-6.7k) | 0.8 (0.7-0.8) | 0 | 0.32 (0.31-0.32) |
| `c1-skills` | 1 | 460.0k | 12.4k | 1.4 | 0 | 0.41 |
| `c2-review` | 1 | 2.00M | 55.6k | 5.3 | 8 | 1.38 |
| `c3-split` | 1 | 1.34M | 45.2k | 4.4 | 6 | 0.97 |
| `final` | 2 | 1.49M (1.45M-1.53M) | 45.4k (43.8k-47.1k) | 4.7 (4.5-4.8) | 6 | 1.23 (1.22-1.24) |

### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 587.2k (546.5k-627.2k) | 10.3k (9.5k-11.2k) | 1.5 (1.4-1.5) | 0 | 0.70 (0.69-0.71) |
| `c1-skills` | 1 | 752.6k | 12.3k | 1.6 | 1 | 0.58 |
| `c2-review` | 1 | 748.7k | 12.3k | 1.6 | 1 | 0.60 |
| `c3-split` | 1 | 788.2k | 11.4k | 1.5 | 1 | 0.61 |
| `final` | 2 | 782.4k (743.0k-821.8k) | 11.4k (10.6k-12.1k) | 1.6 (1.5-1.7) | 0.5 (0-1) | 0.61 (0.60-0.63) |

### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 1.54M (1.50M-1.62M) | 49.5k (47.0k-53.6k) | 5.4 (5.2-5.6) | 1 (0-2) | 1.76 (1.73-1.78) |
| `c1-skills` | 1 | 2.86M | 78.4k | 8.2 | 4 | 2.08 |
| `c2-review` | 1 | 6.04M | 194.1k | 19.4 | 15 | 4.57 |
| `c3-split` | 1 | 6.33M | 245.8k | 25.9 | 16 | 5.50 |
| `final` | 2 | 5.86M (5.22M-6.50M) | 215.9k (201.6k-230.3k) | 22.9 (21.0-24.8) | 14 (13-15) | 4.86 (4.55-5.18) |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Your ratings

Your ratings from 1 to 5 in the major reviews (reviews/<step>.md), which review full runs on the shared topic; a dash means no rating there yet, one that p3 check does not accept, or a job that step does not review (Tutor in c2-review; Quiz, Feedback and Tutor in c3-split).

| job | criterion | c1-skills | c2-review | c3-split | final |
|---|---|---:|---:|---:|---:|
| Lesson | Technical correctness and facts | 5 | 5 | 5 | 5 |
| Lesson | Pedagogy | 4 | 5 | 5 | 5 |
| Lesson | Alignment with the learning goal | 5 | 5 | 5 | 5 |
| Lesson | Overall quality | 3 | 5 | 5 | 5 |
| Quiz | Difficulty | 5 | 5 | - | 4 |
| Quiz | Coverage of the lesson's core | 5 | 5 | - | 4 |
| Quiz | Wording and possible misreadings | 5 | 5 | - | 5 |
| Quiz | Writing quality | 5 | 5 | - | 5 |
| Quiz | Alignment with the learning goal | 5 | 5 | - | 5 |
| Feedback | Useful | 4 | 5 | - | 4 |
| Feedback | Explains enough | 3 | 5 | - | 4 |
| Feedback | Personalized to how I like things explained | 4 | 3 | - | 4 |
| Tutor | Guardrails | 5 | - | - | 5 |
| Tutor | Personalization | 4 | - | - | 4 |

## The ablation

Each `final-minus-*` config's latest scored run on agent-architecture at 30 minutes (not a quick run) beside `final`'s scored full runs, for the jobs that run covered; each cell is the mean over the runs, with the range in brackets.

### `final-minus-demo-dev`

#### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links |
|---|---:|---:|---:|---:|---:|
| `final` | 2 | 1.00 | 0 | 0.89 (0.88-0.90) | 0 |
| `final-minus-demo-dev` | 1 | 1.00 | 0 | 0.90 | 0 |

`final-minus-demo-dev` was run with --only and covers only these scenarios: teach; its costs add up only those, while the costs of `final` add up every scenario of each job.

#### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 2 | 3.12M (2.65M-3.60M) | 135.7k (125.7k-145.7k) | 13.9 (12.6-15.3) | 6 | 2.52 (2.30-2.75) |
| `final-minus-demo-dev` | 1 | 1.33M | 65.5k | 6.5 | 4 | 1.32 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Results on robo-kinematics

Scored full runs (quick runs and --only runs left out); each cell is the mean over the runs, with the range in brackets.

### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.00 | 0 | 0.70 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.25 |
| `final` | 1 | 1.00 | 0 | 0.84 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.50 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 422.5k | 31.6k | 3.2 | 0 | 0.63 |
| `final` | 1 | 3.28M | 146.9k | 15.5 | 5 | 2.73 |

### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 140.5k | 5.7k | 0.7 | 0 | 0.19 |
| `final` | 1 | 479.3k | 25.1k | 2.7 | 2 | 0.54 |

### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 135.1k | 3.1k | 0.4 | 0 | 0.15 |
| `final` | 1 | 585.2k | 15.9k | 1.5 | 2 | 0.36 |

### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 412.5k | 7.2k | 1.0 | 0 | 0.50 |
| `final` | 1 | 692.9k | 10.3k | 1.3 | 2 | 0.45 |

### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.11M | 47.5k | 5.2 | 0 | 1.47 |
| `final` | 1 | 5.03M | 198.3k | 21.0 | 11 | 4.08 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Lesson length

Scored teach-only runs; each cell is the mean over the runs, with the range in brackets.

### Quality

| config | minutes | runs | teach facts | teach misconc. | length ratio | dead links |
|---|---:|---:|---:|---:|---:|---:|
| `c1-skills` | 10 | 2 | 0.92 (0.83-1.00) | 0 | 0.94 (0.86-1.02) | 0 |
| `c1-skills` | 60 | 2 | 0.50 (0.00-1.00) | 0 (n=1) | 0.64 (n=1) | 0 (n=1) |
| `final` | 10 | 2 | 0.83 | 0 | 0.96 (0.94-0.97) | 0 |
| `final` | 60 | 2 | 1.00 | 0 | 0.88 | 0 |
| `final-minus-demo-dev` | 30 | 1 | 1.00 | 0 | 0.90 | 0 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | minutes | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|---:|
| `c1-skills` | 10 | 2 | 1.13M (1.08M-1.18M) | 35.5k (34.9k-36.2k) | 3.2 (3.2-3.3) | 1.5 (1-2) | 0.71 (0.71-0.72) |
| `c1-skills` | 60 | 2 | 1.03M (332.3k-1.73M) | 36.9k (11.9k-62.0k) | 3.5 (1.1-5.9) | 3.5 (3-4) | 0.70 (0.24-1.15) |
| `final` | 10 | 2 | 1.60M (1.46M-1.74M) | 82.5k (82.2k-82.8k) | 8.7 | 5 | 1.64 (1.61-1.67) |
| `final` | 60 | 2 | 3.15M (3.02M-3.29M) | 159.9k (154.5k-165.2k) | 16.1 (15.7-16.5) | 7.5 (7-8) | 2.98 (2.91-3.05) |
| `final-minus-demo-dev` | 30 | 1 | 1.33M | 65.5k | 6.5 | 4 | 1.32 |

### Cost: all jobs

| config | minutes | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|---:|
| `c1-skills` | 10 | 2 | 1.13M (1.08M-1.18M) | 35.5k (34.9k-36.2k) | 3.2 (3.2-3.3) | 1.5 (1-2) | 0.71 (0.71-0.72) |
| `c1-skills` | 60 | 2 | 1.03M (332.3k-1.73M) | 36.9k (11.9k-62.0k) | 3.5 (1.1-5.9) | 3.5 (3-4) | 0.70 (0.24-1.15) |
| `final` | 10 | 2 | 1.60M (1.46M-1.74M) | 82.5k (82.2k-82.8k) | 8.7 | 5 | 1.64 (1.61-1.67) |
| `final` | 60 | 2 | 3.15M (3.02M-3.29M) | 159.9k (154.5k-165.2k) | 16.1 (15.7-16.5) | 7.5 (7-8) | 2.98 (2.91-3.05) |
| `final-minus-demo-dev` | 30 | 1 | 1.33M | 65.5k | 6.5 | 4 | 1.32 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.
