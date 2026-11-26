# Project Memory

> When a new decision **contradicts** an existing
> memory note, do NOT silently override it.
> Instead: surface the conflict, quote the
> existing memory, explain how the new decision
> differs, and ask for explicit confirmation
> before updating. **Do NOT take any action** —
> no tool calls, no file writes — until confirmed.

> **Note wording** — state permanent facts in the
> present tense. A note read out of context must
> not reveal what it replaces or what just
> happened. Ban narration markers: "now", "no
> longer", "previously / used to", "reverses /
> replaces", "kept", "changed to", "reintroduce",
> "the user asked to". Phrase prohibitions
> positively ("ECS applies unconditionally"), not
> as the negation of a former state. Test: remove
> the note from its context — if a sentence only
> makes sense knowing the prior state, rewrite it.

- [Generated text must be in English](references/generated-text-language.md) — all code & docs are written in English regardless of conversation language
- [Architecture conventions](references/architecture-conventions.md) — no persistence, no shared Maven module, fully API-driven frontend
- [List triage workflows by WorkflowType server-side](references/list-triage-workflows-by-workflowtype.md) — filter server-side via the default WorkflowType search attribute; avoid custom search attributes
- [Demo design constraints](references/demo-design-constraints.md) — bug lives in the Activity, Workflow stays linear; no-owner (`none` token) fails it non-retryably (NoSuitableOwner); neutral "owner" vocabulary
- [Code style conventions](references/code-style-conventions.md) — 80 cols text / 120 code; latest stable deps (verify via context7); no blank line after a class declaration; present-tense code comments, no history narration
- [Interface Javadoc states the contract only](references/interface-javadoc-contract-only.md) — interface method Javadoc describes the caller-facing contract, never implementation or demo details
- [Project status](references/project-status.md) — implementation progress and the next step (single place tracking done vs. remaining)
- [Docker and Podman compatibility](references/docker-podman-compatibility.md) — runs on Docker (preferred) and Podman with no user intervention (host alias + COMPOSE auto-detect)
- [Spring AI structured output over raw String](references/spring-ai-structured-output.md) — use call().entity(record) to constrain the LLM to JSON rather than parsing a String
- [Structured output with thinking](references/structured-output-with-thinking.md) — needs Spring AI 2.0.2+; thinking at model default
- [Logging conventions](references/logging-conventions.md) — SLF4J 2.x fluent API with addKeyValue context; .log() message is a dotted domain code, not a sentence; Workflow.getLogger in workflow code (replay-safe)
- [ECS log format for all processes, always](references/ecs-logging-all-processes.md) — backend + worker emit ECS structured console logs unconditionally, including local/dev mode
- [Roster lives twice, per engine](references/skills-tool-owner-roster.md) — SKILL.md (LLM engine) vs. application-jev.yaml roster; a test keeps them synced
- [Roster specialties are mutually disjoint](references/roster-disjoint-specialties.md) — each problem area maps to one owner; alice owns backend/API/relational-DB, erin only analytics/ML
- [IssueGenerator dataset is balanced across owners](references/issue-generator-owner-balance.md) — ~6 issues per owner incl. erin analytics/ML; next() stays a uniform random pick
- [README must not mention Casper](references/readme-no-casper.md) — keep Casper out of the public README; Casper port-remap docs live in AGENTS.md only
- [Never print .env contents](references/never-print-env-contents.md) — single `.env` (no `.env.local`); never cat/echo it (holds a live ANTHROPIC_API_KEY); check presence without revealing values
- [TEMPORAL_DEBUG for IDE debugging](references/temporal-debug-deadlock.md) — set TEMPORAL_DEBUG=true to debug workflows/replay with breakpoints without a PotentialDeadlockException (TMPRL1101); keep off in CI
- [Running workflows in @SpringBootTest against the test server](references/spring-boot-test-temporal-worker.md) — `test` profile overlay (application-test.yaml) keeps base config; worker-auto-discovery from base, starter starts the WorkerFactory with the context
- [Owner-selection reason is optional (best-effort)](references/owner-selection-reason-optional.md) — reason tolerated as null/blank; TriageStatus shares identical shape + Jackson annotations across worker and backend
- [Authoritative Maven version lookup](references/maven-version-lookup.md) — read maven-metadata.xml and take the newest unqualified `<version>`; `<release>` may be a milestone, solrsearch lags
- [Replay fixture embeds the owner-selection reason string](references/replay-fixture-reason-sync.md) — fixture hard-codes TriageActivitiesImpl's reason; replay test won't catch drift, resync via make capture-history
- [Frontend styling: Tailwind v4 browser build](references/frontend-tailwind-v4-browser.md) — pinned @tailwindcss/browser CDN, theme tokens in a CSS-first @theme block, no build step
- [Verify the dashboard in a painting browser panel](references/dashboard-browser-verification.md) — card animations only advance in the visible panel; headless reads of opacity/innerText mislead
- [Temporal user metadata is UI-only](references/temporal-user-metadata-ui-only.md) — summary/details label the Web UI, the memo stays the programmatic source; replay-safe
- [Temporal images carry explicit version tags](references/temporal-image-explicit-tags.md) — never latest/untagged; UI 2.56.4+ for Chrome 158
- [Workflow input wire names must match the replay fixture](references/workflow-input-wire-names-replay.md) — renaming an Issue component fails replay until make capture-history runs
- [Jev's decision-model wire format](references/jev-wire-format.md) — choice/score/noul batch in one call; the spring-ai-typesafe SDK owns the format
- [Engine credentials and model ids are environment variables](references/engine-env-var-naming.md) — provider-named vars, model default in YAML
- [Temporal owns every retry](references/temporal-owns-every-retry.md) — the Activity retry policy is the only retry; no client-side retry
- [Client timeouts fit the Activity deadline](references/client-timeouts-inside-activity-deadline.md) — both engines time out below the 30s start-to-close
- [Metrics use the plain Micrometer API](references/native-friendly-micrometer-metrics.md) — constructor-injected MeterRegistry, no @Timed/AOP/proxies; native-friendly
- [Worker auto-discovery](references/temporal-workers-auto-discovery-config.md) — workflow-packages scans @WorkflowImpl; activity beans need the flag
- [README screenshot border treatment](references/readme-screenshot-border.md) — rounded #828892 frame, transparent corners, geometry scaled to image width
