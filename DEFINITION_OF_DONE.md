# Definition of Done

Use this gate before handoff, review, or PR creation. A change is not done until every applicable item is satisfied or explicitly marked out of scope by the user.

## Implementation

- The delivered behavior matches the issue, confirmed mini-spec, or requested documentation change without hidden scope changes.
- The change follows the project language in [CONTEXT.md](CONTEXT.md) and the relevant boundaries in [Architecture](docs/architecture.md) and [Code Style](docs/code-style.md).
- CLI changes call the shared core services instead of duplicating project resolution, workspace spin-up planning, validation, or config mutation logic.
- `_herakles/herakles.toml` remains the canonical synced configuration; generated state remains under ignored `_herakles` folders.
- Repository operations stay explicit, typed, and non-destructive. Herakles must not silently move, delete, prune, push, publish, or duplicate repositories.

## Tests and Verification

- Focused tests cover the behavior surface that owns the contract, such as service tests for domain behavior or CLI invocation tests for command behavior and output.
- Relevant focused checks pass before broader checks.
- Before handoff, review resolution, or PR creation, run the local gate bundle:
  - `bun run lint`
  - `bunx tsc --noEmit`
  - `bun test`
  - `bun run quality`
- Focused tests and CLI smoke checks (`bun run herakles -- <command>`) are useful during development, but they do not replace the local gate bundle or the [live verifier](#live-verifier) before handoff.

## Live Verifier

Herakles's user runs the CLI against their real workspace: `herakles up --root <workspace>` on every machine's setup, and the other commands by hand. The live verifier runs the changed command on the real workspace's configuration, inside a scratch root, so nothing in the real workspace is touched.

- **Scope:** a change is in scope when it changes any path under `src/`, `bin/` or `scripts/`, or `package.json`, `bun.lock` or `tsconfig.json`: what the shipped binary is built from. Any other change (documentation, skills, workflows, tests alone) has no live verifier.
- **Where:** a machine with the real workspace and a signed-in `gh`. Without one (CI, a cloud agent), the verifier cannot run: the pull request or delivery report says so, and the delivery is blocked on it.
- **Setup, one script per verification** (separate shell calls do not share the scratch path): `s=$(mktemp -d); trap 'rm -rf "$s"' EXIT; touch "$s/.start"`, then `bun run herakles -- init --root "$s"` and `cp <workspace>/_herakles/herakles.toml "$s/_herakles/"`. Never pass the real workspace as `--root`, and never edit its files.
- **Run** the changed command from the checkout, as `bun run herakles -- <command> --root "$s"`:
  - `up --dry-run`, whose plan covers every tracked project.
  - Behaviour that needs checkouts (cloning, fetching, worktrees, `status`, `validate` or `doctor` results for cloned projects, external plugins): first narrow `$s/_herakles/herakles.toml` to one or two `[project.<id>]` tables of real repositories (and the plugin project a plugin change needs), run a real `up` to clone them, and a second `up` for a change to fetching.
  - `add`, `remove`, `status`, `validate`, `doctor`, `projects list|show|import|refresh|set-state|archive`, `config show|apply` or `plugins list` as the change touches them. A bundled plugin's command needs a `[plugins.<name>]` table in the scratch configuration, and runs in its dry-run or listing form where it has one.
  - `projects promote` and `projects rename`, which change hosted repositories when applied, only without `--apply`: applying them is the person's decision, not the verifier's.

  Then `bun run build` and the same command from `./dist/herakles`, the form a release ships.
- **Pass:** each command exits 0, the lines of its output the change affects show the changed behaviour, and nothing in the real workspace changed: `find <workspace> -maxdepth 3 -newer "$s/.start" -not -path '*/_herakles/worktrees/*' -not -path '*/_herakles/cache/*'` lists nothing the run wrote (a path another process changed at the same time, such as a sync of `herakles.toml`, is named and set aside). The pull request gives each command and those lines.
- **When:** before handoff on the final head, and, for a `merged` delivery, again from a checkout of the merge commit. A merge deploys nothing (releases are tag-driven, [Deployment](docs/deployment.md#release-status)), so the merged revision is the delivered result. Machines get a change through a release and the way they install it ([Deployment](docs/deployment.md)); running the released CLI on a machine after that is the release's check, not `merged`'s.
- **After any merge**, in scope or not: `git fetch`, then check that the merge commit carries the pull request's own change: `git diff -U0 <merge-sha>^ <merge-sha>` and `git diff -U0 <merge-sha>^...<head-sha>`, each piped through `git patch-id --stable`, give the same id, and their `--name-status` lists match. For a change out of scope, that check is the whole after-merge check.

## Documentation and Decisions

- Documentation is updated when commands, structure, project language, constraints, workflows, user-facing behavior, or implementation evidence expectations change.
- Durable terminology changes are captured in [CONTEXT.md](CONTEXT.md) without implementation details.
- Durable architecture or design decisions are recorded as ADRs under `docs/adr/` only when the decision is hard to reverse, surprising without context, and the result of a real trade-off.
- Existing ADRs remain immutable except for link maintenance or explicit supersession.

## Handoff

- The diff has been self-reviewed against the issue, mini-spec, or user request criterion by criterion.
- The changeset has been reviewed by a separate review pass from the implementation work, using `/review` when available or a documented manual diff review when it is not.
- Review comments are answered in their originating threads and resolved when fixed; do not add top-level PR comments unless the user explicitly asks.
- Reviewer-facing context is captured in the PR body or handoff: summary, constraints, tests run, docs updated, ADR links, residual risks, skipped checks, and intentionally deferred work.
- There are no unrelated changes mixed into the handoff unless the user explicitly requested them.
