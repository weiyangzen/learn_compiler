# Research: sources/sysprof/src/sysprof/sysprof-network-section.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-network-section.c`
Purpose: network section that pairs RX/TX counters and exposes them as a list model for charts/tables. Important symbols: `sysprof_network_section_session_set()` scans document counters for category `"Network"` and names prefixed `"RX "`, rewrites first char to build matching `"TX "` name, then stores `SysprofPair{rx,tx}` in `pairs`; readable `pairs` property backs the template. Dependencies: section/session/document counters, `SysprofPair`, duplex/chart layers. Integration role: data-preparation layer for network visualizations. Risks/study notes: pairing relies on exact naming convention and a brittle `alt_name[0] = 'T'` transform.
