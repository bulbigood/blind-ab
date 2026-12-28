<p align="center">
  <img src="assets/logo.svg" width="156" height="130" alt="A balance shaped like an A with two hanging B letters">
</p>

<h1 align="center">blind-ab</h1>

**Compare two outputs without revealing who made them or forcing a winner.**

Use one pair to choose between drafts, or compare two prompts, models, skills or workflows across the same set of tasks. Bring the outputs and a shared brief. The judge sees the brief and anonymous samples, not which variant you hope will win.

## Install

```sh
npx skills add bulbigood/blind-ab
```

Your agent needs access to a judge qualified for the task and a fresh, isolated context for each pair and question. If the judge already knows which output came from which variant, renaming them A and B in the same conversation isn't enough.

## Try it

> Use blind-ab to compare these two drafts of a cancellation email. Which one makes the next step clearer? Both must include the refund deadline. If neither does, select neither.

The judge can prefer the clearer draft even if it omits the deadline. The report keeps that preference and explains why the draft cannot be used. If neither draft has a meaningful advantage, the verdict is **Mixed**. That does not prove equivalence.

For a batch, name any groups that could change your decision **before** inspecting the outputs:

> Compare the two sets of rewrites against their original briefs. Report dialogue and description separately. I may use different prompts for each.

## What you get

- **A blind comparison.** The agent checks for identifying clues and pauses if removing them would distort the samples.
- **An overall result and [planned groups](references/slices.md).** See wins, Mixed verdicts, distinct source cases and exclusions. Repeated samples do not become new source cases.
- **An explanation, even with no Mixed verdicts.** The agent reviews all judge feedback, explains strengths and weaknesses, and identifies what to improve or investigate before suggesting another experiment.
- **Optional follow-up.** With separate approval, [reassess the question](references/analysis.md), [explore new groupings](references/discovery.md) or [check whether the verdict changes](references/bias.md) on a repeat, with a different judge or with the sides swapped. These checks never overwrite the original tally.

This [protocol](SKILL.md) reports one judge's preferences. It does not split live traffic, run a statistical significance test or establish a universal winner.

## License

[MIT](LICENSE)