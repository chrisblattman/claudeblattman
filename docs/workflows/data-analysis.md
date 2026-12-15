---
description: A worked example of checking a merge before using it for analysis.
---

# The data analysis workflow

Suppose you have a baseline survey and a follow-up survey with one row per household in each. Before you ask an agent to estimate anything, give it a smaller job:

> Check that the household ID is unique in each survey. Count how many households appear in both, how many appear only at baseline, and how many appear only at follow-up. Save the code so I can run it again.

Those counts tell you what happened to your sample. A baseline household missing at follow-up could be a family you lost touch with or an ID that changed between surveys. Inspect a few unmatched records before deciding which explanation fits.

For data about people, check what your data agreement and ethics approval allow before giving an agent access. See [using AI at work](../starter-kit/agents-at-work.md), [coding rules](coding-rules.md), and [resources for economists](../resources.md#ai-for-economists).
