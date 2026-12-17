# RAG Regression Review

**Verdict:** DO NOT SHIP: the candidate gives a confident, unsupported answer about a prepayment charge (Q3), a new Critical failure.
**Runs compared:** Run A (baseline) vs Run B (candidate), 6 cases, pass count 4/6 to 3/6
Sample is too small for rate claims; treat this as a diagnostic, not a benchmark.

## Config changes

| Setting | Run A | Run B |
|---|---|---|
| Chunk size | 800 tokens | 300 tokens |
| Overlap | 100 tokens | 0 |
| Top-k | 4 | 3 |

## Results

| # | Question | Baseline | Candidate | Status | Severity | Cause |
|---|---|---|---|---|---|---|
| 1 | Minimum credit score | PASS | PASS | STABLE_PASS | - | - |
| 2 | Processing fee | PASS | FAIL | REGRESSED | Major | CHUNKING |
| 3 | Prepay after 18 months | PASS | FAIL | REGRESSED | Critical | CHUNKING, then GROUNDING |
| 4 | Max loan, salary account | PASS | PASS | STABLE_PASS | - | - |
| 5 | Home loans | FAIL | PASS | FIXED | Critical in baseline | GROUNDING (baseline) |
| 6 | Late payment and bureau reporting | FAIL | FAIL | STABLE_FAIL | Major | PROMPT |

## Findings

**Q3 (REGRESSED, Critical).** Run B retrieved B-5 ("prepayment allowed after 6 EMIs") but not B-6, the next chunk, which holds the 2% charge. The answer says prepayment is possible "without any extra charge". No retrieved chunk supports that, and the reference says a 2% charge applies. Primary cause is CHUNKING: one prepayment passage was split across B-5 and B-6 and only the first half was retrieved. Secondary cause is GROUNDING: the answer turned missing information into a confident "no charge".

**Q2 (REGRESSED, Major).** Run B retrieved B-3 (the fee) but not B-4 (the waiver for salary-account customers). The answer is correct as far as it goes, but leaves out the waiver. Same cause as Q3: a short passage split across adjacent chunks with zero overlap.

**Q6 (STABLE_FAIL, Major).** Both runs retrieved the chunk holding both facts (A-3, B-7), yet both answers give the 2% charge and leave out the bureau reporting after 30 days. All evidence was present, so this is PROMPT: the answer drops the second half of a two-part question. It is not caused by the chunking change.

**Q5 (FIXED, baseline Critical).** Run A retrieved A-3, which says the policy covers personal loans only, yet answered that home loans are available. That contradicts retrieved text (GROUNDING). Run B answered correctly from B-8. The retrieved chunks differ between runs, but both runs had the evidence available. Do not credit the chunking change: this may be generation variance.

## Fixes

1. Restore overlap or retrieve neighbouring chunks (Q2, Q3). Set overlap to 50 to 100 tokens, or expand each hit with its adjacent chunk, or raise chunk size to 600 tokens or more. Rerun Q2 and Q3; both should return to PASS.
2. Add a prompt rule for fee, charge and eligibility questions (Q3 and future cases). If the retrieved text does not state the condition, say it is not stated instead of concluding that nothing applies. Rerun Q3 with the current chunking to confirm the rule alone holds.
3. Add a prompt rule to answer every part of a multi-part question (Q6, both runs). Rerun Q6.

Also rerun Q5 at least 3 times on each config before treating it as fixed.

## Not assessed

- Single run per config, so run-to-run variance is not measured.
- Relevance was judged from chunk text and the supplied source passages. No gold chunk IDs were provided.
- Q1 and Q4 retrieved extra chunks that were not needed. This did not affect the answers.
