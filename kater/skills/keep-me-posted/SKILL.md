---
name: keep-me-posted
description: "Tell the person when something matters: follow a number, or run a report, a brief or other steps on a schedule, and change, pause or stop one. Also send (push) rows to HubSpot, Klaviyo or a webhook. Also remember what they say about themselves or how they want things done."
---

This skill is Kater's guide `vfs://guides/keep-me-posted.md`.

# Keep me posted

Tell the person when something matters, without their asking again: follow a number, or run work on a schedule. Also keep what they want remembered about them.

**Rules.** When `kater ai-tools list` names `rules` for this skill, read that file before you start and follow it: it is the team's own rules for this skill, and they win over this guide, except what the backend enforces. Record a new rule about using it there, as vfs://guides/record-a-rule.md says.

**Before you make a page a person reads,** read [design](vfs://guides/design.md).

## What to read

Read the page that matches before you set anything up.

| The person asks | Read |
| --- | --- |
| "Tell me when it changes", "keep an eye on this", "follow this", "tell me if it drops below 3" | [Follow and markers](vfs://guides/follow.md) |
| "Draw a line at 3", "show the average" on a chart | [Follow and markers](vfs://guides/follow.md) |
| "Send me a new one each morning", a report or a deck that gets new numbers on a schedule | [Schedule a workflow](vfs://guides/schedule-workflow.md) and [Documents and snapshots](vfs://guides/projects-documents.md) |
| A weekly digest, a Monday brief, a brief of the numbers they follow | [Digest](vfs://guides/digest.md) |
| "Send these rows to Klaviyo", "push this to HubSpot every morning" | [Workflows](vfs://guides/workflows.md), Pushes |
| "Each Friday, check …", steps that run on their own, or a change, a pause or a stop of one that does | [Schedule a workflow](vfs://guides/schedule-workflow.md); [Workflows](vfs://guides/workflows.md) has each kind's file |
| One query's fresh figures in Slack at a set time | [Schedule a Slack DM](vfs://guides/schedule.md) |
| What is in their Daily brief, or to change it | [Brief me](vfs://guides/brief-me.md) |
| "Remember this about me", "set up what you remember about me", "what do you know about me", "forget that" | [About you](vfs://guides/about-me.md) |
| "Finish setting up Kater with me", a first chat with someone new | [Onboard](vfs://guides/onboard.md) |
| "From now on …", a correction, what worked after a long search | [Record a rule](vfs://guides/record-a-rule.md) |

## Which one

- **A follow** tells them only when a number meaningfully changed, or crosses the line they set. It costs no model key and needs no steps. Choose it for "tell me when" and "tell me if".
- **A schedule** gives them something each time, whether the numbers moved or not. Choose it for "each morning", "every Monday" and "send me".

Set up the one their words name and do not ask which. When they name neither, recommend the follow.

## How to set it up

1. **Find the number, the report or the workflow** they mean: the one they have open, or the one this conversation made.
2. **Say in one sentence what they will get, when, and where:** the time with its time zone, and their inbox, Slack or email. When they give an end, such as "until the sale ends", say the day it ends.
3. **Set it up after their yes.** A request that already names the thing and the time, such as "Send me a new one each morning", is their yes for a schedule of their own.
4. **Say when the first one comes,** with its link, and how to stop it.

Never say that something is set up before the command's result says so. When a part cannot be done, such as an end date, say it in plain words and say what you set up in its place.
