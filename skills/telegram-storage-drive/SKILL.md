---
name: telegram-storage-drive
description: Design a personal cloud-drive app backed by the user's own Telegram account — chunking large files under platform limits, checksums and resume, metadata index design, encryption considerations, and respecting Telegram's terms. Use when building or reviewing Telegram-backed file storage.
---

# Telegram Storage Drive

## When to use

- Building a drive-like app where files live in the user's own Telegram
  account (for example a private channel or Saved Messages) instead of a
  rented storage backend.
- Files can exceed the platform's per-file size limit and must be split
  and reassembled reliably.
- The product must feel like a drive — folders, search, previews, share
  links — while the backend is a messaging platform.

## Ground truths

- **It is the user's account, not your infrastructure.** Storage limits,
  rate limits and availability are whatever Telegram's terms and
  infrastructure allow today. Never market it as "unlimited forever";
  state plainly that platform limits and terms apply.
- **Telegram is not a filesystem.** There are no folders, renames or
  random-access reads. Your app must own the entire metadata layer and
  treat messages as immutable blobs.
- **Account safety is product safety.** Aggressive automation, spam-like
  behaviour or ToS violations can restrict the user's account — taking
  their files with it. Design within the rules, at human-plausible
  rates.

## Workflow

### 1. Model files as chunks plus a manifest

- Split files larger than a safe chunk size (comfortably under the
  platform's per-file limit for the account type) into numbered parts.
- For each file store a manifest: original name, size, MIME type, chunk
  count, per-chunk message IDs, per-chunk checksums, and a whole-file
  checksum. The manifest is the file; lose it and the chunks are noise.
- Name chunks so they are recognisable and ordered even outside the app
  (file ID + part index), in case a user ever needs manual recovery.

### 2. Upload with resume and verification

- Upload chunks sequentially or with modest parallelism; respect rate
  limits with backoff instead of hammering. A restricted account helps
  no one.
- Persist upload progress locally after each confirmed chunk so an app
  kill, network drop or phone restart resumes instead of restarting a
  multi-gigabyte upload from zero.
- Verify each chunk's checksum on the way back during testing, and
  verify the whole file after reassembly. Silent corruption discovered
  months later is the worst failure mode a drive can have.
- Handle the partial-failure states explicitly: some chunks uploaded,
  manifest not yet written, duplicate chunks from a retried upload.
  Decide which state wins and clean up orphans deliberately.

### 3. Design the metadata index as the real database

- Keep a local index (folders, names, tags, trash state, versions,
  share settings) synced with a compact index file stored in the
  account itself, so a new device can rebuild the drive view.
- Version the index format from day one; you will change it, and old
  installs must not corrupt new data.
- Deletes are two-phase: trash in the index first, message deletion
  later (or never, if the user prefers recoverability). Make the
  behaviour explicit in the UI.
- Search and listing must work from the index alone, offline, without
  scanning message history.

### 4. Download and preview pragmatically

- Stream or progressively reassemble where possible; for large files,
  download chunks in order with the same resume discipline as upload.
- Generate thumbnails/previews at upload time and store them as small
  separate blobs; fetching a full video to show a grid thumbnail is
  wasteful and slow.
- Cache recently used files locally with a clear size cap and eviction
  policy, especially on low-storage phones.

### 5. Security and encryption decisions

- Decide and document the model: files stored as-is in the user's
  account (Telegram can technically access them; anyone with account
  access sees everything) versus client-side encryption before upload
  (private, but lost keys mean lost files, and previews/search get
  harder).
- If encrypting: encrypt chunks and manifest, derive keys from a user
  passphrase with a modern KDF, and design recovery honestly — there is
  no support desk that can reset it.
- Share links, if offered, need expiry and optional password, and must
  not expose the user's account identity or other files. A link that
  leaks the whole drive is a breach, not a feature.
- Never ask users to hand over login codes to a server you control.
  Authentication happens through Telegram's own flows on the user's
  device; session material stays on-device, encrypted at rest.

### 6. Respect the platform

- Follow Telegram's terms and API rules; use official client libraries
  and documented limits. Do not build features whose purpose is evading
  limits, bans or paid tiers.
- Rate-limit your own app below platform thresholds, batch metadata
  operations, and back off on flood-wait errors instead of retrying
  aggressively.
- Tell users the truth in the UI: storage is their Telegram account,
  subject to Telegram's limits and terms, and they should keep another
  copy of anything irreplaceable.

## Guardrails

- No "unlimited storage forever" claims, in marketing or in-app.
- No credential or session-code collection on your servers.
- No silent chunk loss: every file state (uploading, partial, complete,
  corrupted) is visible and recoverable where possible.
- Do not delete the user's messages outside the app's own managed space.

## Output checklist

- [ ] Chunking with manifest: per-chunk and whole-file checksums, ordered
      part naming, safe chunk size under platform limits.
- [ ] Upload/download resume after kill/network loss; progress persisted
      per chunk.
- [ ] Metadata index drives folders/search/trash offline; index backed
      up into the account and format-versioned.
- [ ] Reassembly verified by checksum; partial/corrupt states surfaced,
      not hidden.
- [ ] Encryption model chosen and documented, including key-loss
      consequences; share links expire and can be password-protected.
- [ ] Auth via Telegram's own flows, session on-device only; rate limits
      respected with backoff.
- [ ] UI states plainly that storage is the user's Telegram account under
      Telegram's limits and terms.
