---
name: rag-regression-review
description: Review RAG test results and decide whether a pipeline change is safe to ship. Use when the user shares test questions with retrieved chunks and generated answers, ideally from two runs before and after a change to chunking, embeddings, top-k, reranking or the prompt, and wants regressions found, failures traced to a root cause, and a ship or don't-ship verdict. Not for building RAG pipelines or writing test questions.
---

# RAG Regression Review

Turn raw RAG test results into a short, evidence-backed review: what broke, why, and whether to ship.

## 1. Intake

Each test case needs:

- **Question**
- **Retrieved chunks**, each with an ID and its text, in rank order
- **Generated answer**

Use these when present, and never invent them:

- **Reference answer**, or the ID of the chunk that should answer the question
- **Previous run** of the same cases (the baseline). Match cases by question text or ID.
- **Pipeline config** for each run (chunk size, overlap, embedding model, top-k, reranker, prompt version)

Accept any readable format: Markdown, JSON, CSV or pasted text.

If a required field is missing for most cases, stop and ask for it in one short message. If it is missing for a few cases, review the rest and list those cases under "Not assessed". If there is no reference answer, mark correctness "unverified" rather than guessing from your own knowledge.

## 2. Judge each case

Judge every case in every run on three checks. A case **passes** only if all three pass.

1. **Evidence**: the chunks needed to answer are in the retrieved set. If the correct behavior is to abstain because the corpus does not cover the question, the check passes when no chunk wrongly pretends to cover it.
2. **Grounded**: every factual claim in the answer is supported by the retrieved chunks. Judge only against the retrieved text, never against your own knowledge. Cite the chunk ID that supports each claim, or flag the claim as unsupported.
3. **Correct and complete**: the answer matches the reference and covers every part of the question. Without a reference, check only the parts of the question.

Rewording is not a difference. Compare meaning, numbers, dates and conditions.

## 3. Severity

- **Critical**: a confident claim that is unsupported or contradicted, about money, rates, fees, dates, eligibility, legal or compliance terms, medical or safety facts.
- **Major**: a required part of the answer is missing, or the answer rests on the wrong chunk.
- **Minor**: tone, format or verbosity only.

## 4. Root cause

Assign one primary cause to each failing case, using the first rule that fits, and an optional secondary cause.

1. `CHUNKING`: the missing evidence sits in a chunk next to a retrieved chunk, in the same source passage. The passage was split and only part of it was retrieved.
2. `RETRIEVAL_MISS`: the needed evidence exists in the corpus but no chunk from that passage was retrieved.
3. `RETRIEVAL_NOISE`: the answer was built from an off-topic chunk that outranked the right one.
4. `ABSTENTION`: the corpus does not cover the question and the answer did not say so.
5. `GROUNDING`: all needed evidence was retrieved but the answer adds or contradicts it.
6. `PROMPT`: all needed evidence was retrieved and the answer ignored part of the question or an instruction (multi-part questions, format, required caveats).
7. `REFERENCE_ISSUE`: the reference answer is wrong, outdated or ambiguous.
8. `UNKNOWN`: say exactly what extra information would settle it.

State the config evidence when you have it. Example: "chunk size dropped from 800 to 300 tokens with no overlap, which fits a split passage."

## 5. Compare runs

With a baseline, give each case one status:

- `REGRESSED`: passed before, fails now
- `FIXED`: failed before, passes now
- `STABLE_PASS` or `STABLE_FAIL`
- `NEW`: not in the baseline

Run-to-run noise: if the retrieved chunks are identical and the answers differ only in wording, the status is stable. If the chunks are identical but the pass or fail result flips, call it **possible generation variance** and recommend at least 3 reruns before blaming a config change. Do the same for a `FIXED` case whose cause is not clearly tied to the config change.

Report pass counts, such as 4/6 to 3/6. Do not report percentages or averaged scores when there are fewer than 20 cases. Say the sample is too small for rate claims.

## 6. Verdict

- **DO NOT SHIP**: any new Critical failure, or any regression on a case the user marked as important.
- **SHIP WITH CAUTION**: no Critical failures, but there are Major regressions or the pass count dropped.
- **SHIP**: no regressions, and the pass count is equal or better.

With no baseline, use **SHIP** for zero failures, **SHIP WITH CAUTION** for failures that are all Major or Minor, and **DO NOT SHIP** for any Critical failure. A user-stated threshold overrides these rules.

## 7. Fixes

Give at most 3 fixes, ranked by how many failing cases each one would fix. Each fix names the setting or prompt line to change, the cases it should fix, and how to confirm it (which cases to rerun). Prefer the cheapest change first: prompt line, then retrieval settings, then chunking, then model or index changes. Do not redesign the pipeline.

## 8. Output format

Always use this structure, in this order:

```
# RAG Regression Review

**Verdict:** <DO NOT SHIP | SHIP WITH CAUTION | SHIP>: <one-sentence reason>
**Runs compared:** <baseline name> vs <candidate name>, <N> cases, pass count <x/N> to <y/N>
<one line of small-sample warning if N < 20>

## Config changes
<table of changed settings only; omit this section if no config was given>

## Results
| # | Question | Baseline | Candidate | Status | Severity | Cause |

## Findings
<for each REGRESSED, STABLE_FAIL and Critical case: 2 to 4 lines. What the answer said, the chunk ID evidence, why that cause.>

## Fixes
<numbered, max 3>

## Not assessed
<missing inputs, unverified correctness, cases skipped, anything you could not judge>
```

Keep the whole report to about one page plus the table. Cite chunk IDs for every claim in Findings. Do not add sections, scores or emoji.

## Rules

- Judge grounding only from the retrieved text, and correctness only from the reference or the question.
- Quote at most one short phrase per answer. Otherwise paraphrase and cite the chunk ID.
- Never fill a gap with a guess. Write it under "Not assessed".
- Never modify the user's data, config or prompts. Only recommend changes.
- If the user changes a threshold or severity definition, apply it and state it at the top of the report.
