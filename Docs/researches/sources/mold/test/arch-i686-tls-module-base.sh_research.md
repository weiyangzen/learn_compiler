# Research: sources/mold/test/arch-i686-tls-module-base.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-i686-tls-module-base.sh`
i686 test for synthetic `_TLS_MODULE_BASE_` in TLSDESC code. Both executable and shared-object placements must allow fetching a static TLS variable defined in inline assembly plus another TLS variable from C. This covers the synthetic symbol path referenced from `passes.cc`.
