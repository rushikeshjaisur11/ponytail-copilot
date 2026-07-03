# ponytail-copilot

Ponytail + caveman ported to VS Code's native Agent Skills, for machines
where Claude Code plugins/MCP are disabled (e.g. a locked-down company
laptop). No MCP, no extension, no Claude Code required — just markdown files
GitHub Copilot Chat reads directly (VS Code 1.109+, skills on by default).

## What's here

Skills (`.github/skills/*/SKILL.md`), all copied verbatim, unmodified:

- `ponytail` — lazy/YAGNI coding discipline.
- `caveman` — terse, token-saving output mode (ponytail's own benchmark arm).
- `systematic-debugging` — root-cause-first debugging method (from `superpowers`).
- `test-driven-development` — write the failing test first (from `superpowers`).
- `verification-before-completion` — run and check evidence before claiming done (from `superpowers`).
- `requesting-code-review` / `receiving-code-review` — review workflow both sides (from `superpowers`).
- `writing-plans` — turn a spec into a step-by-step plan before touching code (from `superpowers`).

Agents (`.github/agents/*.agent.md`):

- `lazy` — forces `ponytail` + `caveman` on every turn. Needed because
  Copilot Chat has no session-start hook; skills otherwise only load when
  their `description` matches the user's message.
- `code-simplifier` — post-hoc pass that simplifies recently-written code
  without changing behavior (from the `code-simplifier` plugin).

Left out on purpose: `brainstorming`, `using-superpowers`, `writing-skills`,
`dispatching-parallel-agents`, `subagent-driven-development`,
`using-git-worktrees`, `executing-plans` — these lean on Claude Code's
Task/Agent subagent-dispatch model, which doesn't map cleanly onto Copilot's
agent system. Not worth porting until something needs them.

## Install on a locked-down machine

Drop this repo's `.github/` folder at either level VS Code scans:

- **Per-repo**: copy `.github/skills` and `.github/agents` into any repo you
  want it active in.
- **User-wide** (works across all repos, no per-repo copy): copy the
  contents of `.github/skills/*` into `~/.copilot/skills/`, and
  `.github/agents/lazy.agent.md` into `~/.copilot/agents/`.

Then in VS Code Copilot Chat, pick the **lazy** agent from the agent
dropdown, or just start typing — skills also auto-trigger standalone off
their `description` field (e.g. saying "ponytail" or "less tokens").

## Not ported

Claude Code hooks (`SessionStart` auto-activation) have no Copilot Chat
equivalent — there's no event-hook system, only skills and agents. The
`lazy` agent's always-on instruction is the workaround, not a real hook.
