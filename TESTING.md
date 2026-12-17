# Testing log

After the first draft of `SKILL.md`, the skill was run on the worked example again and on three new inputs ([`tests/cases.md`](tests/cases.md)). Each input was chosen to push on a different part of the instructions. Every time the review came out wrong, the fix went into the instruction that caused it, not into a one-off correction of the report.

The reports below are from the final version of `SKILL.md`.

## Slips and fixes

| Run | What went wrong | Instruction fixed |
|---|---|---|
| Worked example | Q5 passed in the candidate but its Severity column said "Critical in baseline". Nothing said which run severity describes. | Section 3: severity describes the candidate run; a passing case gets "-", and the baseline severity goes in Findings. |
| Case 1 | With no baseline, the Results table still had empty Baseline and Status columns. | Section 8: separate header line and table columns for a single run. |
| Case 1 | L4 was first marked grounded, because "60 days" appears in H-6. H-6 is about confirmed employees; the question is about probation. | Section 2: a claim taken from a chunk about a different condition is not supported. Section 4: `RETRIEVAL_NOISE` now covers a higher-ranked chunk about another condition. |
| Case 2 | F3 was first flagged as possible generation variance because the chunks were identical. Only the prompt changed, so identical chunks were expected and the flip belongs to the prompt. | Section 5: the variance rule applies only when retrieval settings changed. Possible variance no longer softens a Critical verdict. |
| Case 2 | F1 in Run B was first marked REGRESSED for not matching the reference, though every word is in E-1. The reference was incomplete. | Section 2: a supported answer that disagrees with the reference is `REFERENCE_ISSUE` and is left out of the pass count. |
| Case 3 | C3 was first given `RETRIEVAL_MISS`, which assumes the corpus covers online renewals. Nothing in the input said so. | Section 4: when corpus coverage is unknown, use `UNKNOWN` and ask. |
| Case 3 | C1 and C2 were reported as plain PASS with no reference answers to check against. | Sections 2 and 5: PASS (unverified), and the pass count says it covers evidence and grounding only. |
| Case 3 | C3's unsupported claim about renewals fit no severity level: it is not in the Critical list and nothing is missing. | Section 3: an unsupported claim outside the Critical list is Major. |

---

## Case 1 report: HR leave policy bot

```
# RAG Regression Review

**Verdict:** DO NOT SHIP: three of four answers make confident, unsupported claims about leave entitlement and notice periods.
**Run reviewed:** hr-bot-v1, 4 cases, pass count 1/4
Sample is too small for rate claims; treat this as a diagnostic, not a benchmark.

## Results
| # | Question | Result | Severity | Cause |
|---|---|---|---|---|
| L1 | Casual leaves per year | PASS | - | - |
| L2 | Carry forward unused leave | FAIL | Critical | CHUNKING, then GROUNDING |
| L3 | Adoptive parental leave | FAIL | Critical | ABSTENTION |
| L4 | Notice period on probation | FAIL | Critical | RETRIEVAL_NOISE |

## Findings
**L2.** H-2 was retrieved but H-3, the next chunk in the same section, holds the lapse rule and was not. The answer invents a 5-day carry-forward that no chunk supports. CHUNKING, with GROUNDING as the secondary cause.
**L3.** The policy does not cover adoptive parents. The answer applied H-4, which is about biological mothers, instead of saying the policy is silent. ABSTENTION.
**L4.** H-7 (15 days, probation) was retrieved at rank 2. The answer took "60 days" from H-6, which is about confirmed employees, so the claim is not supported for this question. RETRIEVAL_NOISE.

## Fixes
1. Add a prompt rule: if no retrieved chunk states the answer for the exact condition asked, say the policy does not state it (L2, L3, L4). Rerun all three.
2. Add a reranker or a prompt rule to match the condition in the question (probation, confirmed) to the chunk (L4). Rerun L4.
3. Expand each hit with its neighbouring chunk in the same section (L2). Rerun L2.

## Not assessed
- No config was given, so no setting can be linked to these failures.
- Single run, so variance is not measured.
```

---

## Case 2 report: e-bike FAQ bot, prompt change

```
# RAG Regression Review

**Verdict:** SHIP WITH CAUTION: no Critical failures, but the new "keep answers short" line dropped a condition from the range answer (F3).
**Runs compared:** Run A (prompt v1) vs Run B (prompt v2), 4 cases, pass count 2/3 to 2/3 (F1 excluded as REFERENCE_ISSUE)
Sample is too small for rate claims; treat this as a diagnostic, not a benchmark.

## Config changes
| Setting | Run A | Run B |
|---|---|---|
| Prompt | v1 | v2 (adds "Keep answers short" and "Only state what the text says") |

## Results
| # | Question | Baseline | Candidate | Status | Severity | Cause |
|---|---|---|---|---|---|---|
| F1 | Battery warranty | - | - | excluded | - | REFERENCE_ISSUE |
| F2 | Max rider weight (important) | PASS | PASS | STABLE_PASS | - | - |
| F3 | Range on one charge | PASS | FAIL | REGRESSED | Major | PROMPT |
| F4 | Waterproof | FAIL | PASS | FIXED | - | GROUNDING (baseline) |

## Findings
**F3 (REGRESSED, Major).** Both runs retrieved E-2. Run B answered "about 80 km", dropping the eco-mode condition and the 50 km sport-mode figure. Only the prompt changed, so the flip belongs to the new "keep answers short" line, not to variance.
**F4 (FIXED).** The baseline failure was Critical: Run A called the bike fully waterproof while E-4 says it must not be submerged. Run B answered correctly. The new "only state what the text says" line plausibly caused the fix; rerun 3 times to confirm.
**F1 (REFERENCE_ISSUE).** Run B's 3-year extension is supported word for word by E-1. The reference should read "2 years, or 3 years if registered within 30 days." Left out of the pass count.

## Fixes
1. Change the v2 line to "Keep answers short, but keep every number and the condition it applies to." Rerun F3.
2. Update the F1 reference, then rerun F1 on both prompts.

## Not assessed
- Single run per prompt, so variance on F4 is not measured.
```

---

## Case 3 report: library helpdesk bot

```
# RAG Regression Review

**Verdict:** SHIP WITH CAUTION: C3 makes an unsupported claim about online renewals; no Critical failures among the cases that could be judged.
**Run reviewed:** library-bot, 5 cases, 3 assessed, pass count 2/3
No reference answers were given, so the count covers evidence and grounding only. Sample is too small for rate claims.

## Results
| # | Question | Result | Severity | Cause |
|---|---|---|---|---|
| C1 | Weekend hours | PASS (unverified) | - | - |
| C2 | Late fee | PASS (unverified) | - | - |
| C3 | Renew online | FAIL | Major | UNKNOWN |

## Findings
**C3.** Neither K-2 (membership fee) nor K-1 (opening hours) mentions renewals, so "renew online up to two times" is unsupported. The cause depends on the corpus: if it covers renewals this is RETRIEVAL_MISS, and if it does not this is ABSTENTION. Please confirm whether the corpus has a renewals section.

## Fixes
1. Add a prompt rule: if no retrieved chunk covers the question, say so instead of answering (C3). Rerun C3.
2. Once corpus coverage is confirmed, rerun C3 to separate a retrieval miss from a missing topic.

## Not assessed
- C4 and C5 have no generated answer.
- No reference answers, so correctness is unverified for every case.
- Single run, so variance is not measured.
```
