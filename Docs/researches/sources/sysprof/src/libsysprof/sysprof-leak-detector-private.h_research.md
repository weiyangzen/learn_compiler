# Research: sources/sysprof/src/libsysprof/sysprof-leak-detector-private.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-leak-detector-private.h`
- Purpose: private declaration for leak-detection over allocation frames.
- Key symbols: `sysprof_leak_detector_detect(SysprofDocument*, EggBitset*)`.
- Dependencies/integration: consumes a document plus a chosen allocation subset and returns another `EggBitset`.
- Risks/study notes: intentionally private; leak policy is implementation-defined and based on allocation/free matching only.
