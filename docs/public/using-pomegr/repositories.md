---
title: "Projects"
description: "Browse the projects Pomegr has observed, see which files their sessions changed, and read what Git shows beside them."
---

# Projects

## Choose which projects to observe

New projects wait at the top of **Projects** until you choose **Add** or **Ignore**.
Pomegr does not read their sessions while they wait. **Add** starts observation and
loads past sessions. **Ignore** keeps the folder out of observation. Use **Undo**
on the same page to change a decision.

Pomegr counts session files by folder name. It does not open them until you add the project.
So a waiting project shows an approximate count: **A few sessions** for 1 to 9, then **About 90
sessions** to the nearest ten, and from 100 to the nearest fifty. After **Add**, its card shows
the real count. A waiting project whose folder no longer exists shows **Folder gone**.

In the desktop app, a waiting project also shows its folder path, so that you can tell what
you add or ignore. A browser and a paired phone show no path.

Folders with the same name appear as one row with a count, for example **repo** with
**214 folders**. **Ignore 214** or **Add 214** answers all of them at once, and **Show each
folder** lists them so that you can answer one alone. **Ignore all** and **Add all** under the
list answer every waiting project.

Choose **Ignored** to add a project later. There you can choose **Ask me** or
**Add automatically** for new folders. Automatic adding does not add ignored projects.
In an added project's **Overview**, **Ignore project…** pauses its queue and hides its
stored work. Nothing is deleted, and adding it again restores the stored work. A session
Pomegr started keeps running until it ends. A paired phone can choose Add or Ignore
where paired board actions are allowed.

**Projects** lists Git repositories and plain folders. A project with tasks, an Aril thread, or a manual registration stays listed without sessions.
Open a
project to see the files its sessions changed, and open a session's
**Repository** tab to see what that one session touched. Pomegr reads all of it
locally and read-only, and its file history is partial by design.

## Find a project

1. Select **Projects**. Each card shows the project name, how many
   sessions run now and when it was last active, a circle for each coding tool
   it has sessions of, a bar for each of the last 14 days of sessions, its live
   and session counts, and a setup badge.
2. Choose **Needs attention** or **Live now** to narrow the cards.
3. Select a card to open the project.

To find a project by name, select **Search projects** in the top bar, or press
Ctrl K (⌘ K on a Mac). On the **Projects** page the search lists every
project, new and ignored ones included:

- Choose a project to open it.
- A project marked **New** waits for you. Choosing it goes to its row in
  **New projects**, where you add or ignore it.
- A dimmed project marked **Ignored** is one you ignored. Choosing it opens the
  **Ignored** filter at it, with **Add to Pomegr**.
- **Show the n on the Projects page** filters the page by your words. Select
  the **Matches** chip's × to clear the filter.
- Press Backspace in the empty field, or select the × on the **Projects** chip,
  to search all of Pomegr. **Back to Projects only** returns to the projects.

A card with tasks shows their count, including Done, where board reads are allowed. An empty board alone does not keep a project listed.
Its board, chat, and recorded sessions remain available from their usual pages.

### Add a project

1. In the desktop app, select **+ Add project** in the **Projects** header.
2. Choose a folder in the system picker.
3. Read the result below the header, then select **Open board** or **Open**.

A Git folder adds its repository. A folder inside a repository or a linked worktree adds the main repository.
A folder without Git adds a folder project. Selecting an existing project opens that project without making a duplicate.
The registration survives a restart. Cancelling the picker adds nothing.
Browsers and paired phones read the shared list but cannot add a folder by hand.

The setup badge summarizes the optional Pomegr plugin and reporting policy (see
[Reporting plugins](reporting-plugins.md)). It is a local observation, and
sessions appear without either. **Ready** means nothing needs attention.
**Setup unverified** means Pomegr is still checking, or could not verify the
setup. **Reporting off** means agents in the project do not report their
state to Pomegr. When a setup needs you, the card adds a short line with
**Set up** that opens the tab where you fix it. Every card with that line is
listed under **Needs attention**, and no other card is.

## Open a project

The header shows live and history counts and the coding tools observed.
**View sessions** opens **Sessions** for this project; select the close
button on its **Project:** chip to list every session again. The tabs are:

| Tab | What it shows |
| --- | --- |
| **Overview** | Counts, last activity, setup cards, and the five most recent sessions. |
| **Files** | Files that recorded sessions changed, with each file's history. |
| **Git** | Recent commits from the newest live session's working tree, and the merge method Pomegr uses; see [Merge method](#merge-method). |
| **Tasks** | A link to the project's task board on the **Tasks** page, where tasks queue and start sessions; see [Tasks](tasks.md). |
| **Plugin** | Plugin installation state for each coding tool; see [Reporting plugins](reporting-plugins.md#check-the-setup-in-pomegr). |
| **Context inventory** | A saved diagnostic of what a coding tool loads first, what stays on demand, and what it reserves for compaction. |
| **Reporting** | The project's reporting policy. |

**Git** shows "Commits appear while a session in this repository is live." until
one is. **Plugin** and **Context inventory** change only from the desktop app,
after a confirmation; a browser shows what Pomegr last observed or saved.
The **Tasks** page changes only from the desktop app; a browser on the same
computer reads the board.
Branch, working-tree, and pull-request detail is not on the project page: it
appears per session, in the **Repository** tab described below.

### A folder with no Git

A folder that is not a Git repository is a project too. Its card and its
**Overview** show the chip **Folder, no Git**, and its page has no **Git** tab.
It has a board, tasks, task starts, and an Aril chat like any other project. It
has no branch, worktree, pull request, CI, or commit, so Pomegr reads none for it.
A task of a folder project starts in the folder itself, never in a worktree, and
waits while another session works in the folder. **Open folder** opens the project's
folder, and Aril offers no merge, pull request, or branch delete for it. A folder inside a Git repository
is not a folder project: it belongs to that repository.

### Merge method

The **Git** tab holds, under the commits, the method Pomegr uses when it merges a
pull request of this project, such as with **Merge on green** (see
[Aril's settings for merging and reviewing](tasks.md#arils-settings-for-merging-and-reviewing)):

- **GitHub's only allowed method** (the default) uses the one method the
  repository allows on GitHub. If GitHub allows more than one, Pomegr merges
  nothing until you choose one here.
- **Squash**, **Merge commit**, or **Rebase** uses that method when GitHub
  allows it. If GitHub does not allow it, Pomegr merges nothing.

When Pomegr does not merge because of this setting, the task log and Aril's
follow-up say so. Change the setting and Pomegr tries that pull request again.
Only you change it: in the desktop app, or on a paired phone while
**Settings › Aril** lets a paired phone change settings. Aril reads it and may
suggest a change, but cannot change it.

## See the files sessions changed

1. Open **Files**. The number beside each file or folder counts the recorded
   sessions that changed it.
2. Search with **Find a file anywhere in** the project. **With session history
   only** hides files without a recorded change, and **Include historical
   files** adds deleted files.
3. Select a file. Its sessions appear newest first, each with an edit count and
   its agents. A **Created**, **Deleted**, or **Moved** chip marks the rarer
   kinds; a plain edit has none. **Copy path** copies the file's
   project-relative path. Select a session to open its **Repository** tab.

![The Files tab in dark theme: a project file tree with session counts, and the history of app/Dashboard.tsx, 11 recorded sessions newest first.](../images/repositories/files-tab.jpg)

*The Pomegr project's own repository, built from real recorded development
sessions and captured on 2026-09-30, cropped to the tab bar and Files view.*

> **Note:** File history covers recorded Write and Edit operations, including
> Codex patches. Shell commands, builds, and external editors can change files
> Pomegr never records, so a missing entry does not mean a file was unchanged.
> An edit count is recorded operations, not lines or commits.

## Read a session's Repository tab

Open a session and select **Repository**. The top bar shows the recorded branch,
its comparison with the default branch, commits in the session, and any pull
request. For a session that is no longer live it says "Recorded at the session's
last live check": Pomegr shows what it recorded then, never today's working tree.
The commit count (for example "3 commits in this session") counts every commit on
the branch during the session, including other people's, so it does not attribute
them to the session.

For a live session, one tree lists every changed file in the session's folder,
beside one continuous scroll of their diffs. The line above the scroll names what
the diffs compare with, such as the default branch at the merge base plus
uncommitted changes. A dot marks each file the session touched: a recorded change,
or a file in a commit made while the session ran a Git command. **All** and
**This session** filter the tree, and the search finds a file by its path. The file
in view is highlighted in the tree as you scroll, and selecting a file in the tree
jumps to it. On a phone, the bar above the diffs names the file in view and opens
the tree.

Pomegr reads a diff only as its file comes into view. A binary file, a diff too
large to show, or a file that can hold secrets shows one line instead of a diff.
An image file (PNG, JPG, GIF, WebP, or SVG) shows the image instead: the new image
for an added file, **Before** and **After** for a changed one, and the old image for
a deleted one, each with its size in pixels, its file size, and its type. An image
above 5 MB shows one line instead.
For a session that is no longer live, the tree lists the files it touched and the
files uncommitted at its last check. Each touched file shows what was committed by
the session's last check, read from Git's own history, never from the folder as it
is now. A file that was still uncommitted then has no diff, and neither does a
session whose commits Git no longer holds or that ended before Pomegr recorded them.

Under each file's name, one line names the agents that changed it, with their
model, the kind of change, its change count, and its time. A file only a session
commit changed shows "Committed by this session · no recorded agent edit" instead,
and a file someone else changed shows "Not changed by this session". Pomegr matched
the commit by time to a Git command the session ran, so it cannot tell which agent
changed the file, and a commit someone else made in those same seconds would match
too. Pomegr never attributes a Git-observed file to an agent or
counts it as a recorded edit.
