# Subset B Research Plan

- Scope: only the Included Source Trees from `Docs/research_subset_b.md`.
- Exclusions: duplicated `glibc/qemu`; `sources/llvm-project/llvm`; `sources/llvm-project/clang`; docs/build/cache/vendor outputs.
- Worker model: `gpt-5.5` via `codex exec`.
- Worker reasoning effort: `high`.
- Worker service tier: `default`.
- Worker concurrency target: `25` lanes.
- Worker output state: workers create source-tree-aligned per-file reports; guard marks detected worker output as `[_]` without requiring self-test evidence.
- Master finish: deterministic master reconciler validates all `[_]`, merges chunk reports, writes indexes/folder reports, promotes to `[x]`, then removes this cron.

- Source files in manifest: 313461
- Group work items: 7521
- Chunk work items: 3543
- Generated: 2026-06-11T08:58:58
