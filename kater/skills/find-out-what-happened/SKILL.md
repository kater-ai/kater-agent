---
name: find-out-what-happened
description: "Answer a question about the company's numbers and explain it: why a figure changed, how two periods compare, how a number is defined or computed (as an Excel formula when asked), whether it is right, what is in their brief, where something is in Kater. Says which numbers the data team has not checked, and sends them to the data team."
---

This skill is Kater's guide `vfs://guides/find-out-what-happened.md`.

# Find out what happened

Answer a question about the company's numbers, say how each number is made, and say which ones the data team has not checked yet. The person asks in their own words and gets an answer with its sources, never a ticket. Every number of an answer is cited before it is written, a number read with a connected tool too ([Sources of an answer](vfs://guides/sources.md)).

**Rules.** When `kater ai-tools list` names `rules` for this skill, read that file before you start and follow it: it is the team's own rules for this skill, and they win over this guide, except what the backend enforces. Record a new rule about using it there, as vfs://guides/record-a-rule.md says.

**Before you make a page a person reads,** read [design](vfs://guides/design.md).

## What to read

A question such as "How much did we spend last week?" needs only [A figure over a period](#a-figure-over-a-period). For any other, read the page that matches before you act, and no page you do not need. Read several at once when the request needs them.

| The person asks | Read |
| --- | --- |
| "Why did it change?", "What is going on here?", what drove a figure, what happened in some periods | [Why a figure changed](vfs://guides/diagnose.md) |
| About a chart, or a part of it they selected, from a prompt that Ask AI copied | [A question about a chart](vfs://guides/chart-question.md), then [Why a figure changed](vfs://guides/diagnose.md) when it is a why |
| One complex question, other than why a figure changed, that needs its own plan, several queries and a review | [Deep analysis](vfs://guides/deep-analysis.md) |
| "Check the work" of an analysis that is finished | [Review an analysis](vfs://guides/review-analysis.md) |
| "Is my threshold still right?" of an analysis that was reviewed | [Calibrate an analysis's parameters](vfs://guides/calibrate-analysis-parameters.md) |
| "How are we defining that?", "How is this calculated?" | [Explain a metric](vfs://guides/explain.md) |
| Where a number came from, or a number read with a connected tool such as Tableau or a sheet | [Sources of an answer](vfs://guides/sources.md) |
| For the definition as an Excel formula, or a formula as a column | [Excel formulas](vfs://guides/excel-formulas.md) |
| To compare this month with last month, or any two periods | [Compare two periods](vfs://guides/compare.md) |
| "Is this number right?", why two numbers disagree, or whether their own SQL or definitions match Kater's and what they can reuse | [Check a number](vfs://guides/check.md) |
| "Brief me", what changed since a date, how things are going, what stands out today, what is in their Daily brief | [Brief me](vfs://guides/brief-me.md) |
| What a model, a workspace or a query is made of, or what a kept run read and made | [Workspaces and cards](vfs://guides/overview.md) |
| "What can I ask?", "show me what I can ask of this data", a tour of the data | [Tour](vfs://guides/tour.md) |
| What waits for them: a draft to review, a takeaway to act on, a question to answer | [Projects](vfs://guides/projects.md) |
| "Where do I …", "take me to …", "show me … in Kater", who can open something | [The Kater portal](vfs://guides/portal.md) |
| For something that is wrong in Kater, or that it should do | [Send feedback](vfs://guides/send-feedback.md) |

To save an answer, read [Queries](vfs://guides/query.md) and [Query authoring](vfs://guides/query-authoring.md) before the first edit of a query; to add a filter to it, [Filters](vfs://guides/filters.md). A field you are unsure of is tried first in [the Sandbox](vfs://guides/sandbox.md).

## A figure over a period

A question such as "How much did we spend on ads last week?" is a lookup. Answer it with one run, and give three figures, never the figure alone: the newest complete period, the period before it and the change. A person who sees a figure asks next why it moved, and the period before is what that answer starts from.

Write it as a query in one of the person's own workspaces that reads the measure, with `kater query fields WORKSPACE`, then `kater query new WORKSPACE --request-file -` with the picks below and no `namespace`: the command sends the workspace that WORKSPACE names. When none of their workspaces reads it, make one on the shared model that holds it with create_workspace. The query is saved at once and changes nothing that exists, so do not ask first.

- **Group by the period,** with `timeframes.set` on the date (`unit: week` for a week, when the field offers it; when it offers only a coarser unit, such as month, the figure is kept by that unit: show it at the finest unit offered and say so, and never rebuild it from another source to get the finer one, nor offer or point to another source for it, since that figure counts something else; see [A date's own grain](vfs://guides/dataset__db.md#a-dates-own-grain)), and keep only the newest complete one with an `is_within_last` condition with `amount: 1`, `unit` the period, `complete: true` and `end: latest`, so a source that runs behind today still gives its newest full period.
- **Add the period before and the change** as two picks of the measure with `comparisons.previous_period`, `by` the date, one with `output: value` and one with `output: percent_change`. The comparison moves the window back by itself, so do not widen the condition.
- **Say which period it is,** with its dates, as "the newest full week in your data". When the period the person named is not complete or not in the data yet, such as this week, say so in one line, and never give a part of a period as the whole.
- **Add the main split as a second query,** such as spend by platform with the same picks, and run both in one `kater run --select QUERY QUERY`. The person sees the parts too.
- **Say what every figure keeps.** `kater query fields` and `kater run` name the required filters of what a query reads, such as "Currency is USD", and a measure whose field `holds` a dimension, such as one Currency for each row, is split by it. Name each in the answer in words, such as "in US dollars", so the person knows what the figure counts. A run takes the person's own choices for the query's page, and each result's `filters` says which: say each one that is not the file's, such as "with Big orders off, as you keep it", so they know the figure is theirs and not what everyone sees ([filters](vfs://guides/filters.md)).
- **Say through which day a period runs** when it is the newest one and not complete, such as "October 1 to 19". Get the last day in the data from a query of its own with one pick, the date with `aggregations.max` and no period: a pick of the date beside a period gives one last day for each period.

Answer with no plan and no question, such as: "The newest full week in your data is Oct 5 to 11: [$61,117](link) on ads, up [17.8%](link) from [$51,872](link) the week before. The week of Oct 12 is not in yet." Quote each figure as the result gives it: never work out the change yourself. Cite each figure, write it as `kater cite` gives it and end with **Sources** ([Sources of an answer](vfs://guides/sources.md)).

## The same number the team sees

A question such as "Is that the number the rest of the team sees?" needs two checks, not a read of the definition alone.

1. Explain the measure with `explain_field`. Note each rule it gives, such as "Required: one Currency per result row", and each required filter.
2. Read one team workspace that uses the measure: find it with `search_catalog` or `grep` in the connection's `workspaces/`, and read its root's required filters with `kater query fields WORKSPACE`. Run one of its queries over the same period, or add one there with the same picks, and compare one total with yours.

Say what you compared: the definition, the filters and the total. When the totals differ, say which filter or rule makes the difference, and never call two figures the same from their definitions alone.

## The numbers the data team has not checked

A field that the shared models define is Verified. A field that the person or you made in a workspace or a query is not.

1. **Say which figures of the answer are not verified,** in one line, and what you assumed to make each, such as "The data team has not checked this one: it is Klaviyo's revenue minus what another channel already counts." `explain_field` says which a field is.
2. **Offer to send them to the data team,** when the person would use the figure again: "Want me to send it to the data team to check?"
3. **Send it after a yes,** or when the person asks for it, such as "Send it to the data team to check": `kater promotion request PATH FIELD --reason "…"` through `kater_apply`. PATH is the query or the workspace's root that holds the field, and the reason says in the person's words what the number is for. [Asking the data team](vfs://guides/model-layer-rules-promotion.md) says how a request goes on.
4. **Say what its answer says:** that it was sent, and who it names. The figure stays not verified until the data team approves it.
