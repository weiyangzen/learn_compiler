# Research: sources/lttng-ust/m4/ax_compare_version.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_compare_version.m4`
Purpose: generic version-string comparator for configure logic. It canonicalizes versions by zero-padding numeric components, supports `eq/ne/le/ge/lt/gt` plus bounded `eqN/neN`, and sets shell variable `ax_compare_version` while optionally executing actions. Integration role is portable version gating without relying on shell-specific numeric parsing. Risks: implementation is shell/sed/sort heavy, so correctness depends on canonicalization assumptions and locale-stable sort behavior.
