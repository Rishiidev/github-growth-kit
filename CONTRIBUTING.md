# Contributing to github-growth-kit

Thanks for wanting to improve github-growth-kit.

## How to test a trigger phrase change

1. Edit `skills/github-growth-kit/SKILL.md` — the `description:` field
2. Open Claude Code with the skill loaded
3. Type the new trigger phrase
4. Confirm the skill activates (it should start by asking for a repo name or reading context)
5. Verify: does it read the README before creating issues? Does it avoid duplicating existing issues?

## How to improve an issue template

Each of the 7 issue types is in the SKILL.md under its own `### Issue N` section.
Edit the body template and test with a real repo (use a test repo so you don't spam real ones).

## Good PR format

- Title: what changed (e.g. "Add trigger phrase: build my community")
- Body: before/after showing the old behavior vs new behavior
- Screenshot or paste of Claude activating with the new trigger

## Opening a bug report

Include: what repo you ran it on, what issue came out wrong, what you expected instead.

## Good first issues

Check the issues tab — anything labeled `good first issue` is ready to pick up.
