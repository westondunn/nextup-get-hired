---
work_id: live-83-guarded-google-enablement
status: live
issue: 83
primary_model: gpt-6.2-astra
reasoning_effort: ultra
validation_model: gpt-6.2-sol
depends_on: live-10-google-connect-evidence,live-11-google-connection-lifecycle
approval_gates: full-verification
canonical_sources: backend/app/config.py,scripts/oss_env.py,docs/decisions/0003-google-connection.md,https://github.com/westondunn/nextup-get-hired/issues/83
last_reviewed_commit: 688dc09eb7e01e2506beee328fdebf968573c063
---

# Add guarded Google enablement

## Outcome

Provide one explicit, local, off-by-default way to enable selected Google read capabilities for controlled validation.

## Baseline and authority

Review [issue #83](https://github.com/westondunn/nextup-get-hired/issues/83) against current main. The connect flow (#10) and lifecycle backend (#11) are complete. Check the launcher, Compose configuration, local session, vault, and provider request guards.

## Scope

Implement the accepted opt-in, independent capability flags, rendered-config refusals, secret scoping, and tests.

## Non-goals

No default enablement, staging support, live-account use, new scopes, or support claim.

## Interfaces and data flow

Read the optional `NEXTUP_DEV_GMAIL_SYNC_ENABLED` and `NEXTUP_DEV_CALENDAR_SYNC_ENABLED` from
`.env.dev`. Each accepts literal `true` or `false` and defaults to `false` when absent. Check
that each rendered API and worker value matches the local file. Document the Google endpoints
used for each read capability and verify that a disabled capability makes no requests.

## Safety and approval gates

Preserve loopback, local session, file secrets, value-free errors, and `require_live_requests`. Full verification and live accounts require separate approval.

## Implementation steps

Lock refusal/enablement contracts in tests, implement narrowly, update docs/matrix without raising support status, and open a PR.

## Verification

Run backend/config/script tests, lint/format checks, and guarded verification only if approved; provider calls remain mocked.

## Documentation and evidence

Separate implemented/available/tested status and record no support evidence from mocked calls.

## Stop conditions

Stop if ambient configuration can enable requests, secrets broaden to more services, or live Google access is requested without approval.
