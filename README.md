<p align="center">
  <img src="assets/banner.svg" alt="tiered-agents: one Opus plan, many cheaper parallel agents, one Opus review" width="100%">
</p>

A [Claude Code](https://claude.com/claude-code) skill. It splits a big task into parallel
subagents and gives each one the cheapest model that can do the job.

| Model | Does |
|---|---|
| **Opus** | plans, finds root causes, reviews every diff |
| **Sonnet** | makes well-specified changes |
| **Haiku** | runs tests, greps, git chores |

## Install

```
/plugin marketplace add iamsantosh007/tiered_agents
/plugin install tiered-agents@tiered-agents
```

Then run `/reload-plugins`. Use it with `/tiered-agents:tiered-agents`, or just ask for
parallel agents and it loads by itself.

## How it works

1. **Plan:** Opus splits the task into subtasks that do not touch the same files.
   For each subtask with real behaviour (an API, auth, payments), it lists every scenario:
   bad input, success, each failure, partial failure, retries, abuse. Each one becomes a test.
2. **Ask:** if the work touches money, auth, deletes or prod data, or needs more than 5 agents, it waits for your OK.
3. **Run:** subtasks run in parallel (max 8), each in its own git worktree.
4. **Review:** Opus reads every diff, sends bad ones back, then merges.

## Example

> Illustrative. The bugs are made up.

```
Fix the 3 bugs in qa-report.md. Use tiered agents.
```

Opus plans:

| Task | Model | Runs |
|---|---|---|
| Find why the discount applies twice | Opus | now |
| Fix invoice dates showing UTC | Sonnet | now |
| Fix search ignoring accents | Sonnet | now |
| Fix the discount bug | Sonnet | after the root cause is found |
| Run the full test suite | Haiku | after all fixes |

Opus reviews:

```
invoice fix   ✔ merged
search fix    ✘ sent back: it changed a test instead of the code
search fix    ✔ merged on second try
discount fix  ✔ merged
test suite    ✔ green
```

Full rules: [SKILL.md](skills/tiered-agents/SKILL.md) · License: [MIT](LICENSE)
