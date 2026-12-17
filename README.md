# rag-regression-review

A skill that reviews RAG test results and tells you whether a pipeline change is safe to ship.

You changed chunking, top-k, the embedding model or the prompt. Your test questions now return different answers. This skill compares the runs, finds the cases that got worse, traces each failure to a root cause (chunking, retrieval, grounding, prompt) and ends with a ship or don't-ship verdict and at most three ranked fixes.

It works in any tool that supports `SKILL.md` skills, such as Claude Code, Claude.ai, ChatGPT and Codex. No code, no dependencies.

## What it checks

For every test case in every run, three checks:

1. **Evidence**: were the chunks needed to answer actually retrieved?
2. **Grounded**: is every claim in the answer supported by the retrieved text?
3. **Correct and complete**: does it match the reference answer and cover every part of the question?

A case passes only if all three pass. Failures get a severity (Critical, Major, Minor) and one primary root cause:

| Cause | Meaning |
|---|---|
| `CHUNKING` | A source passage was split and only part of it was retrieved |
| `RETRIEVAL_MISS` | The evidence exists but none of it was retrieved |
| `RETRIEVAL_NOISE` | The right chunk was retrieved, but the answer used a higher-ranked chunk about another topic or condition |
| `ABSTENTION` | The corpus does not cover the question and the answer did not say so |
| `GROUNDING` | The right evidence was retrieved but the answer adds to it or contradicts it |
| `PROMPT` | The right evidence was retrieved but the answer ignored part of the question or an instruction |
| `REFERENCE_ISSUE` | The reference answer is wrong or ambiguous |

When you give it a baseline run, each case is also marked `REGRESSED`, `FIXED`, `STABLE_PASS`, `STABLE_FAIL` or `NEW`.

## Install

**Claude Code**

```bash
git clone https://github.com/Shivprasadhule/rag-regression-review.git
mkdir -p ~/.claude/skills
cp -r rag-regression-review ~/.claude/skills/
```

**Claude.ai, ChatGPT, Codex or any other tool with skill upload:** zip the folder (with `SKILL.md` at the top level of the zip or inside one folder) and upload it where your tool accepts skills.

## Use

Give it your test results and ask for a review. For example:

> Use rag-regression-review on the attached results. Run A is the baseline, Run B is after I changed the chunk size.

The input format is flexible. The minimum per case is the question, the retrieved chunks with IDs, and the generated answer. A reference answer, a baseline run and the pipeline config make the review sharper. See [`examples/input.md`](examples/input.md) for a ready-to-copy layout.

## Example

The input is [`examples/input.md`](examples/input.md): six questions about a fictional bank loan policy, run before and after changing chunk size from 800 to 300 tokens with no overlap. The data is synthetic.

The skill's output ([`examples/output.md`](examples/output.md)), shortened here:

```
**Verdict:** DO NOT SHIP: the candidate gives a confident, unsupported answer
about a prepayment charge (Q3), a new Critical failure.
**Runs compared:** Run A (baseline) vs Run B (candidate), 6 cases, pass count 4/6 to 3/6

| # | Question               | Baseline | Candidate | Status       | Severity | Cause                    |
|---|------------------------|----------|-----------|--------------|----------|--------------------------|
| 2 | Processing fee         | PASS     | FAIL      | REGRESSED    | Major    | CHUNKING                 |
| 3 | Prepay after 18 months | PASS     | FAIL      | REGRESSED    | Critical | CHUNKING, then GROUNDING |
| 5 | Home loans             | FAIL     | PASS      | FIXED        | -        | GROUNDING (baseline)     |
| 6 | Late payment, bureau   | FAIL     | FAIL      | STABLE_FAIL  | Major    | PROMPT                   |

Fix 1: Restore overlap or retrieve neighbouring chunks (Q2, Q3) ...
```

Note what it did not do: it did not credit the chunking change for the Q5 improvement, because the baseline answer contradicted evidence it had already retrieved. It flagged that case as possible generation variance and asked for reruns.

## Testing

The skill was tested on three more inputs after the first draft: a single run with no baseline, a prompt-only change, and an incomplete export with no reference answers. Each slip was traced to the instruction behind it and fixed in `SKILL.md`. The inputs are in [`tests/cases.md`](tests/cases.md) and the results, slips and fixes are in [`TESTING.md`](TESTING.md).

## Limits

- Judging is done by the model reading your results. It does not call your pipeline or compute embeddings.
- Grounding is judged only against the retrieved chunks you supply, so an incomplete export gives a wrong review.
- With fewer than 20 cases it reports counts, not percentages, and says the sample is small.
- Single runs cannot separate a real regression from generation variance. The skill flags this and recommends reruns.
- It is a review step, not a replacement for a full evaluation framework with labeled data.

## Customize

The severity definitions and verdict rules are in [`SKILL.md`](SKILL.md) (sections 3 and 6). Change them to match your risk level, or tell the skill a threshold in your prompt and it will apply it and state it at the top of the report.

## Contributing

Issues and pull requests are welcome. The most useful contribution is a failing case: send the input, what the skill said and what it should have said, and the instruction in `SKILL.md` that needs to change.

## License

MIT. See [`LICENSE`](LICENSE).
