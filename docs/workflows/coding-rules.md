---
description: Three instructions to give an agent before it writes code for a research project.
---

# Coding rules

Give the agent the same orientation you would give a new research assistant. Which script should they run first? Which files are originals? How would they know if their change broke something?

For example, a Stata project might have these [project instructions](../build-your-own/agents-md.md):

> Start with the master do-file. Read the raw data from the originals folder and write generated files to the output folder. After a change to the cleaning code, report the sample size and check whether the household ID is still unique.

Use checks that fit your data. In a panel with several observations per household, the household ID alone should repeat. The [data analysis guide](data-analysis.md) gives an example of checking a merge.
