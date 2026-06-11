# Research: sources/perfetto/ui/src/base/gcs_uploader.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/gcs_uploader.ts`
- Purpose: content-addressed upload helper for Google Cloud Storage with dedupe, progress tracking, and abort support.
- Important symbols: `BUCKET_NAME`, MIME constants, `isValidGcsFileName`, `GcsUploader`, `hashFileStreaming`.
- Dependencies: `defer`, `Time`, `sha1`, `digestToHex`, browser `fetch`, `XMLHttpRequest`, `crypto.subtle`, `performance`.
- Integration role: likely used for trace/file sharing flows where uploads should be public and resumable-at-UI-level.
- Risks: `hashFileStreaming` is explicitly not true file SHA-1, only a chunk-digest-of-digests scheme. GCS existence check and upload are public network operations with little retry/error classification. `waitForCompletion` resolves on both success and error; caller must inspect `state`.
- Study notes: `uploadedUrl` is deterministic from bucket and filename; `onProgress` is invoked on progress, error, abort, and load end.
