# Research: sources/perfetto/src/traceconv/deobfuscate_profile.h

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/traceconv/deobfuscate_profile.h`
- Purpose: declares `DeobfuscateProfile(std::istream*, std::ostream*)`.
- Integration role: small API surface for the traceconv command implementation.
- Study notes/risk: namespace is `trace_to_text`, which is broader than this deobfuscation-specific function and may reflect legacy organization.
