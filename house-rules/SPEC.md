# House Rules

**Spec v0.1, draft for review.**
Owner: Matt. Date: 2026-08-16. Status: nothing built yet; every name in here is a placeholder until the Decisions section is resolved.

"House Rules" is the working name for the whole program: the standards system, the repo pack, the shortlink, and the MCP server. Reject it fast if it doesn't land.

---

## 1. What this is

A system that lets an outside contributor point whatever coding agent they already use (Claude Code, Cursor, Copilot, Codex, Windsurf, Zed) at one of our open source projects and produce a PR that matches the project's rules on the first attempt.

It has three jobs, and the spec is organized around them:

1. **Delivery.** The contributor's agent learns the project's rules with zero setup. Cloning the repo is enough.
2. **Enforcement.** The rules are checked by machines before a human ever reviews, and the agent can run the exact same checks locally before the PR exists.
3. **Extraction.** A repeatable pipeline that mines each project for its real rules (written and unwritten) so the standards are true, not aspirational.

### Goals

- A first-time contributor's agent produces a PR that passes CI and standards review on the first attempt, without the contributor reading any docs.
- One source of truth per project. The in-repo files, the shortlink page, and the MCP server all compile from the same data. Nothing is maintained twice.
- Every human review comment a maintainer makes twice becomes a written rule or a lint within a week (the ratchet).
- Harness-agnostic. We never tell a contributor which tool to use.

### Non-goals

- Not a governance or CLA system. Licensing and contributor agreements stay wherever they live today.
- Not a replacement for human review. The system shrinks human review down to judgment calls by eliminating the mechanical comments.
- Not a product. If it becomes one later, fine, but v1 is for our projects.

---

## 2. How a contribution flows

The end-to-end journey the system is built around:

1. Contributor hits the shortlink (`go.[TK-domain]/{project}`) from a README badge, a tweet, or a conference slide. The page pitches the project and shows a one-line quickstart per tool.
2. They clone the repo. Their agent reads `AGENTS.md` automatically (or `CLAUDE.md`, which is a one-line import of it). The agent now knows the commands, the rules, the exemplar files, and the do-not-imitate zones.
3. If their tool supports project-scoped MCP (`.mcp.json` is checked in), it offers to connect to the House Rules MCP server. Optional, additive, never required.
4. The agent does the work, consulting rules and exemplars as it goes.
5. Before opening a PR, the agent runs `make preflight`: the exact same checks CI will run. Failures get fixed locally, while the contributor is still at their desk. This is the "right the first time" moment.
6. PR opens. CI runs the deterministic gates. The standards review action reviews the diff against the rules and cites rule IDs in its comments.
7. A maintainer reviews only what machines can't judge. If they leave a comment that isn't covered by a rule, the ratchet turns it into one.

---

## 3. Architecture

Five components. A is the source of truth; B, C, and D are three publications of it; E is the teeth.

### A. Standards repo (source of truth)

A single repo, `[TK-org]/house-rules`, holding the rules for every project plus the compiler that publishes them.

```
house-rules/
  projects/
    <project-id>/
      project.yaml          # repo, default branch, preflight command, maintainers
      rules/
        errors.yaml         # rules grouped by area, schema below
        testing.yaml
        naming.yaml
      exemplars.yaml        # canonical files to copy patterns from, with why
      do-not-imitate.yaml   # zones agents must not pattern-match against
  templates/                # AGENTS.md template, PR template, workflow files
  compiler/                 # builds every downstream surface from projects/
```

`project.yaml`:

```yaml
id: project-x
repo: org/project-x
default_branch: main
preflight: make preflight
maintainers: ["@alice", "@bob"]
standards_version: 3
```

#### The rule schema

Every rule, no exceptions, is one line plus a good example, a bad example, an enforcement tier, and provenance. Rules without examples barely steer agents. Rules without provenance don't survive maintainer review.

```yaml
id: err-004
area: errors
rule: Wrap external API failures in DomainError with a stable code; never let a raw fetch error escape a service boundary.
tier: preflight
enforced_by: scripts/preflight/check-error-wrapping.ts
rationale: Callers switch on error codes; raw errors break retry logic.
good: |
  try { ... } catch (e) { throw new DomainError('UPSTREAM_TIMEOUT', { cause: e }) }
bad: |
  const res = await fetch(url)   // throws a raw TypeError on network failure
source:
  kind: pr-review
  refs: ["project-x#482 (review comment)", "project-x#517 (review comment)"]
added: 2026-08-16
```

#### Enforcement tiers

| Tier | Meaning | Checked by |
|---|---|---|
| `machine` | Deterministic. Violations fail CI with no judgment involved. | Linters, formatters, type checkers, tests |
| `preflight` | Scriptable but project-specific. Checked by scripts that run in `make preflight` and again in CI. | `scripts/preflight/*` |
| `review` | Requires judgment. Checked by the standards review action and human reviewers. | AI review + humans |

The permanent pressure is downward: every `review` rule is a candidate to become `preflight`, every `preflight` rule a candidate to become `machine`. The % of rules in the bottom two tiers is a tracked metric (section 6).

#### Budget

Hard caps, because a bloated rules file is worse than none (agents deprioritize everything when everything is included):

- 50 rules per project, maximum. Priority = how often the rule was violated in mined history × how expensive the violation is.
- The core `AGENTS.md` stays under roughly 1,500 tokens. Full rule detail (examples, rationale) lives in linked files and in the MCP server, loaded on demand.

### B. The in-repo pack (per project, generated)

The compiler outputs these files into each project via a sync bot that opens PRs (batched weekly, or immediate for urgent rule changes). Header on every generated file: "Generated from [TK-org]/house-rules. PR changes there, not here."

| File | Purpose |
|---|---|
| `AGENTS.md` | The canonical brief. Read natively by Cursor, Copilot, Codex, Windsurf, Zed, Gemini CLI, Aider. Contents: what the project is, setup/test/preflight commands, the rules (grouped, with the top examples inline), exemplar files, do-not-imitate zones. |
| `CLAUDE.md` | One line: `@AGENTS.md`. Claude Code's import syntax; keeps a single source. |
| `AGENTS.md` (nested) | For large repos only: per-directory files with area-specific rules. |
| `.mcp.json` | Project-scoped MCP config pointing at the House Rules server (HTTP, no secrets). Claude Code and Cursor prompt the contributor for approval on first use. |
| `Makefile` (preflight target) | `make preflight` runs the identical check set CI runs: lint, typecheck, tests, `scripts/preflight/*`. Tool-agnostic on purpose; a `.claude/commands/preflight` wrapper is a nicety on top. |
| `.github/workflows/standards-review.yml` | The AI review gate (component E, gate 3). |
| `.github/pull_request_template.md` | Checklist including "ran `make preflight`, exit 0." |

`AGENTS.md` skeleton:

```markdown
# Contributing to <Project> with an agent
<!-- Generated from [TK-org]/house-rules v3. PR changes there. -->

## What this is
<two sentences, including what the project will not accept PRs for>

## Commands
- Setup: `make setup`
- Test: `make test`
- Preflight, required before every PR: `make preflight`

## Rules
<grouped by area; each rule one line; top rules carry inline good/bad examples,
 the rest link to detail>

## Copy these, not those
- Exemplars: `src/api/users.ts` (typical endpoint), `src/api/users.test.ts` (test shape)
- Do not imitate: `legacy/**` (pre-2024 patterns, scheduled for removal)

## Before you open a PR
1. `make preflight` exits 0
2. Diff touches only what the issue needs
3. PR description links the issue and states what you did NOT do
```

### C. The shortlink (front door)

`go.[TK-domain]/{project}`, serving two audiences from one URL:

- **Humans** get an onboarding page: what the project is, why contribute, per-tool quickstart (three commands each for Claude Code, Cursor, Copilot, Codex), and the README badge markup so maintainers can advertise it.
- **Agents** get the standards. `go.[TK-domain]/{project}.md` returns the full compiled standards as raw markdown; the HTML page carries a visible "for agents, fetch this URL" pointer. A root `llms.txt` indexes every project.

This is the invitation layer, not the delivery mechanism. Nothing breaks if a contributor never sees it, because the repo already carries everything.

### D. The MCP server (power layer)

Remote MCP server (streamable HTTP) at `mcp.[TK-domain]`. Public, read-only, rate-limited. Distributed through the checked-in `.mcp.json`, so nobody installs anything by hand.

Where the repo files are the static brief, the MCP server adds what static files can't do:

| Tool | Signature | Returns |
|---|---|---|
| `list_projects` | `()` | Project IDs, one-line summaries, standards versions |
| `get_standards` | `(project, area?, tier?)` | Compiled rules as markdown, filterable |
| `find_pattern` | `(project, query)` | Top 5 matching rules with their full examples, plus exemplar snippets |
| `get_exemplar` | `(project, concern)` | Canonical file path, permalink, snippet, and why it's canonical |
| `check_diff` | `(project, diff)` | Violations: `{rule_id, severity, file, line, note, suggested_fix}[]`. The pre-PR self-check. |

Design constraints:

- Every response is markdown, bounded in size, written for an agent to act on (rule IDs everywhere, so the agent can cite and re-query).
- `check_diff` burns model tokens (it's rules + a Claude call). It is keyed from day one; keys are free and issued from the shortlink page. Everything else is open.
- Telemetry: every tool call logs `(project, tool, query, timestamp)`. A weekly job clusters the queries and produces a gap report: what agents keep asking for is what the docs are missing. This feeds the ratchet with data instead of anecdotes.

Implementation is the house stack: TypeScript strict, Hono for HTTP (shortlink pages, raw markdown, and the MCP endpoint are one app with three surfaces), Drizzle + Neon for the compiled-rules cache and telemetry events, BullMQ + Redis for mining and sync jobs. Business logic lives in `services/`; routes, worker, and MCP tools are thin adapters over the same functions, and the zod schemas are shared across all three surfaces. HTTP runs serverless with the `neon-http` driver; the worker is a separate node process on a persistent host with a pooled connection. Migrations are generated and committed, never pushed.

### E. The enforcement ladder

Four gates plus the ratchet. Rules in context are suggestions; this is what makes them real.

1. **Deterministic CI.** Lint, format, typecheck, tests. Every `machine`-tier rule lives here. Required checks under branch protection.
2. **Preflight parity.** `make preflight` runs the identical set locally, plus the `preflight`-tier scripts. CI runs the same target, so skipping preflight doesn't evade anything; it just moves the failure somewhere slower. The PR template checkbox is social pressure, the CI job is the actual gate.
3. **Standards review action.** A Claude-powered workflow on every PR that reviews the diff against this project's rules only, and must cite a rule ID in every comment it makes. No rule ID, no comment; this is what keeps it from degenerating into generic AI review noise. Posts inline comments, sets a required `standards-review` check.
4. **Branch protection.** Gates 1 through 3 required, plus one human approval. The human is reviewing judgment calls, not formatting.

**The ratchet.** When a maintainer leaves a review comment not covered by an existing rule, they tag it `rule-candidate`. A weekly job collects tagged comments, drafts rule PRs against the standards repo (schema-complete, provenance linked to the triggering comments), and the maintainer approves or discards. Second occurrence of the same comment is the signal; one-offs stay one-offs.

**Security notes, non-negotiable:**

- The review action treats PR content (diff, description, comments) as untrusted input. Its instructions say so explicitly, it has no write access beyond posting reviews, and it runs with no secrets exposed to fork-triggered contexts.
- Fork PRs never get secrets. The action runs on `pull_request` with a read-only token wherever the platform allows; anything needing more runs post-merge.
- Actions are pinned to SHAs.
- `.mcp.json` contains a URL and nothing else. No tokens, ever.

---

## 4. The extraction pipeline

How a project gets populated. This is a runbook; it runs once to onboard a project and re-runs quarterly. Steps 1 through 3 and 5 through 6 are agent work (fan-out, mostly unattended). Maintainers spend about an hour total.

**Step 0: Pick the project, get access.** Pilot selection is Decision 1.

**Step 1: Harvest the explicit.** (agent, ~1 hour) CONTRIBUTING.md, lint and formatter configs, CI workflows, PR templates, CODEOWNERS, any existing agent files. Everything here is already enforced or already written; it seeds the `machine` tier and the commands section.

**Step 2: Mine the review history.** (agent fan-out, ~half a day) The gold. Last 12 months: roughly the last 200 merged PRs and last 50 closed-unmerged ones.

- Cluster recurring review comments. A comment theme appearing 3+ times across different authors is a rule that was never written down.
- Diff first-push against merged-version on each PR. What maintainers made people change is a rule by definition, whether or not anyone commented.
- Closed-unmerged PRs get read for *why*. Rejection reasons are the sharpest rules in the set.

Every candidate rule out of this step carries provenance links to the PRs and comments that produced it.

**Step 3: Pattern census.** (agent) Read the code the way a new contributor's agent would. Output: one canonical exemplar file per concern (endpoint shape, test shape, error handling, naming), and the do-not-imitate zones (legacy areas an agent would otherwise happily pattern-match against). Confirmed in step 4.

**Step 4: Maintainer interview.** (human, 30 minutes) The only human-required step. The ten questions, verbatim, in the appendix. Output: reject reasons the history didn't surface, exemplar confirmation, and the project's "tested enough" definition.

**Step 5: Synthesize.** Dedupe steps 1 through 4 into the rule schema. Priority = frequency × cost of violation. Cap at 50. Every rule gets its good/bad example written now, sourced from real project code where possible. Assign tiers; anything scriptable gets a preflight script stubbed.

**Step 6: Golden-task validation.** The acceptance test, and the step everyone skips. Take 5 already-merged PRs, spanning small fix to medium feature. Hand an agent only the original issue text plus the new standards pack, in a clean clone. Compare its attempt to what actually merged.

- **Pass:** gates 1 through 3 green on first attempt, and a maintainer eyeball says "I'd have merged this."
- **Ship bar: 4 of 5 pass.** Below that, the failures tell you exactly which rules are missing or mis-written. Iterate the pack, not the agent, and re-run.

**Step 7: Ship and ratchet.** Sync bot opens the pack PR to the project. Review action goes live the same day. Ratchet runs weekly, full re-mine runs quarterly.

Per-project cost: 2 to 3 days of agent wall-clock, about 1 hour of maintainer time.

---

## 5. Rollout

| Phase | Trigger | Ships |
|---|---|---|
| 1 | Now | Pilot project: standards repo (A), in-repo pack (B), enforcement gates (E). No MCP, no shortlink. One week including extraction. |
| 2 | Pilot pack passes golden tasks | Shortlink service (C), README badge, public "contribute with your agent" push. |
| 3 | Second project onboards | MCP server (D), `.mcp.json` added to both repos, telemetry live. Centralization starts paying rent here and not before. |
| 4 | MCP traffic exists | `check_diff` tool, gap-report dashboard, telemetry-driven doc fixes. |

Phase 1 deliberately excludes the MCP server. One project served by static files needs no server, and building D first is the classic way this kind of project dies with nothing shipped.

---

## 6. Metrics

Baseline is measured on the pilot's trailing 90 days of external PRs before launch. All targets are for external (non-maintainer) PRs.

| Metric | Target |
|---|---|
| First-attempt green rate (gates 1-3 pass without a fix-up push) | ≥ 70% within 60 days of launch |
| Human review comments per external PR | Down 50% within 90 days |
| Time from PR open to merge, first-time contributors | Down 50% within 90 days |
| Rules enforced at `machine` or `preflight` tier | ≥ 60% at launch, rising every quarter |
| Docs gaps closed from MCP telemetry | Tracked from phase 4; target set after one month of data |

If first-attempt green doesn't move, the standards pack is wrong, and golden tasks (step 6) get re-run before anything else gets built.

---

## 7. Risks

| Risk | Mitigation |
|---|---|
| Files, shortlink, and MCP drift apart | They can't; all three compile from A. There is no hand-edited downstream surface. |
| Rules doc bloat, agents deprioritize everything | Hard cap of 50, token budget on AGENTS.md, detail loaded on demand via links and MCP. |
| Agents skip preflight | CI runs the identical target, so the gate holds; skipping only moves failure later. |
| Prompt injection through PR content into the review action | PR content treated as untrusted, action has review-only permissions, no secrets in fork contexts, pinned actions. |
| Maintainers reject the rules ("that's not how we work") | Every mined rule links to their own review comments as provenance. Step 4 gives them the pen before anything ships. |
| MCP server down | Files are the baseline; the server is additive. An outage degrades nothing that phase 1 shipped. |
| `check_diff` cost blowup | Keyed access, per-key rate limits, bounded diff size. |
| Sync-bot PR noise annoys maintainers | Batched weekly, immediate only for rules tagged urgent. |

---

## 8. Decisions needed

Each with a recommendation so review is approve/override, not open-ended.

1. **Pilot project.** No recommendation possible from here; Matt picks. The best pilot has active external PRs (so baselines exist) and at least one maintainer besides Matt willing to do the 30-minute interview.
2. **Name.** Recommendation: keep House Rules unless it collides with something in the space. It says exactly what it is.
3. **Domain.** `go.[TK]` and `mcp.[TK]` need a home. Recommendation: whatever short domain is already owned; buying a new one is a phase 2 problem.
4. **`check_diff` access.** Recommendation: keyed from day one, free keys, issued instantly from the shortlink page. Open is asking for a token bill with no name attached to it.
5. **Standards repo visibility.** Recommendation: public, in the same org as the projects. The rules are marketing; hiding them undercuts the pitch.
6. **Hosting.** Recommendation: house stack defaults. HTTP serverless, worker on the existing persistent boxes, Neon and Redis as usual.

---

## Appendix A: the maintainer interview

Thirty minutes, recorded, these ten questions:

1. Walk me through the last five PRs you rejected or sent back hard. What was wrong?
2. What do first-time contributors always get wrong here?
3. Which three files should every new contributor copy patterns from?
4. Which parts of the codebase should nobody imitate, and why are they still there?
5. What does "tested enough" mean in this project? What needs a test, what doesn't?
6. What naming or structure conventions are enforced but written nowhere?
7. What do you personally run before you trust a change?
8. Which dependencies or patterns are banned, and what's the story behind each ban?
9. What makes you trust a PR author immediately?
10. If you could auto-reject PRs for one thing, what would it be?

Questions 1, 8, and 10 produce the sharpest rules. Question 4's second half matters: "still there" zones need do-not-imitate entries, not cleanup promises.

## Appendix B: mechanisms this relies on (verified 2026-08-16)

- `AGENTS.md` is the open standard for in-repo agent instructions, stewarded by the Linux Foundation's Agentic AI Foundation, read natively by Cursor, Copilot, Codex, Windsurf, Zed, Gemini CLI, and Aider. Claude Code reads `CLAUDE.md` and imports with `@AGENTS.md`. ([field guide](https://www.iuriio.com/blog/posts/2026/05/agents-md-field-guide-2026), [spec guide](https://www.morphllm.com/agents-md-guide))
- Project-scoped MCP via a checked-in `.mcp.json` is supported by Claude Code (with a first-use approval prompt) and Cursor (`.cursor/mcp.json`). ([Claude Code MCP docs](https://code.claude.com/docs/en/mcp), [cross-agent MCP config](https://platform.uno/blog/mcp-configuration-across-ai-agents/))
- The standards review gate is the Claude Code GitHub Action with a custom prompt; the same mechanism GitHub's own PR review bots use.
