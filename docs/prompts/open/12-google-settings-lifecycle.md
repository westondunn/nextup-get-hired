---
work_id: live-12-google-settings-lifecycle
status: live
issue: 12
primary_model: gpt-6.2-astra
reasoning_effort: ultra
validation_model: gpt-6.1-terra
depends_on: live-11-google-connection-lifecycle
approval_gates: full-verification, visual-accessibility-validation
canonical_sources: frontend/src/hub/GoogleConnectionCard.tsx, frontend/src/hub/google-api.ts, docs/decisions/0003-google-connection.md, https://github.com/westondunn/nextup-get-hired/issues/12
last_reviewed_commit: 688dc09eb7e01e2506beee328fdebf968573c063
---

# Verify Google lifecycle controls in Settings

## Outcome

Settings presents every accepted #11 lifecycle state with accessible test, reauthorize, and
disconnect actions, granted capabilities, last-success/staleness information, and actionable errors.

## Baseline and authority

Review current `origin/main`, issue #12, the [merged Settings implementation](https://github.com/westondunn/nextup-get-hired/pull/79)
and the [release checklist](../../RELEASE_CHECKLIST.md#google-connection). The merged change
includes per-capability states, lifecycle actions, and synthetic browser, focus and reflow
checks. The outstanding accessibility evidence is a screen-reader listening session.

## Scope

- Compare each issue criterion with the current UI, tests and existing browser evidence.
- Exercise the Settings card with a screen reader and synthetic connection states, including
  status changes, failures, disconnect confirmation and focus after cancel or session expiry.
- Correct reproduced accessibility defects and cover each correction with a regression test.

## Non-goals

Backend behavior, Google permissions, live-account validation, and wider Settings redesigns fall
outside this issue.

## Interfaces and data flow

Exercise the existing #11 API through the Settings card with synthetic responses. Check that
the card keeps secrets out of component state and browser storage, uses `safeHref` for links
and offers an actionable local retry when the status service is unavailable.

## Safety and approval gates

Use a synthetic installation. Preserve the local-session boundary, disconnect confirmation,
imported records and user edits. Confirm the hands-on accessibility session is authorized and
obtain the per-run opt-in before full disposable verification.

## Implementation steps

1. Link each acceptance criterion to coverage on the reviewed commit.
2. Record the screen reader, OS, browser, steps, actual announcements and resulting focus.
3. Fix and recheck any failed criterion in the existing card. Record gaps when a step cannot run.
4. Submit a review-ready pull request with results and any focused corrections.

## Verification

Run affected Vitest and mocked browser scenarios for code changes, plus the frontend build and
format checks. Check accessible names, visible focus and keyboard navigation. Record the actual
screen-reader output separately from the DOM accessibility tree and automated assertions.

## Documentation and evidence

Link the dated results and exact commit from the release checklist and Settings walkthrough.
Retain the #14 gate for provider and clean-machine validation.

## Stop conditions

Keep the acceptance gate open when a screen-reader session or a required scenario lacks evidence.
