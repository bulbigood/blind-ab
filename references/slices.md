# Plan case slices

Start with the action: would you choose, restrict or improve a variant differently for these cases? If not, skip the slice. Prefer a few interpretable contrasts with enough distinct cases on both sides. Don't cross every available label.

Before seeing outputs or verdicts, record for each contrast:

- The decision it could change and how the decision rule handles conflicting or insufficient evidence.
- A reproducible membership rule using the shared input or prior metadata. Assign whole source cases, including all repetitions. Mark unknown membership explicitly. Never define a planned slice by which variant won, its output length or a judge's explanation.
- Expected coverage, overlaps and how repeated cases or deliberate oversampling affect the intended comparison. Keep raw pair counts visible; don't silently weight them as a population estimate.

If results were already inspected, new groupings are [exploratory](discovery.md), not planned.

## Report

Filter the frozen pair records, not the prompts. No new judgments. Use the [same counts](../SKILL.md#count-pairs-per-leaf) in each row, including valid distinct source cases. Show empty slices and exclusions. Reconcile disjoint partitions including unknowns to the overall pair totals. Label overlaps; never add overlapping rows or treat them as independent evidence.

Apply the frozen decision rule. Flag reversals, thin coverage and uneven exclusions. If repeats or case mix could drive the action, check whether omitting one influential source case or planned group at a time changes it. Label this sensitivity check separately; never drop those pairs from the result. If evidence is too sparse, name the missing coverage rather than recommending a different winner.

**Example:** For a choice by passage type, X/Y wins are 18/2 on dialogue and 2/18 on description, each with 20 distinct cases and no exclusions or Mixed. Overall: 20/20, Mixed 0/40. Report the reversal and [explain the preferences](../SKILL.md#explain-the-result-per-leaf) on both sides. This is not evidence that the judge needs two different questions.