# Research: sources/perfetto/tools/repackage_llvm_demangler.sh

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/repackage_llvm_demangler.sh`
- Purpose: creates a reproducible tarball containing only LLVM demangler sources/headers from a chosen `llvm-project` gitiles ref.
- Important symbols/config: downloads `llvm/lib/Demangle` and `llvm/include/llvm/Demangle` archives separately, repacks with fixed `--sort`, owner/group, and `--mtime='UTC 2019-01-01'`, then prints `sha256`.
- Dependencies/integration: maintainer-only helper for updating vendored demangler artifacts referenced by dependency-install tooling.
- Risks/study notes: network-dependent and trust-on-ref; leaves temporary directory behind unless the OS cleans it; no validation beyond tar extraction and hashing.
