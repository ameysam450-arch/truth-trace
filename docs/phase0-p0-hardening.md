# TRUTH TRACE — Phase 0 / P0 hardening record

Date: 2026-12-08

## Scope

This branch is an isolated working branch. The `main` branch and deployed GitHub Pages site are unchanged.

## Safety baseline

- Backup branch: `backup/pre-phase0-2026-12-08`
- Working branch: `work/phase0-p0-hardening`
- Base commit: `187409dec240c93270114375c7aad1fe19f32681`

## Implemented in this branch

1. Added a 128 MiB guard before the current full-buffer Web Crypto SHA-256 operation. Files above the limit continue through other supported checks, but the hash is skipped with an explicit reason. This is a protective cap, not streaming hashing.
2. Added a 64 MiB guard before the fallback JPEG EXIF parser, which reads the complete file into memory.
3. Added an analysis-run token so a previous, slower analysis cannot render its report over a newer file selection.
4. Bumped the service-worker cache name from `truth-trace-v11` to `truth-trace-v12` on this branch only.

## Not yet implemented

- True incremental/streaming SHA-256. Web Crypto's `digest()` API used here requires the complete input buffer; do not describe the current implementation as chunked hashing.
- Worker-based image/video parsing.
- Complete object-URL lifecycle cleanup for all image/video success, failure, and cancellation paths.
- A robust cancellation mechanism for in-flight parsers; the run token prevents stale rendering but does not stop CPU or memory work already underway.
- Full format/container validation, automated tests, device testing, dependency pinning, and backend architecture.

## Validation performed

- JavaScript syntax parsing passed after the P0 edits.
- No live Safari-on-iPhone test or representative large-file test was performed by this branch operation.
- No deployment was performed.
