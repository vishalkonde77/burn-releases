# AGENTS.md

This public repository distributes Burn release metadata and assets. Claude Code and Codex both read this file; its terse style is not a model for replies.

## What This Is

- Every commit is public immediately, and the private source repository's instructions win on any conflict.

## Public Release Boundaries

- Work starts only when the owner asks. Once asked, a README or icon edit goes straight to `main` with no second approval. Publish a release only when the owner asks for that release. Always ask before deleting or overwriting anything you are not sure can be recovered, spending money, or changing access or security settings. Never put credentials, tokens or secret access links in commits, release notes, release assets or any other file or message.
- Commit only public release material. Never commit source code, build scripts, internal documentation, credentials, tokens, endpoints, personal contact details, or anything describing the private repository's contents.
- Never name or link the private repository. The README says the source is private and stops there.
- Give each release exactly one asset named `Burn-<version>.zip` and plain release notes.
- Publish releases only through the controlled release script. Never manually create releases or tags, upload or replace assets, attach a second asset, or mark an older release latest. Release-note typo corrections are allowed.
- Never delete, rename, or replace a published `Burn-<version>.zip`; the updater requires that exact name. Ship rollbacks as a new, higher version.
- Limit hand edits to `README.md` and `icon.png`, accurate to the shipped app, and deliver them directly to `main`; this overrides the global branch and pull request sequence, because a repository this small has nothing worth branching for.
- The only other file is `CLAUDE.md`, holding exactly `@AGENTS.md` so Claude Code loads this file. Never add anything else to it or delete it.

## Delivery and Cleanup

- Complete authorized edits through their permitted delivery route, verify the intended result on remote `main`, and clean up only the task's delivered, inactive branches and temporary checkouts. A local commit or pending pull request is not completion; preserve explicit holds, repository protections and unrelated work. Record direct edits in their commit message and upstream task.
- Keep non-release mockups, handoffs and recovery files outside this public repository under the upstream artifact policy. Never publish private storage names, paths or links here. Published release assets remain here under the updater contract above.

## Issue Tracking

- GitHub Issues are disabled. Do not create a local task queue, worklog, or changelog here; anything reported about Burn is recorded upstream with the source.
