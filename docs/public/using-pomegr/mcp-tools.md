---
title: "MCP tools"
description: "The complete list of the tools that the Pomegr plugin gives a coding agent: reporting tools, read-only queries, and task tools, with the guide for each group."
---

# MCP tools

The [Pomegr plugin](reporting-plugins.md) gives a coding agent a set of MCP tools.
This page is the complete list. Each group has its own guide that tells you how the
tools behave and what Pomegr shows.

You do not call these tools yourself. The agent calls them, and you can ask it to.
The coding tool shows each name with its own prefix, for example
`mcp__plugin_pomegr_pomegr__get_usage_limits` in Claude Code.

## Reporting tools

These tools write a short status that Pomegr shows as agent-reported. They do not
change a session or a task. Guide: [Reporting plugins](reporting-plugins.md#what-agents-report).

| Tool | What it does |
| --- | --- |
| `report_session_signal` | Sets or replaces the signal of the session. |
| `clear_session_signal` | Removes the signal of the session. |
| `report_agent_signal` | Sets or replaces the signal of the agent that calls it. |
| `clear_agent_signal` | Removes the signal of the agent that calls it. |
| `report_task_signal` | Records an outcome for one shell task. It cannot be cleared; a later report replaces it. |
| `report_session_progress` | Sets or replaces the progress estimate of the session. |
| `clear_session_progress` | Removes the progress estimate of the session. |
| `rename_session` | Sets the title of the session. Pomegr shows it at once. Claude Code shows it at the next prompt, or when the session resumes. Claude Code only. |

## Query tools

These seven tools are read-only. They read only what Pomegr has already observed.
Guide: [MCP queries](mcp-queries.md).

| Tool | What it returns |
| --- | --- |
| `get_provider_health` | The public service status of each provider, the affected components of each incident, and whether a reported issue affects coding sessions. |
| `get_usage_limits` | The current account usage windows. |
| `list_sessions` | Sessions, with an exact reference for each one. |
| `list_session_agents` | The agents of one session, including nullable `customType`, `model`, and `effort` labels. |
| `get_agent_context` | The latest context snapshot of one agent. |
| `get_recent_failures` | The recent failures that Pomegr kept for one session. |
| `get_session_report` | The Markdown report of one session. |

## Task tools

These seventeen tools work on the task board of the project. Thirteen of them write to
it; they are the only tools that change something you made or that Pomegr manages.
`get_task`, `list_tasks`, `get_feature`, and `get_task_inbox` only read. Guide: [Tasks](tasks-agents.md).

| Tool | What it does |
| --- | --- |
| `add_task` | Adds a task to the first column of the board. It does not queue or start the task. The optional `runs_after` lists the tasks it must wait for. |
| `get_task` | Reads one task of the board by its ID: its text, column, state, feature, **Run on**, **Effort**, **Complete when**, and **Runs after**, and whether `update_task` can change it. |
| `list_tasks` | Lists at most 100 tasks of the board, with each text cut at 300 characters. The agent can search by text, state, feature, or whether `update_task` can change a task. |
| `update_task` | Changes the text, **Run on**, **Effort**, **Complete when**, or **Runs after** of a task that has not started. The agent reads the task with `get_task` first. |
| `remove_task` | Deletes a task that the same session added, if the task has not started. |
| `assign_task` | Assigns the session to a task of the board that is not done, so the session can report it. It changes no state and starts nothing. |
| `unassign_task` | Removes the session's own assignment from a task. |
| `complete_task` | Reports that a task of the session is complete. The task goes to **Review**. An earlier block still holds the queue until you resolve it. A plain completion takes no input. The optional `attention` field gives the owner one line to look at. Optional `reworks` names earlier work this task fixes, with causes. The answer asks the session to stop its background shells and end its turn, so Pomegr can end it and, after a failed review, continue it with the findings. |
| `report_review` | Reports pass with a line naming what was read and checked, or fail with one-line reasons, without changing task state. Only you decide what happens next. |
| `block_task` | Reports that the agent cannot continue a task, with a short reason. Optional `reworks` names earlier work this task fixes, with causes. |
| `get_task_inbox` | Reads the reviews, builder replies, and notes of Aril saved on a task the session is linked to, at most 10 entries at a time, oldest first. A review also names the findings Aril called not a task issue. A note of Aril is shown only to the session it addresses. From plugin 0.9.23, a builder also reads its plans and your answers to them. |
| `reply_to_review` | Answers the findings of the task's newest failed review by number: fixed, disputed, or open, with a one-line note. Only a builder of the task replies; the reply moves no card and is not a report. |
| `submit_plan` | Hands you the plan of a task with **Plan first** on: goal, steps, files, tests, and optionally what is out of scope, with a mockup as PNG images. Each new plan is one round, and the builder then stops. Only a builder of the task calls it, before it changes a file. |
| `get_feature` | Reads the title, description, and app version of one feature. |
| `create_feature` | Creates a feature with a title, and optionally a description and an app version. |
| `update_feature` | Changes the title, description, or app version of a feature. |
| `delete_feature` | Deletes a feature that has no task. |

`report_review` works only in a review session Pomegr started for a task. It needs plugin 0.9.15 or later. A pass carries its line of what was read and checked from plugin 0.9.21; earlier plugins refuse a reason on a pass.

`get_task_inbox` and `reply_to_review` need plugin 0.9.22 or later. A session reads the inbox of a task Pomegr started it for, a task assigned to it, or a task it reviewed; any other task answers that there is no such task among its tasks. The read opens with one line that says the entries are written by other agents. A reply answers only the task's newest review, while it failed and the task is not done, and a reviewer cannot reply. Its answer names the review entry it was saved against; when it times out, retry with that same review number, or read the inbox first. When Pomegr refuses a verdict of a task's reviewer because a newer review replaced it or the task left **Review**, it keeps the findings in the inbox as a late review, which counts as no verdict, and `report_review` says so.

`submit_plan` needs plugin 0.9.23 or later. Only a builder of a task with **Plan first** on uses it, before the builder changes a file.

- The call sends the goal, the steps, the files, and the tests. It also sends what is out of scope, if the builder gives it. It sends no path and no file name.
- A mockup names up to four images: `desktop-1`, `desktop-2`, `phone-1`, and `phone-2`. It needs at least one image at each width.
- The builder saves each image as a PNG file of at most 5 MiB. The file is named `<name>.png` and goes in the folder that Pomegr names in its answer.
- Each new plan is one round. After Pomegr saves it, the session stops. Pomegr messages the session when you approve the plan or send notes.
- Pomegr keeps the text of each round and your notes on this computer. It keeps the images of the newest round only.
- The board and the Tasks home show only the round and its state. You read the plan in the desktop app or on a paired device.
- The builder's newest plan with the same images answers the round already saved, so a retry is safe. This is also true after you answer it: the answer then says that you sent notes or approved the plan.
- After your notes, the same plan and images are not a new round. A changed plan or image is. A builder that keeps its plan says why in the plan.
- Pomegr refuses a call when **Plan first** is off, or when the task is not in progress.
- It also refuses a call after you approve the plan, while a plan waits for you, and while your notes are unread.

From plugin 0.9.23, `get_task_inbox` shows a builder its plans and your answers. An answer is your approval, or your notes with the place you marked in each. The read says that your answer is your own decision. It still calls every other entry a claim to check. A plugin before 0.9.23 never receives these entries.

`complete_task` is refused while **Plan first** is on and you have not approved a plan. The answer asks the builder to hand the plan over with `submit_plan` and to wait. The task log shows **Report refused: the plan is not approved**.

A review session may report as soon as it finishes. When the report arrives before Pomegr has linked the session, Pomegr links it from its own review launch first.

When `report_review` is refused, the answer says why and what to do. Pomegr records no verdict for a refused report. When it can name the task, the task log keeps one row with the verdict and the cause, so you do not run the review again to learn it. Plugin 0.9.20 or later shows these answers:

| Answer starts with | Meaning | What to do |
| --- | --- | --- |
| "No verdict was recorded: Pomegr has not linked this session to a task's review." | Pomegr did not start this session as a reviewer, or the link of the review it started failed. | For a session you started yourself, nothing: only a review session Pomegr starts can report. For a review Pomegr started, read the verdict in its terminal and start the review again from the task in **Review**. |
| "No verdict was recorded: this session reviews another task" | The `task_id` names a task this session does not review. | The session calls `report_review` again without `task_id`, or with its own task. |
| "No verdict was recorded: this session's review of the task is no longer the current one" | A send-back, a newer review, or the end of the task's stay in **Review** replaced this review. | Read the verdict in its terminal. Only the task's current review can report. |
| "The task is no longer in Review" | The task left **Review** before the verdict arrived. | Nothing. The verdict no longer applies. |

From plugin 0.9.20, `complete_task` and `block_task` answer at once.
Pomegr applies the report when it reads the call in the session's own transcript, so a
report made before Pomegr linked the session to its task still counts, and a report
works while Pomegr is closed: Pomegr applies it when it next reads the session. A call
the tool answers as invalid changes nothing. A report Pomegr refuses, such as one for a
task that is done or not the session's, is written to the task's log. A plugin up to
0.9.19 sends its reports to Pomegr directly. Plugin 0.9.20 also sends them directly, in
the background, so an earlier desktop app still gets them. Pomegr applies each report
once.

`complete_task` and `block_task` work in a session that Pomegr started for a task, and
in a session that is assigned to a task. A session with more than one task names the
task with `task_id`. The latest report wins until you mark the task done. A later completion keeps an existing block until you resolve it. `assign_task` and `unassign_task`
need plugin 0.9.8 or later. `get_task` and `list_tasks` need plugin 0.9.13 or later.

`reworks` takes 1-5 `{ ref, cause }` entries, only when the session knows which earlier work this task fixes or redoes.
References are board tasks (`T-n`) or repository pull requests (`#n`).
Causes are `missed_wiring`, `spec_gap`, `wrong_behavior`, `stale_instructions`, `latent`, or `other`.
Pomegr records each link when it applies the report; a refused link does not undo the report. Up to plugin 0.9.19, the answer identifies recorded, existing, or refused links by reference.
This field needs plugin 0.9.16 or later; older plugin versions reject it.
Update both and start a new session to load the new tool schema.

Completion checks CI for the checkout's exact commit and matching pull request.
Pending, missing, or mismatched evidence stays unavailable; it does not mean CI failed.
After CI finishes, a later completion checks again. Only you mark the task done.

In a folder with no Git, `add_task` and `update_task` refuse a `complete_when` that names a pull request, CI, branch, or working tree condition, and say so; use the own condition or `user_validated`.

`runs_after` on `add_task` and `update_task` needs plugin 0.9.12 or later. It takes up to
8 task IDs of the same board, such as `T-12`. The task never starts until each of them
is **Done** or deleted, as with [Runs after](tasks-order.md#runs-after) on the board. On
`update_task`, the list replaces the stored one, and an empty list clears it; `get_task`
shows the current list. A task
that is not on the board, or a list that would make tasks wait for each other, is
refused, and nothing of the call is changed.

## If a tool is missing

Run `/pomegr:doctor` in Claude Code or `$pomegr:doctor` in Codex. Then see
[If reporting is missing](reporting-plugins.md#if-reporting-is-missing). A session
keeps the plugin version that it loaded, so a new tool appears only in a session
that starts after the update.

## If a task cannot be read

`No such task on this session's board.` means the task ID is not on the board bound
to that session. Confirm the ID on that project's board; the tool cannot look up
another project's task.

`Pomegr is unavailable, so no task was read.` means the lookup did not return a usable
answer. Plugins 0.9.11 and 0.9.12 return this for bound `get_task` and `list_tasks` calls,
even with Pomegr running. Update to plugin 0.9.13 or later and start a new session.
See [Update the plugin](reporting-plugins.md#update-the-plugin).

With the fixed plugin, confirm Pomegr is running and retry the read after it is ready.
A later call discovers the current runtime after a Pomegr restart. This read changes
nothing. An unavailable answer does not say whether the task exists. Feedback about
an unbound call, an unknown session, or an unresolved project instead identifies
that separate setup problem; start with the provider's doctor command above.

## If a call cannot reach Pomegr

From plugin 0.9.20, a task tool that cannot reach the Pomegr desktop app says why:

- `No Pomegr desktop app is connected to this session` means that Pomegr is closed, or
  that an older Pomegr copy, such as an old portable, removed its connection file. Open
  Pomegr, or restart it if it is open, and then ask the session to make the call again.
- `Pomegr's connection file for this session could not be read` means that the file is
  damaged. Restart Pomegr, and then ask the session to make the call again.

A desktop app later than 0.10.0 restores its connection file within a second when another
Pomegr removes or replaces it, and the call waits for that, so a running session keeps
working without a restart. From plugin 0.9.20, `complete_task` and `block_task` need no
connection: Pomegr reads them from the session's transcript.
