# Research: sources/perfetto/src/traced/probes/android_aflags/android_aflags_data_source.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_aflags/android_aflags_data_source.cc`
- Purpose: Android-only probe that runs `/system/bin/aflags list --format proto`, asynchronously captures its base64 output, decodes it, and writes it into `AndroidAflags` trace packets.
- Important symbols/config: `poll_ms` config with 1s minimum, `Tick`, `OnAflagsOutput`, `FinalizeAflagsCapture`, `EmitErrorPacket`, deferred flush callback queue, and destructor cleanup that kills lingering subprocesses and schedules a delayed `Wait()`.
- Risk/study notes: correctness depends on pipe/process lifetime and deferred flush handling; error paths intentionally emit trace packets instead of silently dropping failures.
