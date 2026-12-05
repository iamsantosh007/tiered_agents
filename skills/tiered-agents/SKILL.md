---
name: tiered-agents
description: Break a task into n independent subtasks and run them on n parallel subagents, each on the cheapest model tier that can finish it. Opus decomposes, decides and reviews; Sonnet executes well-specified changes; Haiku runs mechanical chores. Parallelism is sized to machine load. Use whenever a task is big enough to split, you are about to spawn subagents or fan work out, or the user mentions speed, "complete ASAP", "n sub agents", cost, tokens, "cheaper model", "use sonnet/haiku", or "plan with opus, execute with sonnet". Also use when the user wants every scenario or edge case thought through so the finished work holds up.
---

# Tiered agents

Two ideas:
1. **Decompose**: split the task into n independent subtasks and run them in parallel.
2. **Tier**: give each subtask the cheapest model that can finish it without guessing.

Split by **kind of work**, not by "planning vs execution": execution still needs
reasoning the moment a test fails or a build breaks.

## 1. Break the task down (opus, before anything runs)

1. **Split** into subtasks with one goal, one owner and one output file each. Cut along
   files or areas that do not overlap, so no two agents edit the same thing.
2. **Map dependencies.** Mark which subtasks need another's output (fix needs finding,
   report needs all). Run in waves: everything with no dependency starts at once; a
   dependent subtask starts as soon as its inputs arrive, not when the whole wave ends.
3. **Size.** A subtask must be worth an agent, roughly 10+ minutes of work. Smaller: do it
   inline (agent start-up costs more than it saves). Too big: split again.
4. **Tag a tier** for each subtask using the table in section 2.
5. **Pick n** = number of ready independent subtasks, capped by:
   - **hard cap: 8 agents running at once**,
   - machine load (section 5); build-heavy subtasks (compile, test containers, emulators) count as 2,
   - the usage budget.
   Queue the rest.
6. **Write the task board** to `tasks.md` in the scratchpad: id, goal, tier, depends on,
   wave, status, worktree/branch, output file. Update it as status changes. It survives
   crashes and context loss, and the user can read it.
7. **Scenario story** for each behaviour subtask (section 3).
8. **Approval gate.** Show the plan table (subtask, tier, depends on, wave) and **wait for
   the user's OK when n > 5 or the work touches money, auth, deletes or production data**.
   For those gated subtasks, show the scenario list too, so the user can add business
   rules the code cannot reveal. Otherwise show it and start.

### Rebalance while running
- An agent finishes early or load drops: start the next queued subtask.
- An area turns out bigger than planned: message that agent to narrow its scope
  (`SendMessage`) and spawn a new agent for the cut-off part. Tell both who owns what.
- An agent hits a usage limit or crashes: its incremental output file shows what is done;
  respawn only the remainder.
- Never run two agents on the same subtask.

## 2. Pick the tier

| Work | Model (`Agent` tool `model:`) |
|---|---|
| Decomposing the task, finding bugs, auditing, root-cause analysis, choosing a fix, design or product trade-offs | `opus` |
| Writing the scenario story and the executor brief (the plan) | `opus` (you, the lead) |
| Change with a known file:line, a test sketch and a clear "done" check | `sonnet` |
| Debugging a failing test or build inside a well-scoped change | `sonnet` |
| Running test suites, collecting output, grep/inventory, formatting tables, pinning versions/digests, git bookkeeping | `haiku`, or plain Bash with no agent at all |
| Review of every executor diff before merge | `opus` (reads only the diff, so it is cheap) |

Rules of thumb:
- Cannot write a precise "done" check for the subtask? It is still an opus task.
- Security, money, auth, data-loss paths: executor may be sonnet, never haiku, and the opus diff review is mandatory.
- A one-command chore (run tests, read a log) needs no agent. Run it yourself.
- Do not switch an agent that is already mid-task to another model. Its context is sunk cost. Apply tiering to new subtasks only.

## 3. Write the scenario story (opus)

Cheap executors build exactly what the brief says, so a case missing from the brief is a
bug shipped later. Before writing a brief, walk the subtask end to end, from the caller's
side and from the server's side, and list every scenario.

**Run it only on behaviour subtasks:** APIs, auth, payments, data writes, server-device
sync, anything with inputs and outcomes. Skip chores (renames, test runs, version bumps).

Walk these angles and keep the ones that apply:
- **Inputs:** every valid form (email or mobile number), each invalid form, missing,
  empty, too long, wrong type, extra fields.
- **Success:** what is returned, what is stored, what side effects happen.
- **Failure:** each distinct way it fails and what the caller sees (status, message).
  Errors must not leak internals or reveal which part was wrong when that helps an attacker.
- **Partial failure:** one side succeeds and the other does not (server issued the token
  but the device never got it; payment charged but order not saved). Decide what makes
  it safe to retry.
- **Repeats and races:** double submit, retry after timeout, two devices at once, stale data.
- **Abuse:** brute force, rate limits, injection, access to another user's data.
- **State and time:** expired, locked, deleted, not yet verified, clock skew.
- **Dependencies down:** DB, cache, third-party service or network unavailable or slow.

Write each scenario as one line: `<given> -> <expected result>`. Each becomes a named test
in the brief. When a scenario cannot be tested automatically, mark it `[check]` and the
review verifies it by reading the code.

Example, login API (part):
```
valid email + right password          -> 200, token, last_login updated
valid mobile + right password         -> 200, token
malformed email / mobile              -> 400, field error, no DB lookup
unknown user or wrong password        -> 401, same message for both
5 wrong passwords in 15 min           -> 429, account locked, unlock path exists
token issued, response lost on device -> retry logs in again cleanly, no duplicate session leak [check]
DB down                               -> 503, no stack trace in body
```

If a scenario needs a business decision the code cannot answer (lockout policy, OTP or
password), it is an opus or user decision: settle it before the brief, never leave it
to the executor.

## 4. Write the executor brief (opus)

The executor sees only the brief. Everything it would otherwise guess goes in it.

```
Goal: <one sentence>
Repo/worktree: <absolute path>, branch <name> (stay on it)
Owns: <files/areas this agent may change>. Others own: <areas> - do not touch.
Files: <path:line> for each place to change, and the shared helper to reuse
Steps:
  1. Write failing test <name> in <test project>, asserting <behaviour>. Run it, confirm FAIL, commit "test: ...".
  2. Change <file:line> to <exact change>. Run test, confirm PASS, commit "fix: ...".
Scenarios: <the scenario list from section 3>. Each one needs its own test, named after
  it; [check] lines must be handled in code. Do not drop or merge scenarios.
Done when: <command> passes and <observable result>.
Output: append results to <output file> after every step, not only at the end.
Hard rules: never push/merge, never skip/weaken/delete a test, never --no-verify, <project rules>.
Resources: machine is shared; throttle builds (e.g. -m:2) and wait if 1-min load > 2x cores.
Escalate: if the fix needs a design choice, touches files not listed, or you fail twice
  on the same error, STOP and report what you found. Do not improvise.
Report: commit SHAs, test names, anything not done.
```

The escalation clause is what makes cheap executors safe: they stop instead of
taking a shortcut (weakening a test, broadening scope).

## 5. Run in parallel safely

- One writer per git worktree. Parallel writers get their own `git worktree add -b <branch>`; the lead merges at the end.
- Watch the machine continuously: log it in the background and check before every spawn.
  `while true; do echo "$(date +%T) load=$(cut -d' ' -f1 /proc/loadavg) $(grep MemAvailable /proc/meminfo)"; sleep 30; done >> resources.log`
  - 1-min load < cores and memory free > 4 GB: room to add agents (up to the cap of 8).
  - load between 1x and 2x cores: add only light (non-build) agents.
  - load > 2x cores: hold new agents; tell build-heavy agents to throttle (`dotnet build -m:2`, `make -j2`); stop optional heavy jobs (emulators) and redo them when quiet.
- When killing a process by name, match the command name (`ps -eo pid,comm | grep -w <name>`), not `pgrep -f`, which also matches your own shell's command line.
- Agents write results to a file incrementally, so a usage limit or crash loses nothing.

## 6. Review and merge (opus)

For each executor result, as it arrives (do not wait for the whole wave):
1. Read the diff (`git show <sha>`), not the agent's summary.
2. Check: root cause fixed in the shared place, test fails without the fix, no test weakened, no scope creep.
   For behaviour subtasks: every scenario has its test, and every `[check]` line is handled
   in the code. A missing scenario sends the diff back.
3. Mark the subtask done on the task board.

At the end: merge the worktree branches, run the full suite once, then clean up worktrees and background loggers.

## Why this works

Wall-clock time drops because independent subtasks run at once. Token cost drops
because most tokens go to reading code and running commands, not deciding: one opus
pass decomposes and writes precise briefs, cheap models do the reading and typing, and
a cheap opus diff review catches their mistakes. Savings are smaller than they look when
a brief needs deep code reading, so skip tiering (not decomposition) for subtasks where
writing the brief costs about as much as doing the work.
