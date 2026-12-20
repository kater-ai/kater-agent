---
name: build-and-check-a-semantic-model
description: "For the data team: build, change, document and test the shared definitions (semantic models, datasets, measures, dimensions, joins), check what a person sent to the data team, and move a dashboard here from another tool such as Tableau."
---

This skill is Kater's guide `vfs://guides/build-and-check-a-semantic-model.md`.

# Build and check a semantic model

Build, change and test the definitions that everyone's numbers come from, check what a person asked the data team for, and move work here from another tool. It is for the data team: the person can edit the shared models, or is asked to check one.

**Rules.** When `kater ai-tools list` names `rules` for this skill, read that file before you start and follow it: it is the team's own rules for this skill, and they win over this guide, except what the backend enforces. Record a new rule about using it there, as vfs://guides/record-a-rule.md says.

**Before you make a page a person reads,** read [design](vfs://guides/design.md).

## What to read

Read the page that matches before you change anything. Read several at once when the request needs them.

| The person asks | Read |
| --- | --- |
| To model a new table, or a new connection's tables | [Model synced tables](vfs://guides/model-table.md), then [Modeling practices](vfs://guides/modeling-practices.md) |
| To build or change a semantic model | [Shared semantic models](vfs://guides/semantic-model.md) and [Modeling practices](vfs://guides/modeling-practices.md) |
| To add a measure, a dimension or a calculation | [New fields](vfs://guides/new-fields.md), with [Measures](vfs://guides/measure.md) or [Dimensions](vfs://guides/dimension.md) |
| To join models | [Relationships](vfs://guides/relationship.md) |
| A filter or a parameter everyone shares | [Filters](vfs://guides/filters.md) and [Parameters](vfs://guides/parameters.md) |
| A dataset that shapes warehouse tables | [Standard datasets](vfs://guides/dataset__kater.md), or [custom SQL datasets](vfs://guides/dataset_custom_sql__kater.md) for one in SQL |
| A warehouse table as a dataset | [Database datasets](vfs://guides/dataset__db.md) |
| What a model may read and hold | [Model layer rules](vfs://guides/model-layer-rules.md) |
| To check what a person sent to the data team, or to share a field that a workspace has | [Asking the data team](vfs://guides/model-layer-rules-promotion.md), then [A request to check](#a-request-to-check) |
| To test a model, keep trusted answers right, or run its tests | [Tests of shared models](vfs://guides/tests.md), and [Test a model](vfs://guides/test-model.md) to lock in answers the person trusts |
| A reusable Python analysis that reads a query's result | [Insight templates](vfs://guides/insight-template.md) |
| Whether a number or a definition is right | [Check a number](vfs://guides/check.md) |
| To move a Tableau dashboard here | [Migrate from Tableau](vfs://guides/migrate.md) |
| To retire, delete or restore a model or a field, or fix what reads it | [Delete, restore and fix](vfs://guides/fix-deleted.md) |

## How to change a model

1. **Read what exists:** `kater model show semantic.NAME` for its card, and `kater references FIELD --relation MODEL` for what reads the field. Use or change a definition that means it before you add one.
2. **Make the smallest change,** through the typed operations in [Public creation workflow](vfs://guides/public-creation-workflow.md). Write by hand only what no operation expresses.
3. **Try it where nobody else sees it:** `kater model edit` previews its change, and a workspace is changed in a copy first.
4. **Show the person the change, what reads it and whose numbers move,** and write it through `kater_apply` after their yes.
5. **Prove it.** Run the model's tests, and compare a figure before and after with `kater diff`. Same or different is its verdict, never your reading of rows.
6. **Name each field you added:** a field of the shared models shows as Verified as soon as it compiles, so the person's name is on it.

## A request to check

1. **Read it:** `kater promotion admin list --status open`, then `kater promotion admin show PROMOTION` for its definition, what it replaces, its draft and its result check. Who asked and why is in it.
2. **Look for a definition that already answers it.** When one does, say which.
3. **Check the definition** against [Modeling practices](vfs://guides/modeling-practices.md): its name, its grain, its unit, what it counts and leaves out. Read its result check, and run it again with `kater promotion admin check PROMOTION` when it is old.
4. **Say what you found and recommend one answer:** approve it, approve it with a change, or deny it with the reason that the person who asked will read. Say whose numbers change.
5. **Do what the person decides,** through `kater_apply`: `kater task move PROMOTION approve --reviewed KEY` or `deny --words REASON`, or `kater promotion admin redraft`. Never approve or deny one on your own.
