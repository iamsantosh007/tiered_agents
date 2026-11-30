<p align="center">
  <img src="assets/banner.svg" alt="tiered-agents: one Opus plan, many cheaper parallel agents, one Opus review" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2F6B5A" alt="MIT license"></a>
  <a href="https://claude.com/claude-code"><img src="https://img.shields.io/badge/Claude%20Code-plugin-B4532A" alt="Claude Code plugin"></a>
  <img src="https://img.shields.io/badge/version-1.0.0-6B6F8A" alt="version 1.0.0">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#example-fix-five-bugs-from-a-qa-report">Example</a> ·
  <a href="skills/tiered-agents/SKILL.md">Full rules</a>
</p>

---

**tiered-agents** is a [Claude Code](https://claude.com/claude-code) skill. It splits a big
task into independent subtasks, runs them on parallel subagents, and gives each subtask
the cheapest model that can finish it without guessing.

| Tier | Gets the work that needs | Examples |
|---|---|---|
| **Opus** | judgment | splitting the task, finding root causes, choosing a fix, reviewing every diff |
| **Sonnet** | careful execution | a change with a known file and line, a test sketch and a clear "done" check |
| **Haiku** or plain Bash | no judgment | running test suites, grep inventories, formatting tables, git bookkeeping |

Most tokens in an agent run go to reading code and running commands, not to deciding.
tiered-agents keeps the deciding on Opus and moves the reading and typing to cheaper models.

## Install

### As a plugin (recommended)

In Claude Code, run:

```
/plugin marketplace add iamsantosh007/tiered_agents
/plugin install tiered-agents@tiered-agents
```

On Claude Code 2.1.275 or later, one line also works:

```
/plugin install tiered-agents --marketplace iamsantosh007/tiered_agents
```

Run `/reload-plugins` or restart Claude Code. The command is `/tiered-agents:tiered-agents`.

### Manually

```bash
git clone https://github.com/iamsantosh007/tiered_agents.git
mkdir -p ~/.claude/skills
cp -r tiered_agents/skills/tiered-agents ~/.claude/skills/
```

For one project only, copy it into that project's `.claude/skills/` folder instead.
The command is `/tiered-agents`.

The skill also loads by itself when a task is big enough to split, or when you mention
parallel agents, cost, "n subagents" or "plan with opus, execute with sonnet".

## How it works

```mermaid
flowchart LR
    T([Your task]) --> P

    subgraph Plan["1 · Plan (Opus)"]
        P[Split into subtasks<br/>map dependencies<br/>tag a tier for each] --> B[(tasks.md<br/>task board)]
    end

    B --> G{n > 5, or money,<br/>auth, deletes,<br/>prod data?}
    G -- yes --> OK[Wait for your OK]
    G -- no --> W
    OK --> W

    subgraph W["2 · Run in waves (parallel, max 8)"]
        direction TB
        S1[Sonnet<br/>worktree A]
        S2[Sonnet<br/>worktree B]
        H1[Haiku<br/>chores]
    end

    W --> R

    subgraph Review["3 · Review (Opus)"]
        R[Read each diff<br/>as it lands] --> M[Merge branches<br/>run full suite once]
    end

    R -. sent back .-> W
    M --> D([Done + report])
```

1. **Plan.** Opus splits the task into subtasks with one goal, one owner and one output
   file each, so no two agents edit the same files. It maps which subtasks depend on
   others and writes a task board to `tasks.md`.
2. **Gate.** If more than 5 agents would run, or the work touches money, auth, deletes or
   production data, it shows you the plan and waits for your OK.
3. **Run.** Subtasks with no dependencies start at once, each in its own git worktree.
   A dependent subtask starts as soon as its inputs arrive. The lead watches CPU load and
   free memory before every spawn and never runs more than 8 agents at once.
4. **Brief.** Each executor gets a precise brief: files, steps, a "done" check, and an
   escalation rule. If it needs a design choice or fails twice on the same error, it
   stops and reports instead of improvising.
5. **Review.** Opus reads every diff (not the agent's summary) as it lands. It checks that
   the root cause is fixed, the new test fails without the fix, and no test was weakened.
   Then it merges and runs the full suite once.

## Example: fix five bugs from a QA report

> This walkthrough is illustrative. The app, bugs and timings are made up to show the flow.

You type:

```
Fix the 5 bugs in qa-report.md. Use tiered agents.
```

### Step 1 · Opus plans and writes the board

Opus reads the report and the code around each bug, then writes `tasks.md`:

| ID | Subtask | Tier | Depends on | Wave |
|---|---|---|---|---|
| T1 | Find the root cause of bug 3: discount applied twice at checkout | `opus` | – | 1 |
| T2 | Fix bug 1: invoice dates show UTC (`invoice/format.ts:42`) | `sonnet` | – | 1 |
| T3 | Fix bug 2: search ignores accented letters (`search/normalize.ts:18`) | `sonnet` | – | 1 |
| T4 | Fix bug 3 using the T1 finding | `sonnet` | T1 | 2 |
| T5 | Run the full test suite, collect failures into a table | `haiku` | T2, T3, T4 | 3 |
| – | Bugs 4 and 5: two typos | inline | – | – |

Bugs 4 and 5 take a minute each, so Opus fixes them itself. An agent would cost more to
start than it saves.

Bug 3 touches money, so the approval gate fires:

```
Plan: 5 subtasks, 3 waves, max 3 agents at once.
T4 changes checkout pricing (money path). Opus will review its diff before merge.
OK to start?
```

### Step 2 · Agents run in waves

```mermaid
gantt
    title Wall-clock timeline (illustrative)
    dateFormat HH:mm
    axisFormat %H:%M
    section Opus
    Plan and board           :done, p, 10:00, 6m
    T1 root cause            :active, t1, after p, 14m
    Review T2                :r2, 10:20, 3m
    Review T3                :r3, 10:24, 3m
    Review T4                :r4, 10:42, 4m
    section Sonnet
    T2 invoice dates         :t2, after p, 13m
    T3 search accents        :t3, after p, 17m
    T4 discount fix          :t4, after t1, 20m
    section Haiku
    T5 full suite            :t5, after r4, 5m
```

T1, T2 and T3 start together. T4 starts the moment T1 reports, without waiting for T2
and T3. T5 runs once every fix has passed review.

### Step 3 · Each executor gets a brief

This is what the T2 agent (Sonnet) sees. It sees nothing else, so nothing is left to guess:

```
Goal: invoice dates show the customer's local date, not UTC.
Repo/worktree: ~/app-t2, branch fix/invoice-tz (stay on it)
Owns: invoice/format.ts, invoice/format.test.ts. Do not touch other files.
Steps:
  1. Write failing test "formats date in customer timezone". Run it, confirm FAIL, commit.
  2. In invoice/format.ts:42, pass customer.timezone to formatDate. Run test, confirm PASS, commit.
Done when: npm test -- invoice passes.
Hard rules: never push or merge, never skip or weaken a test.
Escalate: if the fix needs a design choice or touches unlisted files, STOP and report.
Report: commit SHAs, test names, anything not done.
```

### Step 4 · Opus reviews every diff

```
T2  ✔ merged     new test fails without the fix, passes with it
T3  ✘ sent back  changed an existing test's expected value instead of the code
T3  ✔ merged     second try: normalizes accents in search/normalize.ts:18
T4  ✔ merged     root cause from T1 (discount applied in cart and again at checkout),
                 fixed once in the shared pricing function
T5  ✔ full suite green
```

The T3 catch is the point of the review step. A cheap executor took a shortcut, and the
lead caught it from the diff before it reached your branch.

### Step 5 · You get the report

Commit SHAs per bug, the test that proves each fix, and anything that was not done.
Worktrees and background loggers are cleaned up.

## Rules it follows

- Cannot write a precise "done" check for a subtask? It stays with Opus.
- Security, money, auth and data-loss work may run on Sonnet, never Haiku, and always
  gets an Opus diff review.
- A one-command chore (run tests, read a log) gets no agent. The lead runs it directly.
- An agent already mid-task never switches model. New subtasks get tiered, running ones don't.
- Agents write results to a file after every step, so a crash or usage limit loses nothing.

Read the full skill: [skills/tiered-agents/SKILL.md](skills/tiered-agents/SKILL.md).

## Example prompts

- "Fix these 6 bugs in parallel with tiered agents."
- "Audit the repo, then fix the findings. Plan with opus, execute with sonnet."
- "Complete this ASAP with n subagents."

## License

[MIT](LICENSE)
