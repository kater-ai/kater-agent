---
name: make-something-to-share
description: "Make or change something other people open: a project, a dashboard, a chart, a query, a workspace, an app, a report, and a PDF or a PowerPoint of it. Also its filters, its looks and its timeline, and a plan for a goal that needs several of them."
---

This skill is Kater's guide `vfs://guides/make-something-to-share.md`.

# Make something to share

Turn what the person found, or what they ask for, into something other people open: a project, a dashboard, a report, an app, and a PDF or a PowerPoint of it. Every figure on it is live in Kater and one click from its source.

**Rules.** When `kater ai-tools list` names `rules` for this skill, read that file before you start and follow it: it is the team's own rules for this skill, and they win over this guide, except what the backend enforces. Record a new rule about using it there, as vfs://guides/record-a-rule.md says.

**Before you make a page a person reads,** read [design](vfs://guides/design.md).

## What to read

Read the page that matches before you make or change anything. Read several at once when the request needs them, such as a project with a report.

| The person asks for | Read |
| --- | --- |
| A thing to make, with choices to ask about, such as a deck or a report for a meeting | [Starting something](vfs://guides/start.md) |
| A project: a goal to follow over time, apps grouped around it, its figures, what was decided | [Projects](vfs://guides/projects.md), then [make a project](vfs://guides/projects-make.md) |
| A decision, a note, a question or this conversation on a project or an app | [The timeline](vfs://guides/projects-timeline.md) |
| A page of charts, tables and text over one workspace, with filters, to open again | [Dashboards](vfs://guides/dashboard.md) |
| A change to a tile or a chart that others read: its sort, its decimals, its kind, "this by quarter" | [Changing a chart someone else made](vfs://guides/sandbox-changing-a-chart.md) |
| A chart saved, added to a dashboard, or drawn another way | [Charts](vfs://guides/sandbox-charts.md) and [Tiles](vfs://guides/dashboard-tiles.md) |
| An app, a page for someone, a page that combines workspaces | [Build an app](vfs://guides/build-app-ui.md) and [HTML apps](vfs://guides/app.md) |
| A report to print, a PDF | [The PDF template](vfs://guides/pdf.md), with [Build an app](vfs://guides/build-app-ui.md) |
| A deck, a PowerPoint | [The PowerPoint template](vfs://guides/powerpoint.md), with [Build an app](vfs://guides/build-app-ui.md) |
| "Document this conversation", "send the team what we found" | [The chat template](vfs://guides/chat.md) |
| A report's takeaways and figures, or what changed in it this week | [Documents and snapshots](vfs://guides/projects-documents.md) |
| A workspace, a home for saved work on one subject | [Pick or start a workspace](vfs://guides/resolve-workspace.md) and [Workspaces and cards](vfs://guides/overview.md) |
| A query, so they get the same numbers again | [Build a query](vfs://guides/build-query.md) and [Query authoring](vfs://guides/query-authoring.md) |
| A measure, a dimension or a calculation on a query | [New fields](vfs://guides/new-fields.md), or [Excel formulas](vfs://guides/excel-formulas.md) for a spreadsheet formula |
| "Only show EUR", a filter on a query, a workspace or a page | [Filters](vfs://guides/filters.md) |
| How an app or a dashboard looks, a warmer theme, a new theme | [Themes](vfs://guides/theme.md) |
| A goal that needs more than one change | [Planning](vfs://guides/planning.md) and [Plans](vfs://guides/plans.md) |
| To run a plan, or one phase of it | [Run a plan](vfs://guides/run-plan.md) or [run one phase](vfs://guides/run-phase.md) |
| To delete something, bring it back, or fix what reads something deleted | [Delete, restore and fix](vfs://guides/fix-deleted.md) |
| A command of their own, a shortcut for a request they repeat | [Make your own command](vfs://guides/new-skill.md) |

## How to make it

1. **Start from what exists.** Search for a dashboard, a report or an app that already shows it, the data team's first. Change or copy that one before you make a new one, and say which one you started from.
2. **A report or a deck is a copy of the data team's.** When the data team has a report that draws the same numbers, such as their weekly report on that channel, yours is a copy of it, even when yours is about one week or one fall in those numbers: `kater new app <name> --duplicate-from <its folder> --workspace <the person's own workspace> --label "<title>"`, which makes its snapshot workflow too. Keep its charts and layout. When yours is about one week, hold the copy's queries to it with `kater filter change`, and each weekly series to the 13 weeks up to it, never its whole history: each such filter's `--label` names what it filters, such as Week, never the span it keeps. Its sentences say what happened, why and what to do next, written as [Projects: documents](vfs://guides/projects-documents.md) says, so run that workflow as soon as the page is written. Make a page from a template (`--start`) only when no report draws those numbers.
3. **Draft it where only the person sees it,** in [their brainstorm folder](vfs://guides/brainstorm.md), and show it.
4. **Say what you will make and ask once,** in one list: the project, the workspace, the dashboard, the report. When the person already said what to make, such as "Yes, make it a project", that is their yes for it. When they change one part, such as a report in place of a PowerPoint, make that part as they say.
5. **Make it through `kater_apply`, in this order:** the project; its workspace and the workspace's dashboard; then the report or deck. The workspace and the dashboard are the ones you drafted while you looked, and a dashboard not yet drafted is `kater dashboard fill <workspace>`. After research, both are part of what you make, whatever the report holds: add the workspace to the project, also when you made it before the person's yes, and its dashboard comes with it. Then add each other thing to the project.
6. **Give each thing as a link,** with one line that says what it is for. After research, that is four links, also for what you made before the yes: the project, the workspace you saved the questions in, its dashboard and the report. The project and the report give `app_url`. `create_workspace` gave the workspace's `app_url` and its `dashboard_url`.
7. **Offer what comes next:** to share it with someone, or a new one on a schedule ([Keep me posted](vfs://guides/keep-me-posted.md)).

A report or a deck says what happened, why and what to do next.
