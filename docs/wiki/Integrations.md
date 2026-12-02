# Integrations

> Repository copy of the published wiki [Integrations](https://github.com/westondunn/nextup-get-hired/wiki/Integrations) page. See [README.md](README.md) in this directory.

This page is a summary. The full record is [docs/INTEGRATIONS.md](../INTEGRATIONS.md), and the direction behind it is [decision 0002](../decisions/0002-standards-first-interoperability.md).

NextUp is meant to be useful with nothing connected. Connections are optional.

As of 2026-11-17:

- Read-only Gmail and Google Calendar import, and job-listing fetching from four providers (Adzuna, Greenhouse, Lever and Ashby), exist in the code. All ship off by default. For controlled local testing, the development launcher lets a maintainer enable Gmail and Calendar independently. Provider and platform validation is pending.
- Nothing has been validated for public use, so nothing has a support status.
- Other mail and calendar providers, sending mail, AI assistance and assistant or workflow access are not implemented. Which of them to build, and how, is undecided.

NextUp describes support in three terms, each of which needs evidence: **Tested**, **Experimental** and **Custom connection**. Tested applies to the specific NextUp version and configurations covered by dated evidence. Experimental requires documented opt-in and limited validation. Custom connection covers setup and connectivity checks for a documented interface, with compatibility depending on the endpoint supplied by the user. The release maintainer reviews each row before release. See the [support evidence and re-validation policy](../INTEGRATIONS.md#support-evidence-and-re-validation).

Published from commit `ea8b896`. Last synchronized: 2026-11-13 (wiki revision `accaa0b`). This draft has changed since then and has not been republished.
