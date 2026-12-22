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

Herakles's user runs the CLI against their real workspace: `herakles up --root <workspace>` on every machine's setup, and the other commands by hand. The live verifier does the same with the change, on the real workspace's configuration, inside a scratch root so nothing in the real workspace is touched.

- **Scope:** every change to what the CLI does (`src/`, `bin/`, `scripts/build.ts`, `package.json`). A change that touches none of them (documentation, skills, workflows, tests alone) is out of scope: confirm its text on `main` instead.
- **Setup:** make a scratch root with `mktemp -d`, run `bun run herakles -- init --root <scratch>`, and copy the real workspace's `_herakles/herakles.toml` into `<scratch>/_herakles/`. Never pass the real workspace as `--root`, and never edit its files.
- **Run:** the changed command from the checkout against that root, with `bun run herakles -- <command> --root <scratch>`: `up --dry-run` (its plan covers every tracked project), then a real `up` or `add --source github --repo <owner/name>` on a configuration narrowed to one or two real repositories when the change touches cloning, fetching or worktrees; `status`, `validate`, `doctor`, `projects`, `config` or `plugins` as the change touches them. Then `bun run build` and the same command from `./dist/herakles`, the form a release ships.
- **Record:** the pull request gives each command and the lines of its output the change affects; it passes when they show the changed behaviour and nothing outside the scratch root changed.
- **When:** before handoff on the final head, and, for a `merged` delivery, again on a checkout of the merge commit. A merge deploys nothing (releases are tag-driven, [Deployment](docs/deployment.md#release-status)), so the merged revision is the delivered result. The fleet gets a change only through a release and the dotfiles pin that installs it; running the released CLI on a machine after that pin bump is the release's check, not `merged`'s.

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
