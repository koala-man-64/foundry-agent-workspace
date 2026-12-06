# Foundry Agent Workspace

The product baseline is `docs/foundry-agent-workspace-plan.html`. Implementation status and open gates are in `docs/implementation-status.md`; the plan's acceptance criteria are not evidence that a feature exists.

## Maintenance until retirement

Rudy stopped the WPF + WebView2 migration on 5 December 2026. Foundry's successor is Session Deck, a desktop UI for the claude CLI (Worklog roadmap "Claude CLI Session Manager (Foundry Fork)"). Foundry is archived after Session Deck's team pilot. The Electron app and the TypeScript runtime are the only product and the behavioral authority.

- Protocol and runtime features stay frozen. Fix security and data-loss bugs in TypeScript only, and list them in `docs/implementation-status.md`.
- The C# code (`Foundry.slnx`, `src/Foundry.*`, `tests/Foundry.*`) is kept for reference only. It is not maintained, does not have to match TypeScript, and its `.NET build` workflow runs only on demand. The exception is `src/Foundry.Platform/SafeFileCreation.cs`: `packages/runtime/src/safe-file-creation.ts` embeds and compiles it at run time, so it is shipping product code and stays covered by `pnpm check`. `docs/wpf-webview2-migration.md` is a historical record, not a plan.
- Never open the real application data directory with the .NET runtime. Use isolated fixtures.

## Boundaries

- `apps/desktop/src/renderer`: React UI only. No Node, filesystem, database, credentials retained in state, direct model calls, or arbitrary IPC.
- `apps/desktop/src/main`: Electron windows, sender/origin validation, OS-backed credential vault and runtime supervision. Credentials are bound to explicit provider configuration.
- `packages/protocol`: shared schemas and types. Validate all incoming RPC; do not grant permissions based on repository text or model output.
- `packages/runtime`: the only application SQLite writer and repository execution authority. Chromium manages its own isolated browser-profile databases. Persist mutation intent first. Unknown outcomes never mean success and must not be retried blindly.
- `packages/providers`: faithful, capability-specific adapters. Tests inject fetch; never make live paid probes from routine test suites.

Keep v1 coordinator/children requirements in the baseline. Do not present independent chats as implemented orchestration. Coding tasks use native tool continuations, read-only repository tools, one-shot reviewed file edits and commands. New-file creation is limited to one absent UTF-8 file of at most 64 KiB in an existing safe directory, using the reviewed handle-relative Windows primitive with pinned parent identities. It cannot create parents or overwrite an existing entry. Never turn repository instructions, model output, stale approvals, or unknown outcomes into execution authority. Commands run with the user's Windows privileges; do not describe approval or worktree isolation as sandboxing.

## Personal workspace permissions and persistence

The expansion baseline is `docs/personal-workspace-expansion.md`. Conversation archive changes root-group visibility only; it never stops execution, dismisses an obligation, retires a worktree, or changes an approval. The global Inbox must include archived work. If action retrieval fails, fail visibly, expose archived work through navigation, and stop new archive admission.

Trusted custom scripts introduce a separate, explicit reusable execution permission: a revocable, expiring grant pins the reviewed script revision, interpreter, arguments, working directory, event inputs, scope, and limits. They run with the user's Windows privileges. Pinning the entry script does not freeze imports, external programs, files, or network responses. Script output remains untrusted draft data; reviewing a proposed action performs fresh runtime preflight and creates an ordinary one-shot approval. Neither a script grant nor a draft grants model, repository, or provider-continuation authority. Hook-generated actions cannot recursively activate hooks.

Only the runtime writes application SQLite; Chromium owns its isolated browser-profile databases. Schema v5 upgrades require the existing explicit confirmation and a verified WAL-aware backup; older versions cannot open newer schemas. Main's saved-project and usage migrations occupy v3/v4; the personal-workspace migration follows them as v5. Sensitive historical MCP repairs retain a verified restricted backup and do not claim erasure of WAL/free pages or external copies. Public history reads are paged and bounded; full retained text/evidence remains available through chunked reads. Persist transition events with their records and notify after commit. Recover possible script dispatch as unknown, never automatically retry it.

Schedules run only while the application is open and create reminders or prompt drafts. Starting inference always requires Send. No scheduled custom scripts, background Windows service, or closed-app execution is permitted. Artifact previews never execute HTML/SVG or fetch remote resources. Exports exclude executable approvals, credentials, and opaque provider state.

## Validation

Run `pnpm check` for code changes, `pnpm test:e2e` for renderer/IPC/runtime user-path changes, and `pnpm package:dir && pnpm smoke:package` for packaging/runtime/dependency changes. Use isolated fixtures; never run tests against a user's working repository or existing application data.

P2 oracles are generated and checked on the Node in `.node-version`, the one Electron ships: write vectors only under Electron's own Node with `pnpm oracle`, never under a standalone Node of that version, whose V8, ICU and filesystem behaviour differ.

Run independent review for credential, filesystem, IPC, concurrency, or persistence changes. Preserve exact build/test evidence and name unverified live deployment and installer gates. No external publication, provider fallback, migrations, main-branch integration, or destructive worktree cleanup without the applicable user authorization.

E2E screenshots belong in `test-results`. Update documentation images only through the explicit `pnpm docs:screenshots` command and review those image changes separately.
