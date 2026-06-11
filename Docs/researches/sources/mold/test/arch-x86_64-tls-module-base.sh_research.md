# Research: sources/mold/test/arch-x86_64-tls-module-base.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-tls-module-base.sh`
x86-64 test for synthetic `_TLS_MODULE_BASE_` through TLSDESC. Both executable and shared-library forms must allow fetching a TLS variable located in assembly-defined `.tdata`, matching the synthetic symbol machinery in `passes.cc`.
