---
title: "Board and task states"
description: "Move and find cards on a task board, see when Pomegr moves a card, and read what each task state means."
---

# Board and task states

A board has five fixed columns: **Backlog**, **Ready**, **In progress**, **Review**,
and **Done**. A card's column shows where the work is; its state shows what Pomegr
observed. For the main path, see [Tasks](tasks.md).

## Open a board

Select **Tasks** in the sidebar.

- **Needs you** lists the tasks that need review, are stalled, or are blocked by their
  agent, newest first. A row opens that task's board.
- **Boards** shows each project with its queue, the number of tasks in each column,
  and when a task last changed. Select a project's name to open its board.
- On a board, the heading is the project's name. **Tasks** above it returns to the
  home, and the small arrow beside the heading switches project.
- A project's own **Tasks** tab opens the same board or offers **Create board**.
- Without a board, select **Create board** in the compact row or the picker's **No board yet** group.
- Creation needs the desktop app or a paired device allowed to change boards.
- A created board stays listed with zero tasks, including after you delete its last task.

## Read a board

- **The queue strip** is the first block. Its switch turns the queue on and off, its
  word says whether the queue is on, off, paused, or blocked, and one line says what
  happens next, such as "Next: T-25, after T-21 is done". **Queue settings** opens the
  start gates and the schedule. The strip shows no usage figure.
- **Feature chips** show **All** and the three features with the most open tasks, each
  with its number of tasks. **More** lists the other features with their numbers.
  Select a chip, or a feature in **More**, to show only that feature's tasks, and
  **All** to show every task. On a phone the row is **All**, the selected feature, and
  **More**.
- **Ready** starts from the top, and its header says so. **In progress** says what
  starts next when nothing runs, or how to start the queue.
- **Done** is a short list of finished tasks, newest first, with how long ago each
  changed. Select **Show all** to see the rest.
- A card shows its ID and feature, a title, and one line with the model and effort that
  ran, or the planned ones before it ran. A **Session** link ends that line once the
  task has a session. A card that waits for another task says "After T-13". The card
  never shows a difference between the planned and the observed model: the task window
  does.
- **Log**, **Scorecard**, and **Promote issues** are at the top right, where they apply.
- On a phone the lanes are tabs, **Backlog**, **Ready**, **Running**, **Review**, and
  **Done**, each with its count. The board opens on **Review** when it holds a task.

You cannot add, rename, reorder, or delete a column. Moving a card to **Done** also accepts its task.

## Move cards

- **Move a card.** Drag it to another column, or between two cards. A line shows where
  the card will land, and a long column scrolls while you hold the card near its top or
  bottom. Dragging is off while a feature chip is selected.
- **Move a card from the keyboard.** Focus the card to reveal four buttons, such as
  **Move T-3 up** and **Move T-3 to the next column** (T-3 is an example). Arrow keys
  move between the buttons.

### Cards Pomegr moves

Pomegr moves a card to another column when its task changes state:

| When | The card moves to |
| --- | --- |
| The task's session starts and links to it | **In progress** |
| The task becomes **In review**: the agent reported it complete | **Review** |
| The task becomes **Done**: you chose **Mark done** | **Done** |

- **Blocked by agent** and **Stalled** do not move a card. It stays where it is,
  normally **In progress**, and holds the queue. A card in **Review** does not hold the
  queue.
- **You can still move a card by hand.** It stays where you put it until its task's
  next state change in the table, which moves it again.
- Moving a card to **Done** also accepts the task, like **Mark done**. Its dependent tasks can then become eligible.
- A move within **Done** also accepts an unfinished card already there. Reading the board never accepts a task.
- Other moves do not change the task's state. Moving a Done card elsewhere does not reopen it.
- The card lands last in its new column.

### Queued cards stay in Ready

- **Add to queue**, a start time, and **Requeue task** put the card in **Ready**, last.
  A card already in **Ready** keeps its place.
- A **Queued** or **Scheduled** card cannot be moved to another column until you choose
  **Remove from queue** or its session starts. **Remove from queue** leaves the card in
  **Ready**.
- The queued cards in **Ready** read top to bottom in the order the queue starts them,
  whatever their feature. Cards that are not queued keep their place between them.
- **Reorder by moving cards.** Drag a queued card above or below another in **Ready**,
  or use its move up and move down buttons. It lands where you drop it. A feature never
  moves a card.
- **Cards that run in parallel** sit together in a frame marked **Parallel**; see
  [Parallel tasks and Runs after](tasks-order.md).

## Find a task

Press **Ctrl K** (**⌘ K** on a Mac), or select **Search tasks** in the top bar, while
the board is open. The search looks at the board of the project you are on, and
lists its tasks before the usual destinations.

- **What it matches.** The task ID, the task text, the session title, the feature, the
  column, the chip, and `#` with an issue number, such as `#133`. Every word you type
  must match.
- **Choosing a task.** The desktop app opens the task. A same-computer browser shows the
  card on the **Board** and selects **All** if a feature chip would hide it.
- The search reads nothing new: it uses the board already on screen, and what you type
  is not stored.

## Read a task's state

| State | Meaning | Set by |
| --- | --- | --- |
| **Not queued** | On the board, not in the queue. | Creating the task, or **Remove from queue**. |
| **Queued** | Waiting for its turn and the start gates. The next one reads **Queued · next**, and **Next** on its card. | **Add to queue**, or **Requeue task**. |
| **Scheduled** | Queued with its own start time. | Setting **Start at** on the task. |
| **In review** | The agent reported complete. The task window shows each checked condition's result and the agent's attention line, if it gave one. | Pomegr, when it verifies the report. |
| **Stalled** | The session ended without a report. | Pomegr, once the session's end is established. It leaves Stalled when that session reports or works again. |
| **Blocked by agent** | The latest report says the agent cannot continue. A later completion changes the task to **In review**. | The agent sets the block; you resolve it. |
| **Cut off by a restart** | A restart of the computer or of Pomegr ended the task's build or review session before it reported. | Pomegr, when it finds that session's terminal gone after a restart. It clears when the session is resumed or the task moves on. |
| **Conflicts with its base** | The task's open pull request picked up a conflict with its base branch while it waited, for example after other merges. A blocked or stalled task keeps its state first, as in **Stalled · Conflicts with its base**. | Pomegr, when it reads the pull request. It clears when the conflict clears or a new commit is pushed. |
| **Done** | You accepted the task. An agent's report never sets it. | You, with **Mark done** or a move to **Done**. |

A task has no **Running** state. Once a session is linked to a task that has no outcome
yet, its state is that session's observed state, such as **In progress** (see
[Sessions and agents](sessions-and-agents.md#read-a-sessions-state)). Until Pomegr has
observed the session, the task keeps its own state, so a state is never shown
and then taken back.

**Stalled** means Pomegr observed the session end with no report, not that the work
failed. Pomegr confirms the end with a second reading about 20 seconds after the first,
so a session that reads as ended for a moment does not stall its task. If the same
session reports or works again later, the task leaves **Stalled** by itself.

**Cut off by a restart** names a session that Pomegr started in its terminal and that a
reboot, a crash, or a restart of Pomegr's terminal ended before it reported. Open the
session and choose **Continue** to bring it back. When Aril and the project's Autonomy are on and an
agreement allows **Start** (for a builder) or **Review** (for a reviewer), Pomegr resumes
the session once by itself, in its own folder, and asks it to check its working tree and
branch, finish, and report. A session cut off a second time waits for you. Pomegr never
resumes a session you continued yourself, or one that reported or was sent back since.

**Conflicts with its base** comes from Pomegr's conflict watch. While a task waits with an
open pull request (in review, blocked, stalled, or back in progress after a report), Pomegr
reads whether GitHub can merge it: when the base branch moves, and every 15 minutes
otherwise. When the pull request conflicts, the task log says so once and Aril is told. When
the task passed review on that commit, an agreement allows **Send back**, and the task has
send-backs left, the task goes back to its builder, who updates the branch and reports again,
and the review then checks the new commit. Otherwise, for example for a blocked or stalled
task, Aril tells you in the chat and says what it would do. While the builder is back at work,
Pomegr tells Aril only once the task waits again. A task that waits for your
validation goes back to its builder the same way. The watch uses your own GitHub CLI sign-in, and a merged or
closed pull request ends it.

## Read a card

A card shows the task ID, its feature, and its title. A tag is a `#word` in the task
text, such as `#backend`. It shows as a small label under the title.
[Tag a task](tasks-create.md#tag-a-task) explains the rule.
The card also shows the planned model and effort, and **Open session** when a session is
linked.

- **The column says the state.** A card shows its state label only when its column does
  not already say it. A **Queued** card in **Ready** has no label.
- **Next.** The card that starts next in **Ready** reads **Next**.
- **The border.** A green border means the session works. An amber border means the task
  needs you: **In review**, **Stalled**, **Blocked by agent**, or a session that
  needs input.

## Board limits

A board holds up to 2000 tasks and 50 features. A feature title is up to 80 characters,
its description up to 2,000, and its app version up to 40.

A board you made before the columns were fixed keeps every task. A column you moved
goes back to its place. A column you added or renamed is removed, and its cards move to
the end of **Backlog** in the order they had. A renamed column that Pomegr moved cards
to is the exception: it gets its fixed name back and keeps its cards.
