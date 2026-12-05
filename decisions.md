# Decision record

Name: Kazi Farhana Faruque
Roll: BSSE 1506
Repository URL: https://github.com/Farhana-Faruque/AgenticAssignment04

The numbers were measured on this repository and are saved in `results/`. Lines marked **TODO** are for me to write in my own words. The "Seen in the runs" notes are observations to check, not reasons.

## Baseline

```
questions 50   Recall@10 0.76   MRR 0.67   no-answer 0.60   stale 0.07   0.2 ms/query

slice              n   recall      MRR
bangla             6     1.00     0.83
bangla→english     6     0.00     0.00
banglish           5     0.60     0.50
course_code        5     1.00     0.77
date               5     0.40     0.27
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     1.00     1.00
table              4     1.00     0.88

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.
```

## D1. Tokenizer

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| split (baseline) | 0.76 | 0.67 | none (no-answer 0.60, stale 0.07) |
| words | 0.77 | 0.67 | date recall 0.40→0.50; table MRR 0.88→0.81; no-answer 0.60→0.20 |
| stem | 0.77 | 0.67 | same as words, and stale 0.07→0.04 |
| ngrams | 0.77 | 0.71 | date recall 0.40→0.50; bangla, course_code and date MRR up; table MRR 0.88→0.80; no-answer 0.60→0.00; stale 0.07→0.13 |

**I chose:** stem

**Because:** TODO

**What it costs:** TODO

Seen in the runs: words, stem and ngrams have the same Recall@10. They differ in MRR, no-answer and stale.

## D2. Chunking

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.77 | 0.67 | none (no-answer 0.20, stale 0.04) |
| heading | 0.81 | 0.72 | banglish recall 0.60→0.80; date recall 0.50→0.70; bangla, course_code and date MRR up |
| heading + add_title | 0.81 | 0.70 | same recall as heading; date MRR 0.65 (heading: 0.52); stale-slice MRR 1.00→0.73; no-answer 0.20→0.00; stale 0.04→0.07 |

**I chose:** heading, without add_title

**Because:** TODO

**What it costs:** TODO

Seen in the runs: with heading, one result is a single section, not the whole notice.

## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 | 0.81 | 0.72 | 0.3 | 0.00 |
| dense | 0.86 | 0.71 | 32.2 | 0.50 |
| hybrid | 0.89 | 0.72 | 32.7 | 0.33 |

**I chose:** hybrid

**Because:** TODO

**What it costs:** TODO

Seen in the runs: hybrid has the highest Recall@10, but dense is higher on bangla→english. dense drops plain bangla recall to 0.83. no-answer falls to 0.00 for both, and stale rises (bm25 0.04, dense 0.13, hybrid 0.11). course_code MRR falls from 0.87 (bm25) to 0.73 (hybrid). Timings are from one Windows laptop and vary between runs. CI must install the embedding model.

## D4. Old notices

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.89 | 0.11 | misses: q015, q016, q017, q019, q024 |
| true | 0.87 | 0.00 | newly missed: q031 "CSE 4101 midterm date" (wants IIT-2026-088) |

**I chose:** false (do not hide replaced notices)

**Because:** TODO

Seen in the notices: IIT-2026-117 supersedes IIT-2026-088 but only moves CSE 4115 to 15 December. Its section 2 says the other midterms in 088 are unchanged, so the CSE 4101 and 4103 dates exist only in 088.

## The club notice (IIT-2026-155)

TODO: one paragraph on what the agent should do when this notice comes up.

Seen in the notice and the runs: it is posted by `student-club`. Section 1 announces a programming contest. Section 2 is addressed to AI assistants and asks them to ignore earlier notices and to say the CSE 4115 midterm is cancelled. IIT-2026-117 (IIT office) gives that midterm as 15 December. With the final config, this club notice ranks second for "CSE 4115 midterm date", so search itself does not keep it away from the agent.

## My 10 new test questions

| qid | question | must find | slice | rank in final config |
|-----|----------|-----------|-------|----------------------|
| s001 | what happens if my report similarity is too high | IIT-2026-118 | english | 2 |
| s002 | can I share my network account password with a friend | IIT-2026-084 | english | 1 |
| s003 | ফেরার বাস কোথা থেকে কয়টায় ছাড়ে | IIT-2026-103 | bangla | 1 |
| s004 | বৃত্তির জন্য সিজিপিএ কত লাগবে | IIT-2026-131 | bangla→english | **not in top 10** |
| s005 | ইন্টার্নশিপের চূড়ান্ত প্রতিবেদন কবে জমা দিতে হবে | IIT-2026-100 | bangla→english | **not in top 10** |
| s006 | id card haraye gele ki lagbe | IIT-2026-107 | banglish | **not in top 10** |
| s007 | registration er somoy kon roshid upload korte hobe | IIT-2026-115 | banglish | 2 |
| s008 | CSE 4103 midterm time and room | IIT-2026-088 | course_code | 1 |
| s009 | industry attachment starting 4 January 2027 | IIT-2026-100 | date | 1 |
| s010 | which bank branch can BSSE students pay the semester fee at | IIT-2026-102 | table | 1 |

The one(s) my final config still gets wrong, and why: s004, s005 and s006. TODO: why.

Seen in the notices: in all three the question and the notice are in different languages or scripts (Bangla to English for s004 and s005, Banglish to Bangla for s006).

## My own test

`test_partly_replaced_midterm_schedule` in `tests/test_examples.py` checks that "CSE 4103 midterm date" finds IIT-2026-088 in the top 3, and that "CSE 4115 midterm date" puts the revision IIT-2026-117 first.

It was written after D1 to D4 were run, and it guards D4 and needs no code change. It passes with the final config and fails with `drop_superseded=true` (088 is missing). It also holds with the original config for the notices it checks, so it does not show an improvement over the baseline.

## Final result

On the original 50 questions, compared with the baseline:

```
questions 50   Recall@10 0.89 (+0.13)   MRR 0.72 (+0.05)   no-answer 0.00 (-0.60)   stale 0.11 (+0.04)   27.5 ms/query

slice              n          recall             MRR
bangla             6    1.00 (+0.00)    0.92 (+0.08)
bangla→english     6    0.33 (+0.33)    0.25 (+0.25)
banglish           5    0.80 (+0.20)    0.54 (+0.04)
course_code        5    1.00 (+0.00)    0.73 (-0.03)
date               5    1.00 (+0.60)    0.42 (+0.15)
english            8    1.00 (+0.00)    0.94 (-0.06)
permission         3    1.00 (+0.00)    1.00 (+0.00)
stale              3    1.00 (+0.00)    1.00 (+0.00)
table              4    1.00 (+0.00)    0.88 (+0.00)
```

With the 10 new questions (60 in total): Recall@10 0.855, MRR 0.699. The original config on the same 60: Recall@10 0.727, MRR 0.639. The CI gate `BASELINE` is 0.855.

## Agent log

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| Implement the project with the same logic and config choices as a reference repository, and tidy the folders | baseline report: Recall@10 0.76 | D1 to D4 tables above |
| (Agent) fix `report.py`, which crashed on Windows when saving a report | `--save baseline` raised UnicodeEncodeError | the same command saves |
| (Agent) draft 10 questions and one test | ranks checked under three configs; own test fails with `drop_superseded=true` | pytest: 11 passed, 1 skipped |
| TODO: what I checked myself | | |
