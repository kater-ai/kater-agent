---
name: daily-brief
description: "The Daily brief. Use it when the person asks for: What is in the person's brief, what stands out today, the projects they follow."
---

This skill is Kater's guide `vfs://guides/daily-brief.md`.

# The Daily brief

The Daily brief is Kater's own brief for one person: the things that stand out today in everything they can read, the projects they follow, what waits for them, what the numbers they follow said, and those numbers. It is written in code from a ranking kept each night. No model writes it, and no file holds it. Each morning at the person's time, it opens a row in their inbox, and a Slack DM or an email of it when they choose. A follow that tells the brief and also a Slack DM or an email sends no second message when its number changes within an hour of the brief's time and the brief goes to the same place: the brief's message carries it and names it first. Otherwise that message arrives on its own.

## Read it

Run `kater brief` when the person asks what is in their brief, for their Daily brief, or what stands out today. It reads the brief, the projects they follow and what waits for them at the same time, and answers in one call. Answer from it alone, in the order it gives:

1. **The one thing** (`one_thing`): its `headline` and the `line` under it when there is one, which name its figure and value, then its facts. When the person asks why it stands out, answer from `unusual`.
2. **What moved** (`moved`): each card in one line, its `headline`, then its `line` when there is one.
3. **My projects** (`projects`): each project in one line with its state, such as "Its test ended and it has no readout".
4. **Needs me** (`needs_me`): each `heading` with its `count`, which counts what the heading names, and its newest title.
5. **What they follow that meaningfully changed** (`followed_changes`): each followed number that meaningfully changed in the last day and that neither The one thing nor What moved shows, for a follow that tells them in the brief. It is there only when it has rows.
6. **Following** (`figures`): the numbers they follow, the ones that stand out first.
7. **Recommended** (`recommended`): the figures selected for them that they do not follow. It is there only while Also select figures from what I use is on.

The brief and For you give a person a figure that an app shows when they can read that app and its workspace. A figure that no app shows comes from its workspace's data, so it reaches only a person with execute access on that workspace, as a run does.

`headline` is the page's title, which counts what stands out: the one thing, What moved and each followed number that meaningfully changed. Every value is Kater's, from stored rows: cite it as it is, and do not run a query to check it. A section the person turned off is not in the answer. When `ranking` is in the answer, the figures are being ranked again now: say so, and give the rest. With `set_up` false, the person has no brief yet: say what the brief would select for it, from `kater_selects` and `projects_to_follow`, and that they start it on the brief's page, `/brief`, which `kater open /brief` opens.

To talk a card through, show where it points with `kater open --new` and its `open` address, or read it as [diagnose](vfs://guides/diagnose.md) says. A figure's `field` and `workspace` name where it comes from.

## Change it

The person changes their brief on its page in Kater, with Edit brief: its sections, its time and days, and Slack or email.

- **Following**: the numbers and the projects the person follows, the same list as the star on a chart. Add a number with `kater follow add QUERY --figure FIELD[:ROW]`, and take one out with `kater follow remove`. Following a project follows its figures. Its value is the one last stored, and the brief reads a follow at its next read. See [follow](vfs://guides/follow.md).
