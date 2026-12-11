# WorkNote live-QA remediation governance authorization

- **Recorded:** 2026-12-11 07:24:53 Asia/Bangkok (Codex client clock)
- **Requester / approver:** the user in this Codex chat, self-identified as
  project Leader. Account identity and any delegated authority beyond this
  task were not independently verified.
- **Authorization:** direct permission to expand WorkNote implementation
  across DATN-BE and DATN-FE, use a dedicated QA project, and fix the scope in
  `docs/qa/agent-worknote-fix-plan-2026-12-10.md`. The task also confirms the
  requested behavior that cadence changes take effect from the next period
  and that the editor's Save Draft action creates a Document Draft.
- **Effective time:** the scope is authorized by the requester at the recorded
  time. Application-code edits may start after the governance changes in
  Document, DATN-BE and DATN-FE pass their required review/merge gates. Until
  then, application source remains out of the write scope.

## Exact implementation scope after activation

- **DATN-BE:** existing Capture WorkNote/Work Report and Gateway Capture code;
  existing `scripts/work-note-agent/**`; and affected tests. Work includes
  cadence/scheduling and reminder correctness; Agent proposal/clarification,
  reset, context filtering, gateway and safe error behavior; Assessment;
  editor draft/save behavior; and version history/restore.
- **DATN-FE:** existing `src/components/work-notes/**`, related WorkNote query
  and hook code, and affected tests. Work includes the matching cadence,
  Agent, Assessment, editor, and history flows, plus associated QA-only UI
  validation.
- **Document:** only the relevant WorkNote workflow/governance records
  needed to keep approved behavior and implementation evidence aligned.
- **QA data:** a separately isolated QA project, test identities and synthetic
  content only. No real/shared records may be modified; no permanent deletion
  is authorized.

The source areas above do not grant scope to unrelated domains or broad
refactoring. If a correction requires changes beyond them, record the affected
files and obtain separate scope authorization first.

## Selected WorkNote implementation baseline

The current `origin/main` refs were read and verified against the remote
`refs/heads/main` on 2026-12-11. The following exact commits are selected as the
WorkNote implementation baseline because they are the current remote tips and
the recent WorkNote changes and contracts are traceable across all three repos:

| Source | Selected baseline revision | Evidence |
|---|---|---|
| DATN-BE | `9a4a5ce9c38f4f5d559e1b724bd0ae7c39484077` | local HEAD, `origin/main`, and remote `main` matched; latest WorkNote commits include `420120a` (2026-12-08) and `858b4e5` (2026-12-07) |
| DATN-FE | `a89a5a1c55f4e4158f9cb17458d43da9658702e9` | local HEAD, `origin/main`, and remote `main` matched; latest capture/WorkNote integration commits include `bedf932` and `a89a5a1` (2026-12-08) |
| Document | `243b5b32dff0697f8acc1b9d6f3bf35f8b1ea2ed` | local HEAD, `origin/main`, and remote `main` matched; latest WorkNote workflow / Work Report AI documentation is commit `243b5b3` (2026-12-07) |

This selection is scoped to the WorkNote live-QA remediation. The evidence is:
the BE OpenAPI `docs/openapi/work-note-v1.openapi.yaml` defines the existing
WorkNote/Work Report API; FE `AGENTS.md` requires following Document's canonical
decisions and forbids inventing payloads; Document
`research-docs/04_WORK_NOTE_WORKFLOWS.md` records the WorkNote lifecycle,
permissions and integrations; and the linked Git histories show the recent BE,
FE and Document changes above. The starting revisions are pinned before this
governance PR, so the authorization record itself does not silently move the
implementation baseline.

The selected baseline is sufficient for implementing and testing within the
existing accepted WorkNote contracts. It does not approve a new API contract,
schema or unresolved product/security decision. If implementation finds a
material conflict between the pinned source and the current accepted Document
contract, stop that dependent behavior, record the conflict, and obtain the
appropriate decision before proceeding. This is a task-scoped baseline, not a
claim that every DATN domain has been freshly audited.

## Limits retained

- Existing API changes remain contract-first; no unapproved request, response,
  error, scope, pagination, or streaming behavior may be invented.
- Any schema/model/collection/field/index/reference/default/validation or
  migration change remains a database change with its own DB branch and PR.
- Accepted architecture, ownership, authentication/authorization, security
  trust boundaries, audit and SAG integration controls remain in force.
- No changes to unrelated governance, project data, deployment or production
  settings. No production provider calls as part of local QA. No real/shared
  data edits or permanent deletion.
- Branches must be based on `origin/main`; feature/governance PRs target
  `main`. Required review, CI, branch protection and authorized human merge
  remain mandatory. Codex will not approve, merge, auto-merge or bypass them.

## Approval and audit boundary

This is the user's task-level implementation authorization and the selected
WorkNote task baseline. It is not independent Product/Security/Architecture/
Database approval, GitHub PR approval, or merge. This file is a proposal on its
governance PR until that PR and the corresponding BE/FE governance PRs are
reviewed and merged.
