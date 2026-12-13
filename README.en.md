# Team Dev — an efficient AI-agent development team

[Español](README.md) | **English**

Team Dev defines a development team in plain Markdown. It is language-, model-, and harness-agnostic, with coordination designed not to become the main token cost.

Any environment able to read/write files and run commands can use it. The CTO hires subagents through the harness's delegation tool without asking for confirmation; if the harness has none, it warns you **before starting**, gives you the steps to enable it, and asks whether you will enable it or want it to continue in single-agent mode.

### Enabling subagents per harness

| Harness | What to do |
|---|---|
| Claude Code | Nothing: the `Agent` tool is on by default. |
| Codex (CLI/IDE) | Off by default: enable it with `/experimental` → *Multi-agents*, or in `~/.codex/config.toml`: `[features]` `multi_agent = true`, and restart. Codex only delegates when explicitly asked; `cto.md` already asks. To use a Tech Lead, raise `[agents]` `max_depth` to 2. |
| Gemini CLI | On by default in recent versions; on older ones set `"experimental": { "enableAgents": true }` in `settings.json`. Check with `/agents`. |
| Antigravity | On by default (`invoke_subagent`). If the agent asks approval for every tool call, adjust the review policy so subagents can write to `TASK_DIR` and the project. |
| ChatGPT web / Gemini web | No subagents and no disk access: single-agent mode only. Use Codex, Gemini CLI or Antigravity. |

Option names change between versions: if they are missing, search "subagents" / "multi-agent" in your version's docs.

## Efficient by default

The CTO does not staff from a fixed complexity quota. An extra agent requires evidence of need: independent work with no shared files, a missing specialty, risk-driven independent coverage, or a clear reduction in waiting time.

| Risk | Initial team |
|---|---|
| Low: localized, tested change | 1 developer + automated gate |
| Medium: multiple modules, internal contract, or new app/feature | 1 developer + 1 reviewer + 1 QA |
| High: migration, security, public API, concurrency/thread pools, complex DB queries or bulk DB loads, memory (leaks/release), N+1 or nested loops | 1 developer + 1 reviewer + 1 QA, with mandatory `R-*` risk focuses |

Start with at most two active developers, one reviewer, and one QA. Every expansion must be justified in the team record. UX is used only for a visual interface or human-facing flow change. PO, PM, and Tech Lead are conditional.

## Org chart

```text
                CTO  (may query anyone)
       ┌─────────┼──────────────┐
       PO        PM        Tech Lead(s)
                               │
                 Dev · Reviewer · QA · UX
```

Each agent talks only to its direct superior (recorded in `00-equipo.md`); peers do not message each other. Without a Tech Lead, the CTO leads directly. Only the CTO talks to the user, batching questions once.

## Compact communication

The task directory is the source of truth. The CTO owns a canonical state file; other roles write only deltas: acceptance criteria covered, paths/symbols changed, evidence, new decisions, and blockers.

- Briefs, plans, and full histories are not resent between agents.
- Clean reports stay short; detail is reserved for reproducible defects, risks, or irreversible decisions.
- One integrated gate runs build, lint, and the full suite. Review and QA reuse valid evidence.
- Phases are sequential: QA starts only when every lane has an `APROBADO` (approved) review. Never review and QA in parallel.
- A rejection returns only the affected lane; approved work is not restarted.

For migrations, split work at stable boundaries — project, library, or layer — rather than per file or class.

## Roles

| File | Role | Used when |
|---|---|---|
| [cto.md](cto.md) | CTO | Always: triage, staffing, coordination |
| [product-owner.md](product-owner.md) | PO | New project/feature or ambiguous scope; PRD and ADRs |
| [project-manager.md](project-manager.md) | PM | Several boundaries or dependencies; lane plan |
| [tech-lead.md](tech-lead.md) | Tech Lead | More than 3 execution agents or several areas |
| [senior-developer.md](senior-developer.md) | Developer | Implementation by file boundary |
| [code-reviewer.md](code-reviewer.md) | Reviewer | Medium/high risk or warning signal |
| [qa-engineer.md](qa-engineer.md) | QA | Integration gate at medium/high risk |
| [ux-designer.md](ux-designer.md) | UX | Visual interface changes |

## Workflow

```text
Task → CTO triage → [PO PRD/ADRs] → [PM plan] → smallest team
     → developer(s) on independent boundaries → proportional review
     → (every lane review APPROVED = gate-ready)
     → integrated gate (build/lint/tests + relevant QA/UX) → close
```

Independent lanes may run in parallel within the same phase; lanes sharing a contract are sequenced. Every fix, from review or QA, goes through a focused review before the gate. The limits are three fix cycles per lane and two gate rejections before escalating to the user.

## Task files

All task files are created inside this team's folder (`<path-to-team-develop>/tareas/`), **never in the target project**, even when the AI runs from the project directory. Sole exception: on close, accepted ADRs are copied to `<project>/docs/adr/` if the user approves. The CTO resolves this as an absolute path and passes it to every agent.

```text
<path-to-team-develop>/tareas/<YYYY-MM-DD_HHMM>-<slug>/
  00-brief.md       objective, risk, ACs, boundaries, commands
  00-estado.md      canonical state; CTO writes it
  00-equipo.md      agents used, who they report to, rationale
  00-estado-<área>.md optional; a Tech Lead's area state
  01-prd.md         optional; PO's PRD
  01-adr-<NNN>-<slug>.md optional; architecture decisions
  01-plan.md        optional; only for non-trivial scope
  01-ux-<K>.md      optional UX criteria
  02-dev-<K>-<N>.md compact development delta
  03-review-<K>-<N>.md focused verdict and findings
  04-qa-<K>-<M>.md integration gate
  05-resumen.md     result and coordination metrics
```

Templates live in [tareas/_plantilla](tareas/_plantilla).

## Usage

```text
Read <path-to-team-develop>/cto.md and act as CTO for this task:
"<task description>"
Project: <project path>
```

On Codex, Gemini CLI or Antigravity, if the model still does not delegate, add to the prompt: `Use subagents as cto.md says; do not ask for confirmation.`

The final report includes agents actually used, justified expansions, estimated handoffs/words, and reused checks. No dependencies or provider-specific APIs are required.
