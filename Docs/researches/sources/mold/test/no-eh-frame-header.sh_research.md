# Research: sources/mold/test/no-eh-frame-header.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-eh-frame-header.sh`
Purpose: checks `--no-eh-frame-hdr` suppresses `.eh_frame_hdr`. Important symbols/config: executable linked with `--thread-count=1 -O0`; `readelf -WS` must not show the header and program runs. Dependencies/integration: unwind header generation toggle. Risks/study notes: single-threaded link may improve determinism for this metadata check.
