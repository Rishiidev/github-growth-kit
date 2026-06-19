---
name: github-growth-kit
description: >
  Creates a set of tailored GitHub issues designed to grow stars and build a
  contributor community around any repo. Reads the README and existing issues
  first, then generates 7 project-specific issues covering: demo recording,
  show-and-tell thread, star milestone tracker, awesome-list submissions,
  content article, feature request, and contributor recognition. Also handles
  responding to contributors who comment on issues with welcoming, actionable
  replies.

  Use this skill whenever the user says "community issues", "create community
  issues", "grow my github community", "add community issues", "help me get
  stars", "build a community around my repo", "add issues for community growth",
  or asks to set up GitHub issues that drive engagement and discovery.

  Also use when the user shares a GitHub issue comment URL where someone is
  asking to work on an issue and wants to know how to reply or wants a reply
  posted.
---

## What this skill does

Two modes depending on what the user shares:

**Mode A — Create issues**: User gives you a GitHub repo. You read it, understand the project, and create 7 community-building issues tailored to what the repo actually does.

**Mode B — Reply to contributor**: User shares a link to a comment on an issue (someone asking to work on it). You fetch the comment, draft a welcoming reply, and post it.

---

## Step 1: Resolve the repo

If the owner and repo name are already clear from context (e.g., pasted URL or earlier conversation), use them. Otherwise ask: "What's the GitHub repo? (owner/repo or full URL)"

---

## Step 2A: Create community issues

### Read the repo first

Before writing a single issue, read the repo to understand what it actually does:
- Fetch the README (use `mcp__github__get_file_contents`)
- List existing open issues (use `mcp__github__list_issues`) so you don't duplicate

Extract from the README:
- What the project does in one sentence
- The main user-facing feature or benefit (the "wow" moment)
- The project category (CLI tool / library / skill / web app / plugin / API / other)
- Any distribution content already mentioned (DEV.to, Reddit post, etc.)

### Create the 7 issues

Create all 7 using `mcp__github__issue_write` with `method: create`. Use the templates below but replace every bracketed placeholder with content specific to this repo. Generic filler like "your project" or "this repo" is not acceptable — the issue body should read as if it was hand-written for this project.

**Labels to use** (pick from these only — never use "help wanted"):
- `good first issue` — for issues with clear, low-barrier contribution steps
- `community` — for engagement and social proof issues
- `documentation` — for demo, article, and README-related issues
- `enhancement` — for feature request issues

---

### Issue 1: Demo recording

**Title**: `Record a demo [GIF/video] showing [main feature] in action`

**Body template**:
```
## What this is

The README [has a placeholder / is missing a demo]. A [30-second GIF / short video] of [specific thing the tool does] is one of the highest-ROI assets for getting stars — people star after watching far more than after reading.

## What the demo should show

1. [Step 1 — the trigger or entry point]
2. [Step 2 — the interesting middle part]
3. [Step 3 — the payoff / output]

Total runtime: ideally [N] seconds, [sped up / real-time].

## Tools you can use

[If a recording script exists, reference it. Otherwise suggest asciinema for CLI tools, or Loom/QuickTime for web/GUI tools.]

Then open a PR that:
- Adds `assets/demo.gif` (or `assets/demo.mp4`)
- [Adds/Updates] the demo section in `README.md`

## Why this matters

Repos with a working demo in the README convert visitors to stars at a much higher rate. This is the single highest-impact visual asset missing right now.
```

**Labels**: `good first issue`, `documentation`

---

### Issue 2: Show and Tell thread

**Title**: `Show and Tell: post your [project-specific outcome] here`

**Body template**:
```
## Drop a link

Used [repo name] to [do the main thing]? Post your result below.

This becomes a living gallery of real [outputs/repos/builds/results] — social proof that helps new visitors trust the tool and star it.

## Format (copy-paste)

[Repo/Project/Link]: https://...
What it is: one sentence
[Relevant metric]: 
Best part: [most relevant output type for this project]

## Why this helps

- Shows the range of [projects/use cases/inputs] it works on
- Gets your own [project/work] discovered by people browsing here
- Builds the social proof that converts visitors to stars

Drop yours below.
```

**Labels**: `community`

---

### Issue 3: Star milestone tracker

**Title**: `Star milestone tracker — 10, 50, 100`

**Body template**:
```
## Milestone plan

| Stars | Unlocks |
|-------|---------|
| **10** | [First milestone — reference Issue 1 if demo GIF is Issue 1] |
| **25** | [Second milestone — e.g., add a showcase section to README] |
| **50** | [Third milestone — e.g., submit to relevant awesome lists] |
| **100** | [Fourth milestone — e.g., publish a walkthrough or article] |

## Current count

[![Stars](https://img.shields.io/github/stars/OWNER/REPO?style=for-the-badge&color=gold)](https://github.com/OWNER/REPO/stargazers)

## How to help right now

1. Star the repo if you haven't
2. Share in a community where [target audience] hangs out
3. [One more specific action relevant to this project]

This issue updates as milestones hit.
```

Replace `OWNER/REPO` with the actual owner/repo. Suggest communities relevant to the project.

**Labels**: `community`

---

### Issue 4: Awesome list submissions

**Title**: `Submit to awesome lists — tracking issue`

**Body template**:
```
## What this is

Tracking submissions to curated lists and directories that drive organic discovery. Each merged PR is a permanent referral source.

## Target lists

- [ ] [List name](URL) — [why this list fits]
- [ ] [List name](URL) — [why this list fits]
- [ ] [List name](URL) — [why this list fits]
- [ ] Product Hunt — need tagline + first comment ready

## Suggested listing line

- [repo-name](https://github.com/OWNER/REPO) — [one-sentence description]

## How to contribute

Pick one list, open a PR to it, and drop the link here. No code required — just a one-line markdown addition.
```

**Labels**: `community`, `good first issue`

---

### Issue 5: Content article

**Title**: `Write a [DEV.to / blog] article about using [repo name]`

**Body template**:
```
## What we need

A 600–900 word article walking through a real use of [repo name].

## Suggested angle

"[Catchy title based on the project's main benefit]"

## Structure

1. **The problem** — [specific pain point this project solves]
2. **The fix** — [what the project does and how fast/easy it is]
3. **What you get** — [concrete outputs]
4. **How to get it** — install + run steps

## Outcome

- Link back to this repo
- Tags: [relevant tags for this project]
- Posted under your own account (full credit to you)

## How to contribute

[Steps tailored to whether the project auto-generates content or not.]
```

**Labels**: `community`, `documentation`

---

### Issue 6: Feature request

**Title**: `Feature: [natural name for a preview / enhancement mode]`

Choose a feature request that:
- Would attract upvotes from the project's target users
- Is clearly scoped (not vague)
- Shows the project is actively developed

**Body template**:
```
## The idea

[One paragraph describing the feature and why it's natural to want.]

## Example output / behavior

[Show what it would look or work like.]

## Why this is useful

- [Benefit 1]
- [Benefit 2]
- [Benefit 3]

## How to contribute

[Specific file to edit and what change to make.]
```

**Labels**: `enhancement`

---

### Issue 7: CONTRIBUTORS.md and recognition

**Title**: `Add CONTRIBUTORS.md and a recognition system`

**Body template**:
```
## What this is

Create a `CONTRIBUTORS.md` that gives visible credit to everyone who contributes — code, docs, demos, or community posts.

## Why this builds community

People contribute more when they know they'll be publicly recognized. A contributors file also signals to new visitors that this is an active project with real users.

## How to contribute

Open a PR that:
1. Adds `CONTRIBUTORS.md` with a contributors table
2. Optionally adds all-contributors bot config
3. Adds a one-line mention in the README linking to it

No code required — just markdown.
```

**Labels**: `good first issue`, `community`, `documentation`

---

### After creating all 7

Print a summary table:

```
Community issues created for [owner/repo]:

#N  Demo recording              good first issue, documentation
#N  Show and Tell               community
#N  Star milestone tracker      community
#N  Awesome list submissions    community, good first issue
#N  Content article             community, documentation
#N  Feature request             enhancement
#N  CONTRIBUTORS.md             good first issue, community, documentation
```

---

## Step 2B: Reply to a contributor comment

When the user shares a link to a GitHub issue comment (someone saying they want to work on it):

1. Fetch the comment using `mcp__github__issue_read` with `method: get_comments`
2. Fetch the issue itself using `mcp__github__issue_read` with `method: get`
3. Read the issue body to understand exactly what the contributor would be doing
4. Draft a reply that:
   - Welcomes them by name (`@username`)
   - Confirms they can take it
   - Gives 2-3 specific, actionable pointers drawn from the issue body (file to edit, tool to use, exact step)
   - Tells them to tag you for review when the PR is ready
   - Is warm but concise — not a wall of text

5. Post it using `mcp__github__add_issue_comment`

**Good reply tone**: friendly mentor, not a bureaucrat. No "please ensure compliance with our contribution guidelines." Just: here's what to do, here's where to start, tag me when ready.
