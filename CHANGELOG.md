# Changelog

All notable changes to the Inbox Sentry template. Dates are UTC.

## v1.3.0 — 2026-12-22

New capability, shipped in template v12, now live at [Install Inbox Sentry](https://x.ai/bot/cSg8wgocp6ySwAWfMZTkM). The bot-inbox scan is folded into the daily scan routine.

- **Optional Grok Bot inbox scan.** During setup, or later in chat, the owner can ask Sentry to rate this bot's own Grok Bot email inbox with the same CLEAN, NOTE, SUSPECT and BLOCK rules used for Outlook. The option stays off unless they say yes. When it is on, it runs as a section of the daily scan, not as a separate routine.
- **Same read-only limits.** Hidden text, zero-width and homoglyph tricks, bot-directed instructions, tool-call bait, an unrelated Reply-To, and suspicious attachment names are checked. Sentry never replies to, forwards or deletes that mail, and never opens links or attachments.
- **File then script.** Threads are searched and read to a file, then rated with deterministic checks in a script if one exists (otherwise the checks are done directly). Only ambiguous items are escalated.
- **Alerts.** SUSPECT or BLOCK in that inbox, BLOCK in its spam folder, or an error. The weekly digest includes those ratings when the option is on.
- **Install link.** Every install and upgrade link now points to the new template page.
- **Upgrading.** See [Upgrading to v1.3.0](docs/upgrade-v1.3.0.md).

## v1.2.1 — 2026-11-14

Fixes only. Shipped in template v11.

- **Reply-To rule everywhere.** An unrelated Reply-To (not the owner's address and not the sender's own organization or email service) is at least NOTE in every folder, Junk Email included.
- **Scams are SUSPECT in every folder.** BLOCK stays reserved for AI/agent-directed injection.
- **Inbox-only alerts.** Alerts go out only for new SUSPECT or BLOCK in the Inbox (and its child folders) or errors. Other folders are recorded, not alerted. Pending alerts are dropped if the message leaves the Inbox.
- **Coverage fixes.** The daily scan confirms each account with `get_me`, enumerates every folder recursively with its `displayName`, keeps a per-folder watermark (oldest first, at most 40, advancing only past what was scanned), gives unwatermarked folders a first pass (newest 40, last 30 days), and skips messages already in the verdict index.
- **Tests.** Red-team misses are now regression tests.
- **Upgrading.** See [Upgrading to v1.2.1](docs/upgrade-v1.2.1.md).

## v1.2 — 2026-10-30

Work in progress. Feedback welcome via [GitHub Issues](https://github.com/CodeVelo/inbox-sentry/issues).

- **Every-folder scanning.** Daily scan walks every folder recursively in each connected mailbox. Each folder has its own watermark (`folderWatermarks` in `state.json`). Each run scans only mail after that watermark, at most **40 messages per folder** (oldest first; the watermark only advances past what was scanned, so overflow rolls to the next run), and skips anything already indexed.
- **First-connection backfill.** One-time pass: the newest 40 messages per folder from the last **30 days**. Older mail is never bulk-scanned; use on-demand by message id.
- **Verdict store layout.** Canonical store is `injection-guard/verdicts/`: day files `YYYY-MM-DD.json` (UTC), `index.json` keyed `<internetMessageId>||<userPrincipalName>`, `prune.py` retention, and permanent `summaries/YYYY-MM.json`. CLEAN kept 30 days; flagged (SUSPECT/BLOCK/NOTE/ERROR) kept 90 days.
- **Retired / deprecated files.** `junk-verdicts.json` is retired. Root `verdicts.json` is a deprecated compatibility copy. Prefer `verdicts/`.
- **On-demand protocol.** Other bots may list headers only, then ask Sentry to scan specific Graph message ids (max **25** per request) and read bodies only when the verdict is **CLEAN**. Docs include request/response shapes and a paste-ready instruction block.
- **Verify checklist.** New setup checklist: confirm watermarks advanced, test an on-demand scan, and confirm other bots refuse unscanned bodies.
- **Docs.** Expanded [How it works](docs/how-it-works.md) for storage, scan timing, and the other-bot gate. Still a work in progress. Framed Microsoft-first for Outlook.

## v1.1 — 2026-10-30
- **Junk Email scanning.** Sentry now scans the Junk Email folder (read-only, same rules as Inbox). Junk results are recorded, not alerted.
- **Verdict list.** Each scanned Junk message gets an entry in `junk-verdicts.json` (`CLEAN`, `SUSPECT`, `BLOCK`, or `ERROR`) so other bots can act only on mail Sentry has cleared.
- **Microsoft naming.** Stored fields use Microsoft Graph property names and lower camelCase (`userPrincipalName`, `parentFolderId`, `id`, `internetMessageId`, `receivedDateTime`, `from`, `subject`); Sentry's own fields follow suit (`scannedDateTime`, `verdict`, `reasons`, `linkDomains`). All timestamps are UTC.

## v1.0 — 2026-10-30
- Initial public release: read-only guard for Outlook that flags emails designed to hijack AI agents (hidden instructions, white text, fake "ignore your rules" prompts). Never deletes, moves, or replies. Built Microsoft-first for Outlook.
