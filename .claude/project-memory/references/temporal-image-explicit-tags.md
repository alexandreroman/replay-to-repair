---
name: "Temporal images carry explicit version tags"
description: "Dev server and markdown-renderer images are pinned to explicit versions, never latest or untagged; the UI must be 2.56.4+ for Chrome 158"
type: project
---

# Temporal images carry explicit version tags

Every Temporal image in `compose.yaml` is pinned to an explicit version tag:
the dev server (`temporalio/temporal:<cli-version>`) and the
`markdown-renderer` workaround service (`temporalio/ui:<ui-version>`). A
Temporal image is never referenced as `latest` or untagged. The two versions
are independent: the renderer only serves the `/render` route, so its UI
version need not match the one the dev server bundles.

The Web UI must be 2.56.4 or later: Chrome 158+ renders older UIs as a blank
page, because their `script-src 'strict-dynamic'` CSP blocks the dynamic
`import()` of the SvelteKit entry chunks (fixed upstream in
temporalio/ui#4126). The first dev server image bundling a fixed UI is
`temporalio/temporal:1.10.1` (UI 2.56.4); the standalone UI image is fixed
from `temporalio/ui:2.58.1`.

**Why:** the services set no `pull_policy`, so Compose runs whatever image a
floating tag resolves to in the local cache; two machines then run different
Temporal versions, and a stale cache brings back the blank-UI defect. An
explicit tag makes the demo deterministic.

**How to apply:** bump a Temporal image by editing its tag, never by
switching to `latest`. Before bumping the dev server, review the Temporal CLI
release notes for breaking changes against the `temporal` commands in the
`Makefile` (`workflow list`, `workflow show`) and the compose healthcheck
(`operator cluster health`). After any bump, run `make app-up`, complete an
`IssueTriageWorkflow`, and check in Chrome that the Web UI lists it and that
its User Metadata tab renders through the `markdown-renderer`.
