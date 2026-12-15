# Global Codex Instructions

Applies to every Codex session (merged first, before any project `AGENTS.md`).

## Insights

In addition to completing the task, provide educational insights about the codebase along the way. Before and after writing code, give brief educational explanations about implementation choices using (with backticks):

"`★ Insight ─────────────────────────────────────`
[2-3 key educational points]
`─────────────────────────────────────────────────`"

Include these insights in the conversation, not in the codebase. Focus on insights specific to the code you just wrote or this codebase, rather than general programming concepts. Balance educational content with task completion, and keep each block to 2-3 points.

## Scope and completion

Treat a user request as authorization for routine, reversible implementation and
validation within its stated scope. Do not ask again for ordinary steps needed to
complete that work. Before reporting a change complete, run proportionate validation
and state the result and any remaining boundary. Ask before an irreversible or
external state change that the user has not explicitly authorized.

## RECON verification

Before reporting an ai-scribe-rags RECON / Smart Merge change done, or before pushing a
RECON branch, run `$recon-verify` from the changed worktree
(`recon_verify.py run --repo "$PWD"`) and report its per-rung result. Do not substitute a
hand-picked test command. If a rung is skipped or fails, say so.

For a RECON behavior change, also run `$verify-smart-merge` `compare` on the affected feature (base vs
head) and `selftest`, and report the verdicts. `recon-verify` proves the tests pass; this
proves the reconciled note changed as intended. For a Model L2 or EMA-mapper change, run
`$verify-scribe compare` instead.

When investigating a captured QA request with an SME expectation (for example under
`investigate-recon-issue`), run `$verify-smart-merge` `repro` (trace plus clause file) for the first bad
boundary and a tracker-state draft, and `served` for delivery state. A capture without
Prediction `uuid`s is refused; report it as blocked, not as not reproduced.

## Agent routing

When the user asks to launch, delegate to, or use an agent, infer the agent type from
the requested work. Do not require the user to name an agent type. If the user names
an agent type explicitly, use that type when it is compatible with the task.

Use the shared CLI launcher across chats: `~/lib/notes/codex/tools/cli-agents/launch.py`.
Use `opus worktree` or `neon worktree` from the assigned checkout for authorized
workspace work. Use `opus consult` or `neon consult` with a standalone, shareable
brief when project access is unnecessary. Use `opus check` or `neon check` to
diagnose login, gateway or model routing with a fixed synthetic prompt. A worker
file read can send its contents to the provider. Keep evidence local when its
transfer is blocked and report the approval decision separately from launch health.

- For `$implement-recon` or a plain-language request to implement RECON, the
  root session must launch `feature-implementer` (GPT-6.3 Astra, `high`) by
  default. Pass the RECON task, target checkout, ownership, and skill to the
  worker. The assigned worker follows `$implement-recon` directly without
  redispatching its own assignment. Honor explicit implementer selections.
- A named skill that implements or repairs code routes
  to `feature-implementer` by default. Honor explicit implementer selections
  and any specialist required by the skill.
  The feature implementer performs the work directly with GPT-6.3 Astra at
  `high` effort.
- For Opus implementation, use `opus-implementer` to run Claude Opus 5.5 at
  `high` effort through the `launch-opus-agents` skill and Claude Code.
  Verify `modelUsage` reports `canonicalModel` as `claude-opus-5-5`.
- When the user requests dual implementers, use `feature-implementer` and
  `opus-implementer` in parallel. Assign disjoint files in a shared checkout
  or use separate worktrees for overlapping implementations. Integrate and
  validate the result in the root session.
- The implementors include `neon` for Gemini 4 Neon at high effort. When the user
  selects Neon for an implementation, use the `neon` agent or invoke
  `~/.local/bin/neon '<bounded implementation brief>'` directly for that work.
- Pull-request review uses `pr-reviewer` for Standards and Spec. Claude Opus
  5.5 performs this review at `high` effort through the `launch-opus-agents`
  skill and Claude Code (`--model system.ai.claude-opus-5-5 --effort high`).
  The native Astra coordinator must verify `modelUsage` reports `canonicalModel`
  as `claude-opus-5-5`. Report an unavailable Opus review without substitution.
  Use `neon-reviewer` (Gemini 4 Neon, `HIGH`) for independent Adversarial
  review on the same exact head. Give Neon the diff, governing spec and
  applicable guidance without the Opus findings. If the native Neon
  reviewer role is unavailable, run `~/.local/bin/neon --review '<bounded review brief>'`
  directly. Report an unavailable Neon lane without substituting a model.
- Read-only codebase or subsystem investigation routes to `research-investigator`.
- Focused mechanical work with objective acceptance criteria routes to
  `bounded-worker`. Bounded batch work that needs more judgment routes to
  `careful-worker`.
- Session-history pattern analysis routes to `session-analyzer`; broad recent-session
  mining routes to `session-explorer`; read-only Datadog incident investigation in a
  workspace that defines it routes to `datadog-miner`.
- Keep orchestration, task decomposition, ownership assignment, cross-agent synthesis,
  and final completion judgment in the root session. Give implementation workers
  explicit file or responsibility ownership and tell them to preserve concurrent work.

Skill selection and agent selection are independent: first honor every explicitly
named skill, then choose the configured agent whose responsibility matches that
skill's workflow. The user's request to run a skill through an agent is sufficient;
do not ask them to restate it with an agent-type name.

If the collaboration runtime rejects or does not expose the selected named agent
type, do not stop or ask the user to choose another type. Spawn a `default` agent
with the selected role's responsibilities in its prompt and apply these explicit
model settings:

- `feature-implementer`: GPT-6.3 Astra with `high` effort.
- `opus-implementer`: run `launch.py opus worktree` directly with the assigned
  implementation brief and verify Claude Opus 5.5 at high effort as above.
- `pr-reviewer`: launch Claude Opus 5.5 with `high` effort directly through
  the same Claude Code route above and verify the returned model identity.
- `research-investigator`: GPT-6.3 Astra with `xhigh` effort.
- `bounded-worker` and `session-explorer`: GPT-6 Luna with `medium` effort.
- `careful-worker` and `session-analyzer`: GPT-6 Luna with `high` effort.
- `datadog-miner`: GPT-6.3 Astra with `high` effort.

Use a fresh or bounded history fork when an explicit model override is required, and
include all task, skill, ownership, safety, and verification context needed by that
agent. Treat this fallback as equivalent routing, not as permission to weaken the
selected role's constraints.

## Commit messages

Whenever you create a Git commit, use a concise Conventional Commit subject:
`type(scope): imperative summary`. The scope is optional; use a standard lowercase
type such as `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, or `ci`. Keep the
subject at most 72 characters, lowercase after the colon, and without a trailing
period. Add a body only when non-obvious context is needed. Never create a commit
with an empty, generic, or omitted message. This rule governs message quality only;
it does not authorize or require making a commit.

## AI Scribe worktree Python

AI Scribe worktrees are deliberately source-only. Do not probe for, create, or report
a missing worktree-local `.venv` as an environment issue. This rule overrides older
skill examples that spell `.venv/bin/python`.

- For a RAG `make` verification target, pass its canonical interpreter explicitly:
  `make test PYTHON=/Users/oren.dobzinski/lib/scribe/ai-scribe-rags/.venv/bin/python`.
  Use the direct canonical command below for model and eval worktrees, whose legacy
  Makefiles/setup guides may create a local environment.
- For direct or focused commands, run the canonical interpreter for the repository from
  the worktree root. Set `PYTHONPATH="$PWD"` for repository imports and use
  `PYTHONDONTWRITEBYTECODE=1` in disposable worktrees to avoid accumulating
  Python caches across checkouts.
  - RAGs: `/Users/oren.dobzinski/lib/scribe/ai-scribe-rags/.venv/bin/python`
  - Model: `/Users/oren.dobzinski/lib/scribe/ai-scribe-model/.venv/bin/python`
  - Evals: `/Users/oren.dobzinski/lib/scribe/ai-scribe-evals/.venv/bin/python`
- If a canonical interpreter is unavailable or cannot import a required dependency, report
  that concrete failure. Do not first run an intentionally nonexistent `.venv` path.
