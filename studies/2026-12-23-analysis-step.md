# Does the analysis sheet find what a plain review misses?

Two blind comparisons, 2026-12-23. In both, a finished project was taken back to the documents it had
before the code, and analysts who saw nothing else listed what still had to be decided. Their lists
were then compared with the backlog items that were filed later. The question: does an analyst who
fills [templates/analysis.md](../templates/analysis.md) first name more of those later gaps than
one who reviews the same documents without it?

## Result

The lists, scores and instructions are not in this repository; its owner keeps them. The numbers here
were computed from them by a script.

| | haul | konekt |
|---|---|---|
| Role | the tables were designed on it | the hold-out |
| Later gaps in the list | 65 | 36 |
| Found with the tables, mean per run | 25.0 (38.5 %) - runs 24, 26 | 21.0 (58.3 %) - runs 22, 20, 21 |
| Found by a plain review | 17.0 (26.2 %) - runs 14, 20 | 17.3 (48.1 %) - runs 17, 17, 18 |
| Difference | 12.3 points | 10.2 points |
| Tables ahead, pairs of runs | 4 of 4 | 9 of 9 |
| Findings that were real open decisions, tables / plain | 36 of 40 / 34 of 40 | 38 of 45 / 40 of 45 |
| Found by no run at all | 33 | 12 |
| Against its own threshold | **GREY**: 25.0 found where 26 were asked for, 8.0 more than plain where 10 were | **GREEN**: 10.2 points where 10 were asked for |

**The green is narrow, and it hangs on one ruling.** The judges disagreed on two scores of 216 in the
hold-out. The arbiter, who did not know which list was which, gave one of them to a list made with the
tables. Decided the other way, the difference is 8.3 points and the verdict is GREY. What does not
hang on it is the direction: every run with the tables was ahead of every run without, in both studies.

**A third of the hold-out's gaps, and half of haul's, were found by nobody.** That is the reason the
walk through the running application is a separate, mandatory step in SKILL.md and not a consequence
of the sheet.

## How

- **Inputs.** haul: 8 briefs at `61a8dce2`. konekt: brief, research, design canvas and 36 items at
  `581764e`, before the first build commit. Transcripts were checked for reads outside them; none.
- **Analysts.** Two runs per arm on haul, three on konekt, 100 findings at most in every list.
- **Gaps.** On haul, the items later filed for a missing owner, two facts that disagree, a life cycle
  or a refusal, classified by the author of the tables. On konekt, the later items that two labellers
  independently called a defect of the product; they agreed on 104 of 106.
- **Judges.** Two, blind to the arm, on renumbered lists. Six decoys per study, items no document
  could have revealed: neither judge matched one. Agreement 98.5 % and 99.1 %. A third judge read a
  random sample of findings against the documents. Disputes went to a blind arbiter.
- **Thresholds** were written before the runs, and the digests of the instructions were checked again
  after them. haul, green: at least 26 gaps found with the tables, at least 10 more than plain, both
  runs ahead of both, half the findings real. konekt, green: at least 10 points more than plain, ahead
  in 8 of 9 pairs, half the findings real; red: 3 points or less. Between green and red is grey.

One departure from haul's protocol: it gave disputes to the person running the study. The sizes of the
lists had shown them which arm was which, so a blind arbiter decided instead.

## What this does not show

- One model did everything: analysts, labellers, judges. People were not compared.
- The effect of the walk was not measured. It is there because of what nobody found.
- The version tested on haul had a fourth table, for refusals and detours. It gained nothing (5 against
  4 of 20) and became the short list of questions; the list was tested on konekt only as part of the
  sheet, not by itself.
- The author of the sheet had seen about twenty titles of konekt's later items before writing it.
- Finding a gap in a list is not closing it. Whether projects that use the sheet file fewer such items
  later is a question for the next project.
