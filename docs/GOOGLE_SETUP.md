# Validate a read-only Google connection on Linux

**Run status on 2026-12-02: pending.** This is the procedure for [issue #14](https://github.com/westondunn/nextup-get-hired/issues/14). The first target is a clean Linux x86-64 VM with Docker Engine and the Compose plugin. The [integration matrix](INTEGRATIONS.md) records the current support status.

## Before the run

- Select the exact NextUp commit containing the accepted [Settings work](https://github.com/westondunn/nextup-get-hired/issues/12) and [guarded development settings](https://github.com/westondunn/nextup-get-hired/issues/83). On earlier commits the launcher refuses enabled sync flags. Wait for those prerequisites before testing.
- Obtain explicit maintainer approval for the clean VM run, the dedicated Google test account and the capability cases to exercise. Confirm the account privately and that its mailbox and primary calendar contain only synthetic data. Use a browser profile on each case VM signed in only to that account. Arrange separate per-run approval for the same-commit disposable verification.
- For Gmail, prepare a recent synthetic incoming message labelled `job-search`. For Calendar, prepare a synthetic event tomorrow on the primary calendar. Know which items to expect. Keep the test client and project exclusive to this run so revoking it cannot affect another application.

## Start the local installation

1. Use a fresh VM with no existing NextUp projects, volumes, environment files or credentials. Install Git, Python 3.12 or later, a browser, Docker Engine and the Compose plugin. Run as a non-root user with access to the VM's Docker Engine. Check `python3 --version`, `docker version` and `docker compose version`. The first build needs network access to fetch images and dependencies. [Docker's Linux installation guides](https://docs.docker.com/engine/install/)
2. Clone the repository, check out the approved full commit SHA and record the result of `git rev-parse HEAD`. Run the launcher commands below from that checkout.

   ```sh
   git clone https://github.com/westondunn/nextup-get-hired.git
   cd nextup-get-hired
   read -r -p 'Approved full commit SHA: ' nextup_run_sha
   git switch --detach "$nextup_run_sha"
   git rev-parse HEAD
   python3 scripts/local.py --env dev start
   ```

3. The first `start` creates the private `.env.dev` and `.secrets/dev/` files and builds the images. On an empty database the runtime services can refuse startup until the schema exists. Run `python3 scripts/local.py --env dev migrate` in an interactive terminal. Check the plan identifies a fresh development database, then type the displayed confirmation code. Run `python3 scripts/local.py --env dev start` again, then `python3 scripts/local.py --env dev status`. For any other refusal, record the failing step and resolve it before proceeding. [Launcher and migration details](DEVELOPMENT.md#local-development-stack)
4. Open the frontend address printed by `status` in the VM browser (default `http://127.0.0.1:15173`). Use **Settings → Integrations**, enter the installation's setup code from `.secrets/dev/setup_code` in the local session form, and check that the Google connection reports both capabilities switched off. The default installation requires no Google account. Keep this unauthenticated installation on loopback.
5. Stop the stack with `python3 scripts/local.py --env dev stop`. In a local editor, set the two entries below in the repository-local `.env.dev` according to the approved case. The example selects Gmail alone. An omitted entry means `false`. Use lowercase literal booleans, one entry per key, and retain file mode 0600. Shell exports, duplicate keys and unsupported values cause a launcher refusal.

   ```dotenv
   NEXTUP_DEV_GMAIL_SYNC_ENABLED=true
   NEXTUP_DEV_CALENDAR_SYNC_ENABLED=false
   ```

6. Run `python3 scripts/local.py --env dev doctor`, then `python3 scripts/local.py --env dev start`. Open the same frontend address and unlock Settings again if prompted. If a flag is refused, check the selected commit, file and spelling. If Settings reports a missing encryption key, stop and check the existing install's secret provisioning before saving credentials. Replacing the key would make previously stored credentials unreadable.

## Register the test client

1. In the Google Cloud console, select a dedicated test project or create one using the project selector. Open **APIs & Services → Library** and enable the Gmail API, Google Calendar API, or both according to the planned cases. [Enable Workspace APIs](https://developers.google.com/workspace/guides/enable-apis)
2. Under **Google Auth platform → Branding**, use **Get started** if prompted and enter the test app name, support and contact details. Choose the project's audience. For this controlled run, use **External** with publishing status **Testing** and add the approved account under **Audience → Test users**. Google limits this mode to listed users and these mail/calendar grants expire after seven days. **Internal** restricts use to members of the owning Google organization and can require administrator approval. **External / In production** may require verification for these scopes and can show an unverified-app warning and a lifetime new-user cap. A test needs no production publication. Google's API Services User Data Policy applies to the project owner across these modes. [Consent setup](https://developers.google.com/workspace/guides/configure-oauth-consent) · [Audience and publishing status](https://support.google.com/cloud/answer/15549945) · [User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)
3. In **Data Access → Add or remove scopes**, select the approved read scopes: `https://www.googleapis.com/auth/gmail.readonly` for Gmail and `https://www.googleapis.com/auth/calendar.readonly` for Calendar. Google grants account-wide read access under these scopes. NextUp filters mail by the configured search and imports primary-calendar events in the selected window. [Google connection decision](decisions/0003-google-connection.md#5-capabilities-and-scopes)
4. Under **Clients → Create client**, select **Web application**. Set the name and add the frontend origin plus `/api/google/callback` under **Authorized redirect URIs**. Default examples are `http://127.0.0.1:15173/api/google/callback` and `http://localhost:15173/api/google/callback`. Register each address you intend to use, using its actual port, with no trailing slash. Keep the same hostname while connecting. Google allows HTTP on loopback and compares the complete URI. [Web server OAuth guide](https://developers.google.com/identity/protocols/oauth2/web-server)
5. Create the client. Copy its ID and the secret shown at creation into **Settings → Integrations → Google connection**, then select **Save client**. Compare the callback address now shown in Settings with the registered URI. Keep credential material out of the checkout, shell and run evidence. [Google's client management guide](https://support.google.com/cloud/answer/15549257)

## Exercise the connection

Use a fresh VM for each approved case (Gmail only, Calendar only, or both), or clone a baseline snapshot taken **before NextUp setup**. Complete the rollback and stop the previous case VM, keeping its volumes, keys and evidence. Repeat the local installation steps on the next VM at the same commit. Configure only its approved flags and enter the dedicated test client in Settings. Each case starts with an empty local database: previous imports can keep a later grant's sync from recording a verified-success time even when a new item imports. Record each case separately.

| Step | What to do and observe |
| --- | --- |
| Consent and refusal | Select the approved capabilities under **Access to ask Google for**, then **Connect Google account**. First cancel consent and confirm the client remains saved without a grant. Start again and confirm the dedicated account, app name and read-only permissions. In the combined case, grant only one capability on the first successful consent, verify Settings shows the other as missing, then use **Reauthorize Google account** to request it. In each case confirm Settings returns on loopback and lists exactly what Google granted. |
| Connection test | Select **Test connection**. Check its result for each enabled and granted capability. A denied capability should have no successful probe. Note that counts and last successful sync times have not changed while sync is off. |
| Read-only import | Enable only the approved sync switches. Their cards then show **Gmail search query** (default `label:job-search`) or **Look ahead (days)** (default 14). With Gmail enabled, use **Sync now** in the Gmail card to queue all eligible, enabled syncs. For Calendar alone, keep Gmail off and wait for the scheduled Calendar run (every 15 minutes by default) and worker completion. Choose **Refresh status** on the Google connection card for per-capability attempt and success times. Reopen Settings for the import counts, then verify the expected items in **Contacts → Imported mail awaiting review**. Verify the source items are unchanged in Google. Leave automatic application creation off. |
| Restart and retained edits | In Contacts, create a synthetic contact, select it and link an imported item to it. Stop and start the stack with the launcher. Unlock Settings if prompted, then use **Refresh status** and check the connection, contact link and enabled sync preferences survive. With usable credentials and the installation flags on, scheduled reads can resume after startup. |
| Revoked grant and recovery | Turn off each enabled sync switch **in Settings**. Keep the approved installation flags enabled in `.env.dev` so connection testing and reauthorization remain available. Remove the test app's access in the [Google account's third-party connections](https://myaccount.google.com/connections) and use **Test connection** to observe the refusal. Reauthorize the same account and retest. Record the recovery state. Re-enable only the approved sync, then complete the rollback. |

The browser opens Google's consent page. NextUp exchanges and refreshes credentials with `oauth2.googleapis.com`; its read probes and syncs contact `gmail.googleapis.com` and/or `www.googleapis.com` for the selected capabilities. Stop on unexpected scopes, data destinations or changes at Google. For `redirect_uri_mismatch`, compare the full URI shown in Settings with the Web client's authorized redirect URI and retry from Settings. For an expired local session unlock it again; for an administrator restriction record the refusal and consult the test-account administrator. [Settings walkthrough](DEVELOPMENT.md#google-connection-in-settings) · [Google's OAuth errors](https://developers.google.com/identity/protocols/oauth2/web-server#authorization-errors)

## Roll back

1. In Settings select **Disconnect Google connection → Confirm disconnect**. Verify that the saved client and grant are gone, both syncs are paused, and the imported items and contact link remain. Check the provider revocation result. If it is unconfirmed, use the dedicated account's **third-party connections** page, select the test app and remove any remaining access. Google revokes the project grant across its scopes. [Manage Google account connections](https://support.google.com/accounts/answer/13533235)
2. Run `python3 scripts/local.py --env dev stop`. Set both entries in `.env.dev` to `false`, then run `python3 scripts/local.py --env dev doctor` and `python3 scripts/local.py --env dev start`. Confirm Settings reports both capabilities switched off and the retained data still opens. If Google or the UI is unavailable, stop the stack first, set both flags to false, then start it; unlock Settings to remove the saved local client and verify provider removal independently.
3. Record the outcome and stop the dev stack. Keep its data volumes and generated keys intact through review. Link each case to automated verification at its exact commit. With explicit opt-in for that automated run, execute `NEXTUP_INTEGRATION_APPROVED=1 scripts/verify.sh` and record the result and secret-audit summary. This uses a separate disposable project with synthetic fixtures. Cases at the same commit can share this automated result.

## Run record

| Field | Result |
| --- | --- |
| Run date, full NextUp SHA, approval reference without account identifiers | Pending |
| Clean VM image/distribution, version, architecture, browser, Python, Docker Engine and Compose versions | Pending |
| Callback origin, consent audience, enabled/requested/granted capabilities for each case | Pending |
| Setup, permitted destinations, consent/refusal, probe, imports, read-only source check, restart and retained local edit per case | Pending |
| Revocation, recovery, disconnect, rollback to flags off and retained records | Pending |
| Same-SHA disposable verification, redaction audit and evidence links | Pending |

Record pass, fail or unexercised for each case and note the step and safe error category for any deviation. Publish only redacted observations and counts. Omit account addresses, message or event content, client identifiers and secrets, setup codes, tokens, callback queries, raw logs and browser traces. Link a failing result to a follow-up issue and keep the affected capability unvalidated. After review, update the [integration profile](INTEGRATIONS.md), [release checklist](RELEASE_CHECKLIST.md#google-connection), README status table and staged wiki summary only for the version, capabilities and platform actually exercised.
