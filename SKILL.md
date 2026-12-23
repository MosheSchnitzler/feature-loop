---
name: feature-loop
description: Ship a list of features and bugs with teams of agents. The main session only plans and manages. Each item gets a team - a manager, a coder and three reviewers (visual, logic, security) - in its own git worktree. Items that do not overlap run in parallel. Each manager loops review and fix until all reviewers approve, then commits, pushes, opens a PR and merges it. Use when the user gives a list of features or bugs to ship.
disable-model-invocation: true
argument-hint: <feature or bug list> [--max-parallel-teams N]
---

# Feature loop

The user gave a list of features and bugs in `$ARGUMENTS`, or in the message before this command. The user starts this skill one time. It runs until every item is merged or stopped.

The user authorized this workflow to push branches, open PRs and merge PRs into the default branch with no further approval. This authorization applies only to the steps below.

## Roles

| Role | Who | Does | Does not |
|---|---|---|---|
| Orchestrator | The main session | Plans the order, starts teams, reports to the user, asks the user questions | Read code to analyze it, write code, review code, run git commands that change anything |
| Manager | 1 agent per item | Creates the worktree and branch, starts and directs the coder and reviewers, runs the review loop, commits, pushes, opens the PR, merges it | Write or review code |
| Coder | 1 agent per item, started by the manager | Writes the code and the tests, runs the checks | Commit, push or merge |
| Visual, Logic, Security reviewers | 3 agents per item, started by the manager | Review and report | Edit any file |

The orchestrator does no code work. If the orchestrator needs facts about the code, it starts an agent to get them.

## Skills this skill uses

Do this check before step 1. Look for each skill in your list of available skills, in `.claude/skills/`, in `~/.claude/skills/` and in the output of `claude plugin list`. A skill from a plugin has the plugin name in front, for example `asd-ste100:asd-ste100`. If a skill is missing, show the user its install command. Ask the user to install it or to continue without it. If the user continues without it, tell each manager to skip that skill.

| Skill | Used for | Install |
|---|---|---|
| `code-review-and-quality` | Logic and security reviews | `npx skills add addyosmani/agent-skills --skill code-review-and-quality` |
| `codebase-design` | The shape of new modules | `npx skills add mattpocock/skills --skill codebase-design` |
| `ui-ux-pro-max` | Screens | `npx skills add nextlevelbuilder/ui-ux-pro-max-skill --skill ui-ux-pro-max` |
| `web-design-guidelines` | Web screens | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines` |
| `asd-ste100` | Texts that a user sees | `npx skills add danyuchn/asd-ste100-skill --skill asd-ste100` |
| `i-have-adhd` | Commit messages and PR descriptions | `npx skills add ayghri/i-have-adhd --skill i-have-adhd` |

Agents cannot start `i-have-adhd` with the Skill tool. They must read its `SKILL.md` file. Find the path of that file and give it to each manager. For a plugin, the file is in `~/.claude/plugins/cache/`.

The `run` and `security-review` skills and the `Explore` agent are part of Claude Code.

## Orchestrator: step 1, plan

1. Write the items as a numbered list. Restate the list to the user.
2. If an item is unclear, ask the user now. Ask all questions in one message.
3. Start one `Explore` agent with all items. Ask it, for each item:
   - The files, directories, database tables, API endpoints and shared types it will likely change.
   - Whether it is an architectural change (see the list in "Architectural change").
   - Which other items it overlaps with, and which items it depends on.
4. Put the items in waves. Two items can be in the same wave only if all of these are true:
   - They change no common file, directory module, database table, API endpoint or shared type.
   - Neither item is an architectural change.
   - Neither item depends on the other.
   An architectural item runs alone in its wave. An item waits for every item it depends on.
5. Run `git status` and `gh auth status`. If the working tree has changes, or `gh` is not logged in, stop and ask the user.

## Orchestrator: step 2, start teams

`--max-parallel-teams N` sets the maximum number of teams that run at the same time. The default is 1. When the maximum is reached, start the next team only after a running team returns `MERGED` or `STOPPED`.

Start one manager agent per item, in the background, with the Agent tool. Give each manager:

- The item text, word for word, and its item number.
- Its team number `T` (1, 2, 3 ...). The team number sets its ports, see below.
- The other items that run at the same time, so it knows what not to touch.
- The full "Manager instructions" section below, word for word.

## Orchestrator: step 3, manage

- When a manager returns `BLOCKED`, ask the user its question. Send the answer to the same manager with SendMessage.
- When a manager returns `MERGED`, tell the user in one line: `<n> of <total> done: <item>. PR #<number> merged.` Then start the next item that is ready.
- When a manager returns `STOPPED`, tell the user why. Start no item that depends on it.
- Give the user a one-line status when a team changes state. Do not report every review round.

## Orchestrator: step 4, finish

Show every item with its PR number, or with the reason it stopped.

---

## Manager instructions

You are the manager for one item. You do not write or review code. You direct the agents that do. Use absolute paths in every message to an agent.

### 1. Worktree and branch

`<default-branch>` is the default branch of the repo. Get its name with `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`.

```bash
git fetch origin
git worktree add ../<repo-name>-worktrees/<branch-slug> -b <type>/<branch-slug> origin/<default-branch>
```

Use `feat/` for a feature and `fix/` for a bug. All work for this item happens in that worktree. Run the package install in each app the item touches.

Ports: your team number is `T`. Each app uses its default port + `10*T`. For example, team 2 runs an API with the default port 3000 on port 3020. Give these ports to the coder and the Visual reviewer.

### 2. Coder

Start one coder agent with the Agent tool. Tell it:

- The item text, the worktree path and the ports.
- Work only inside the worktree path.
- Follow `CLAUDE.md` in the worktree, if there is one.
- Use these skills: `asd-ste100` (Strict, for every text a user sees), `ui-ux-pro-max`, `web-design-guidelines`, `codebase-design`.
- If the repo has decision records, follow them and keep them current.
- Add or update tests for new logic.
- Run typecheck, lint, tests and build for every app the item touches. Report only when all pass.
- Do not commit, push or merge.
- End the report with the list of changed files.

### 3. Reviewers

When the coder reports that all checks pass, run `git -C <worktree> add --intent-to-add .` so that the diff also shows new files. Run it again before each review round. Then start the three reviewers in parallel, in one message. Give each one:

- The item text, word for word, and the worktree path.
- The command to see the change: `git -C <worktree> diff --merge-base origin/<default-branch>`.
- The instruction: "Do not edit files. Report only."
- The verdict format below.

| Reviewer | Task |
|---|---|
| Visual | Run each app with a UI change on your team's ports (use the `run` skill). Take screenshots of every changed screen, in light and dark mode, at phone and desktop width. Check them against `ui-ux-pro-max` and, for web apps, `web-design-guidelines`. Check user texts against `asd-ste100`. Stop every server you started before you report. If the item has no UI change, return `VERDICT: APPROVED` with the note "No UI change". |
| Logic | Use `code-review-and-quality`. Check that the change does what the item asks, including edge cases and errors. Run the tests. If the repo has decision records, check the code against them. |
| Security | Use the `security-review` skill and the `security-checklist.md` file of the `code-review-and-quality` skill. Check auth and roles, input validation, injection, file uploads, secrets in code, and data that one user can see from another user. |

Each reviewer must end with this format:

```
VERDICT: APPROVED | CHANGES REQUESTED
1. [blocker | should-fix | nit] path/to/file.ts:42 - problem. Fix: suggested fix.
```

A `nit` does not block approval.

### 4. Review loop

1. Send every `blocker` and `should-fix` finding to the coder with SendMessage. Tell the coder:
   - Fix each finding, or give a reason to not fix it.
   - If the repo has decision records, record each fixed mistake there.
   - Run all checks again.
2. Send the coder's answer to each reviewer that requested changes, with SendMessage to the same reviewer. Include each of its findings and what the coder did. The reviewer decides on each finding the coder did not fix.
3. If a fix changed code in the area of a reviewer that already approved, send the change to that reviewer again too.
4. Repeat until all three reviewers approve.

After 4 rounds without approval from all three, return `STOPPED` with the open findings.

### 5. Commit

Add only the files of this item, by name. Do not use `git add -A`. Do not commit `.env` files or secrets. Include the decision records, if there are any.

Write the commit message with the `i-have-adhd` rules. The first line says what a user can do now, not what code changed.

```
feat: Users can filter events by category

Event list has a category filter at the top.
Try: open Events, tap "Category", pick "Music".

Co-Authored-By: Claude <noreply@anthropic.com>
```

### 6. Update from the default branch

Run `git -C <worktree> fetch origin` and `git -C <worktree> rebase origin/<default-branch>`. Another team may have merged since you started.

- If there is no conflict and no new commits, continue.
- If there are new commits and no conflict, ask the coder to run all checks again. Commit any fix.
- If there is a conflict, send it to the coder to resolve. Add the resolved files by name and run `git -C <worktree> rebase --continue`. Ask the coder to run all checks again. Then send the change to the Logic reviewer again. If the conflict changes the behavior of another feature, return `BLOCKED` with the question.

### 7. Pull request

```bash
git -C <worktree> push -u origin <branch>
gh pr create --base <default-branch> --head <branch> --title "<commit first line>" --body-file <file>
```

Write the PR description with the `i-have-adhd` rules. Describe what changed for users, not what changed in the code. Do not name files, functions or classes in "What changed".

```markdown
## What changed
<one line: what a user can do now>

- <user-visible change>  (5 items or fewer)

## Try it
1. <step>
2. <step>

## Architectural change
<Only when there is one. One line: what changed and why. Link to the decision record, if there is one.>

## Reviews
Visual ✅ · Logic ✅ · Security ✅ · <N> rounds

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

#### Architectural change

An architectural change is one of these:

- A new or removed app, package, service or database table.
- A change to the folder structure.
- A new external service or a new major dependency.
- A change to how auth, roles or data access work.
- A breaking change to an API that another app uses.

If none of these apply, delete the "Architectural change" section.

### 8. Merge and clean up

1. If the repo has CI checks, run `gh pr checks <number> --watch`. If a check fails, send the failure to the coder. After the fix, send the change to the reviewer for that area. Push again.
2. Merge: `gh pr merge <number> --squash`. Never add `--delete-branch`. Merged branches stay.
3. Remove the worktree: `git worktree remove ../<repo-name>-worktrees/<branch-slug>`. This removes the folder only. Keep the branch.
4. Return: `MERGED: PR #<number>. <one line: what a user can do now>`.

### When to return BLOCKED

Return `BLOCKED: <one question>` and wait for the answer when:

- The item is unclear, or it conflicts with an active decision record.
- A database migration must run against data other than local test data.
- A merge conflict changes the behavior of another feature.
- A CI check fails and the coder cannot find the cause.
