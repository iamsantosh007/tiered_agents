# tiered-agents

A [Claude Code](https://claude.com/claude-code) skill that splits a big task into
independent subtasks, runs them on parallel subagents, and gives each subtask the
cheapest model that can finish it:

- **Opus** decomposes, decides and reviews.
- **Sonnet** executes well-specified changes.
- **Haiku** (or plain Bash) runs mechanical chores.

Parallelism is capped at 8 agents and sized to machine load.

## What it does

1. Breaks the task into subtasks with one goal, one owner and one output file each.
2. Maps dependencies and runs subtasks in waves.
3. Tags each subtask with a model tier.
4. Writes a precise executor brief, with a "done" check and an escalation clause, so
   cheaper models stop instead of guessing.
5. Runs parallel writers in separate git worktrees and watches CPU and memory.
6. Has Opus review every executor diff before merge.

See [skills/tiered-agents/SKILL.md](skills/tiered-agents/SKILL.md) for the full rules.

## Install

### As a plugin (recommended)

In Claude Code, run:

```
/plugin install tiered-agents --marketplace iamsantosh007/tiered_agents
```

On older Claude Code versions, add the marketplace first:

```
/plugin marketplace add iamsantosh007/tiered_agents
/plugin install tiered-agents@tiered-agents
```

As a plugin, the command is `/tiered-agents:tiered-agents`.

### Manually

Copy the skill into your personal skills folder:

```bash
git clone https://github.com/iamsantosh007/tiered_agents.git
mkdir -p ~/.claude/skills
cp -r tiered_agents/skills/tiered-agents ~/.claude/skills/
```

Or install it for one project only:

```bash
mkdir -p .claude/skills
cp -r tiered_agents/skills/tiered-agents .claude/skills/
```

Restart Claude Code. The skill loads automatically when a task is big enough to split,
or when you mention parallel agents, cost, or "plan with opus, execute with sonnet".
You can also call it directly: `/tiered-agents` (manual install) or `/tiered-agents:tiered-agents` (plugin).

## Example prompts

- "Fix these 6 bugs in parallel with tiered agents."
- "Audit the repo, then fix the findings. Plan with opus, execute with sonnet."
- "Complete this ASAP with n subagents."

## License

[MIT](LICENSE)
