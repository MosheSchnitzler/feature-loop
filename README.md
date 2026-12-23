# feature-loop

A Claude Code skill that ships a list of features and bugs with teams of agents.

You give it a list. Each item gets its own team in its own git worktree:

- **Manager:** directs the team, then commits, opens the PR and merges it.
- **Coder:** writes the code and the tests.
- **Three reviewers:** visual, logic and security. The coder fixes what they find until all three approve, for up to 4 rounds.

Your main session only plans the order, starts the teams and asks you questions.

> **This skill merges by itself.** When you start it, you let it push branches, open PRs and merge them into your default branch without asking you again. To review each PR yourself, change section 8, "Merge and clean up", in `SKILL.md` first.

## Install

```bash
npx skills add MosheSchnitzler/feature-loop
```

You need:

- Claude Code
- git 2.30 or later
- The [GitHub CLI](https://cli.github.com), logged in (`gh auth login`)

## Use

```
/feature-loop
1. Users can filter events by category
2. Fix: the login page is blank on phones
```

Teams run one at a time by default. To run more at once:

```
/feature-loop <your list> --max-parallel-teams 3
```

Items that change the same files, tables or endpoints never run at the same time.

Each item starts at least 5 agents, so long lists use a lot of tokens.

## Other skills it uses

feature-loop uses six other skills for reviews, design and writing. It checks for them when it starts. If one is missing, it shows you the install command, and you can also continue without it. The list is in [SKILL.md](SKILL.md#skills-this-skill-uses).

## License

[MIT](LICENSE)
