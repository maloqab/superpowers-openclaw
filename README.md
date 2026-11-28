# Superpowers for OpenClaw

Install all 14 [obra/superpowers](https://github.com/obra/superpowers) workflow skills into [OpenClaw](https://openclaw.ai)'s native skill system.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/overview-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/overview-light.svg">
  <img alt="superpowers-openclaw symlinking 14 Superpowers SKILL.md workflows into OpenClaw native discovery" src="./assets/overview-light.svg" width="100%">
</picture>

Superpowers ships structured workflows for brainstorming, planning, TDD, debugging, and code review across Claude Code, Cursor, Codex, and OpenCode. This repo wires those same 14 `SKILL.md` skills into OpenClaw, along with role templates for multi-agent setups and a `.openclaw/` adapter structured for upstreaming.

## Quick start

```bash
git clone https://github.com/maloqab/superpowers-openclaw.git
cd superpowers-openclaw
./install.sh
openclaw gateway restart
```

Verify that OpenClaw picked them up:

```bash
openclaw skills list | grep openclaw-managed
```

## How it works

OpenClaw scans `~/.openclaw/skills/` at boot for directories containing `SKILL.md` files with YAML frontmatter. `./install.sh` clones `obra/superpowers` into `~/.openclaw/superpowers/` and symlinks each skill into `~/.openclaw/skills/`, so OpenClaw loads them natively as `openclaw-managed` skills.

## Skills included

| Skill | Purpose | Typical role |
| --- | --- | --- |
| `test-driven-development` | RED-GREEN-REFACTOR cycle enforcement | Coder |
| `systematic-debugging` | Four-phase root cause investigation | Coder, Reviewer |
| `verification-before-completion` | Require verification evidence before claiming done | All agents |
| `brainstorming` | Design exploration before writing code | Coder, Orchestrator, Writer |
| `writing-plans` | Break projects into ordered tasks | Coder, Orchestrator |
| `executing-plans` | Batch execution with review checkpoints | Coder |
| `dispatching-parallel-agents` | Coordinate concurrent independent work | Coder, Orchestrator |
| `subagent-driven-development` | Per-task subagent dispatch with review | Coder, Orchestrator |
| `requesting-code-review` | Structured code review requests | Orchestrator, Reviewer |
| `receiving-code-review` | Evaluate feedback critically before applying | Coder, Reviewer |
| `using-git-worktrees` | Isolated worktrees for feature branches | Coder |
| `finishing-a-development-branch` | Merge, PR, or cleanup decision flow | Coder |
| `writing-skills` | Author and test new skills | Writer |
| `using-superpowers` | Discover and invoke available skills | All agents |

## Agent role templates

For multi-agent setups, copy the matching template into each agent's `SOUL.md`. If you run a single agent, `coder` covers the widest set of workflows.

| Role | Template | Focus |
| --- | --- | --- |
| Coder | [`templates/coder.md`](templates/coder.md) | TDD, debugging, verification, git worktrees |
| Orchestrator | [`templates/orchestrator.md`](templates/orchestrator.md) | Brainstorming, planning, parallel dispatch |
| Reviewer | [`templates/reviewer.md`](templates/reviewer.md) | Debugging, verification, code review |
| Researcher | [`templates/researcher.md`](templates/researcher.md) | Brainstorming, debugging, verification |
| Writer | [`templates/writer.md`](templates/writer.md) | Brainstorming, planning, writing skills |

See [`docs/agent-roles.md`](docs/agent-roles.md) for the full mapping and rationale.

## Customization

```bash
# Install specific skills only
./install.sh --skills brainstorming,test-driven-development,systematic-debugging

# Exclude specific skills
./install.sh --exclude writing-skills,using-superpowers

# Preview changes without creating symlinks
./install.sh --dry-run
```

To restrict skills per agent, add a `skills` array in `~/.openclaw/openclaw.json`:

```json
{
  "agents": {
    "list": [
      {
        "name": "coder",
        "skills": ["test-driven-development", "systematic-debugging", "verification-before-completion"]
      }
    ]
  }
}
```

## Updating and uninstalling

Because skills are symlinked, pulling upstream updates them immediately:

```bash
cd ~/.openclaw/superpowers && git pull
```

Re-run `./install.sh` if upstream adds new skills.

To remove the installed symlinks without touching your custom skills:

```bash
./uninstall.sh                 # interactive
./uninstall.sh --yes           # skip confirmation
./uninstall.sh --purge         # also remove ~/.openclaw/superpowers
./uninstall.sh --skills LIST   # remove specific skills only
```

## Upstream adapter and docs

- `.openclaw/` is structured to be submitted upstream to [obra/superpowers](https://github.com/obra/superpowers).
- [Detailed platform guide](docs/README.openclaw.md) covers installation, architecture, and troubleshooting.
- [Agent role mapping](docs/agent-roles.md) documents which skills fit each agent role.

## Credits

- [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent ([@obra](https://github.com/obra))
- [OpenClaw](https://openclaw.ai)

## License

[MIT](LICENSE)
