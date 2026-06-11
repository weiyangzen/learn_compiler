# Research: sources/systemtap/macros.systemtap.in

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/macros.systemtap.in`
Purpose: RPM macro template for installed systemtap data locations. Important symbols: `%_systemtap_tapsetdir`, `%_systemtap_datadir`, both substituted from `@pkgdatadir@`. Dependencies: RPM macro processing and configure substitution. Integration role: exposes canonical install paths to downstream RPM packaging of tapsets. Risks/study notes: packaging-sensitive; wrong `pkgdatadir` propagates to all consumers expecting tapset discovery under RPM macros.
