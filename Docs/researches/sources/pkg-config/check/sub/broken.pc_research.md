# Research: sources/pkg-config/check/sub/broken.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/sub/broken.pc`
Purpose: malformed `.pc` fixture; important fields intentionally repeat `Name:` twice. Dependencies: none; integration role is used to ensure parser errors are detected for duplicate/invalid fields. Risks/study notes: tiny but high-signal negative test.
