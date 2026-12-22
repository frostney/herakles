# Agent Instructions

## Authoritative Docs

- Product language: `CONTEXT.md`
- System model: `docs/architecture.md`
- Implementation conventions: `docs/code-style.md`
- Development workflow: `docs/tooling.md`
- Decisions: `docs/adr/`

Read the relevant source before changing that area. Keep decisions in one place; do not restate architecture or code-style detail here.

## Hard Constraints

- Use Bun for package management, scripts, tests, TOML parsing, serving, bundling, and subprocess-oriented runtime code. Do not introduce npm, pnpm, yarn, or Vite.
- Do not introduce project-local Herakles config, synced machine profiles, a remote sync API, or a generic remote shell/API endpoint.
- Keep `_herakles/herakles.toml` as the canonical configuration. Do not introduce `herakles.local.toml`, project-local Herakles config, or alternate synced config files.
- Keep generated state out of synced configuration. Local Herakles artifacts belong under ignored folders inside `_herakles`.
- Keep the CLI a thin control surface over the core services; do not duplicate project resolution, workspace up planning, validation, or config mutation logic in CLI commands.
- Never silently move, delete, prune, push, or publish repositories.
- Add optional features as plugins, not core commands ([ADR 0018](docs/adr/0018-plugin-system.md)).

## Runtime / Commands

```sh
bun install
bun test
bun run lint
bunx tsc --noEmit
bun run quality
```

Smoke CLI changes with `bun run herakles -- <command>`; before handoff, run the [live verifier](DEFINITION_OF_DONE.md#live-verifier) on a scratch root.

## Code Organization

Do not add a directory map here. Source ownership belongs in the implementation conventions doc.

## Testing

- Use `bun test` for the full suite.
- Add focused tests near the behavior surface being changed; do not add tests that only restate implementation.
- Prefer fake `git` and `gh` binaries or injected loaders over live network or tool mutation.
- Before handoff, review resolution, or PR creation, verify the applicable items in [DEFINITION_OF_DONE.md](DEFINITION_OF_DONE.md).

## Safety / Boundaries

- Use explicit typed plan/apply paths for repository operations.
- Preserve user or generated changes. Do not revert unrelated files or use destructive Git commands unless explicitly requested.

<!-- known-good-route:agents:begin -->

## Agent skills

Generated from the `metadata.agents-role` and `metadata.agents-text` of the skills installed in `.agents/skills`. Edit outside the `known-good-route:agents` markers only.

Delivery (defaults, no `ORCHESTRATION.md`): entry points that develop, review, test or publish a change continue through `/deliver` to the `merged` endpoint. A defaulted setting gives way to a default stated in the person's standing global agent instructions.

- Start with `/create-issue`: File a project-aligned GitHub issue from a short description.
- Start with `/create-pr`: Publish the current change as a pull request and bring it to ready for review.
- Start with `/implement`: Develop an issue or idea until its requirements are verified.
- Start with `/update-pr`: Push new changes to an existing pull request and refresh its metadata.

<!-- known-good-route:agents:end -->
