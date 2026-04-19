---
name: dev-standup
description: Generate a daily standup summary from git history. Use when asked for a standup, daily summary, what was done today, yesterday's work, git summary, or progress report for a project or repo.
---

# Dev Standup Generator

## Purpose

Read the git log of a specified repository and produce a clean standup summary covering what was done, what is in progress, and any blockers mentioned in commit messages.

## Instructions

Follow these steps in order. Do not skip steps. Do not summarize before completing all reads.

### Step 1 — Get the repo path

If the user provided a path, use it.
If not, ask: "Which project folder should I summarize? Provide the full path."
Do not guess or assume a default path.

### Step 2 — Read recent git log

Run this exact command in the repo directory:
git log --oneline --since="48 hours ago" --author-date-order
If the output is empty, run:
git log --oneline -10
And note that no commits were found in the last 48 hours.

### Step 3 — Check for uncommitted work

Run:
git status --short
Note any modified or staged files.

### Step 4 — Format the standup

Produce output in this exact format:

---

**STANDUP — [DATE]**
**Project:** [folder name]

**✅ Done**

- [one bullet per meaningful commit, plain English, no hashes]

**🔄 In Progress**

- [files modified but not committed, if any]
- [if nothing: "Nothing in progress"]

**🚫 Blockers**

- [only include if commit messages contain words like: blocked, waiting, broken, issue, bug, todo, fixme]
- [if nothing: "None"]

---

### Step 5 — Guardrails

- Do NOT read file contents. Only read git log and git status output.
- Do NOT make assumptions about what code does.
- Do NOT run any commands outside of git log and git status.
- Keep bullets to one line each.
- Translate commit hashes and jargon into plain English.
- If git is not installed or the folder is not a repo, say so clearly and stop.
