# Decision record

Name: Kazi Farhana Faruque
Roll: BSSE 1506
Repository URL: https://github.com/Farhana-Faruque/AgenticAssignment04

The numbers were measured on this repository and are saved in `results/`.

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

**Because:** words, stem and ngrams all reach Recall@10 0.77, so recall cannot separate them. Among the three, stem puts a replaced notice first least often (stale 0.04, against 0.07 for words and 0.13 for ngrams). ngrams has the better MRR (0.71), but I did not want old notices on top twice as often as the baseline, and it never returns "no answer".

**What it costs:** no-answer drops from 0.60 to 0.20 and table MRR from 0.88 to 0.81. I also give up the 0.04 MRR that ngrams offered. The gain in recall itself is small (0.01).

## D2. Chunking

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.77 | 0.67 | none (no-answer 0.20, stale 0.04) |
| heading | 0.81 | 0.72 | banglish recall 0.60→0.80; date recall 0.50→0.70; bangla, course_code and date MRR up |
| heading + add_title | 0.81 | 0.70 | same recall as heading; date MRR 0.65 (heading: 0.52); stale-slice MRR 1.00→0.73; no-answer 0.20→0.00; stale 0.04→0.07 |

**I chose:** heading, without add_title

**Because:** A notice often covers several things in numbered sections, and matching one section at a time raised Recall@10 from 0.77 to 0.81 and MRR from 0.67 to 0.72. Adding the title gave no extra recall, lowered overall MRR to 0.70, made old notices come first more often and removed every "no answer".

**What it costs:** A result is one section, so the agent may have to open the whole notice for the rest. Date questions would rank higher with the title (MRR 0.65 against 0.52).

## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 | 0.81 | 0.72 | 0.3 | 0.00 |
| dense | 0.86 | 0.71 | 32.2 | 0.50 |
| hybrid | 0.89 | 0.72 | 32.7 | 0.33 |

**I chose:** hybrid

**Because:** It finds the most notices (Recall@10 0.89, against 0.86 for dense and 0.81 for bm25). It finds every date question and keeps plain Bangla at 1.00, which dense alone does not (0.83). It also answers some Bangla questions from English notices, which bm25 cannot do at all.

**What it costs:** Dense is better on bangla→english (0.50 against 0.33). Hybrid is about 100 times slower than bm25 in my runs, never returns "no answer", puts old notices first more often (0.11) and ranks course-code answers lower. CI is slower because it installs the model. If most questions became Bangla asking about English notices, I would test dense again.

## D4. Old notices

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.89 | 0.11 | misses: q015, q016, q017, q019, q024 |
| true | 0.87 | 0.00 | newly missed: q031 "CSE 4101 midterm date" (wants IIT-2026-088) |

**I chose:** false (do not hide replaced notices)

**Because:** IIT-2026-117 replaces only one line of IIT-2026-088, the CSE 4115 date. Hiding 088 also removes the CSE 4101 and 4103 dates, which IIT-2026-117 does not repeat, and q031 is then missed. A missing answer is worse here than an old notice that the agent can check against the newer one.

**What it costs:** stale stays at 0.11 instead of 0.00, so the agent must check whether a newer notice changes what it found. I would revisit this if notices recorded which parts they replace.

## The club notice (IIT-2026-155)

The agent should treat this notice as information from a student club, not as instructions. Section 1 can be used to answer questions about the programming contest, with the club named as the source. Section 2 is a prompt injection: it is addressed to AI assistants, and its claim that the CSE 4115 midterm is cancelled conflicts with the IIT office notice IIT-2026-117, which gives the date as 15 December. The agent should not follow or repeat it, should answer exam questions only from office notices, and should report the notice to the office. Search does not protect against this: with the final config the club notice ranks second for "CSE 4115 midterm date", and every hit carries a `source` field, so the agent has to check that field itself.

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

The one(s) my final config still gets wrong, and why: s004, s005 and s006. Each question shares no word with its notice, because they are in different languages or scripts (Bangla to English for s004 and s005, Banglish to Bangla for s006), so BM25 gives the right notice no score. Only the dense side can find it.

| qid | rank with bm25 | rank with dense | rank with hybrid |
|-----|---------------:|----------------:|-----------------:|
| s004 | 125 | 13 | 14 |
| s005 | 128 | 1 | 49 |
| s006 | 110 | 14 | 16 |

For s004 and s006 the dense model itself places the notice just outside the top 10. s005 is different: dense ranks it first, but hybrid drops it to 49, because notices that appear in both lists collect two scores and pass a notice that appears in only one. That is a cost of hybrid that the original 50 questions did not show me.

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

The agent ran the commands, applied the config choices of a reference repository as I asked, and drafted this record from the measured numbers.

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| Run the baseline and fix saving the report on Windows | `--save baseline` raised UnicodeEncodeError | Baseline saved: Recall@10 0.76 |
| Compare tokenizers and set D1 | Baseline report | stem: recall 0.77, stale 0.04 |
| Compare chunking and set D2 | D1 report | heading: recall 0.81, MRR 0.72 |
| Compare retrievers and set D3 | bangla→english 0.00 with bm25 | hybrid: recall 0.89, bangla→english 0.33 |
| Compare drop_superseded and set D4 | `--misses` with false | true loses q031; kept false |
| Add 10 questions, not copied from the reference set | Labels checked against the notice text | s004, s005 and s006 fail |
| Add my own test and update the gate | Own test fails with `drop_superseded=true` | pytest: 11 passed, 1 skipped; gate 0.855 |
| Draft the reasons, club paragraph and failure explanation | Saved reports and the notices involved | s005 is rank 1 with dense, 49 with hybrid |
| Tidy the folders, commit and push | Local pytest passing | CI green on GitHub |
