# Research: sources/mold/src/mapfile.cc

Source group: `group-007380-f6ec1af6feeb`
Grouped report: `Docs/researches/groups/group-007380-f6ec1af6feeb_research.md`

## `sources/mold/src/mapfile.cc`
- Purpose: implements `--print-map` output generation, including section/member/symbol address reporting.
- Important symbols/configuration: `get_map` builds a concurrent `InputSection* -> vector<Symbol*>` index; `print_map` writes either to stdout or `ctx.arg.Map`.
- Dependencies: uses `Context`, `Chunk`, `OutputSection`, `InputSection`, `ObjectFile`, `Symbol` from `mold.h`; uses TBB `concurrent_hash_map`, `parallel_for_each`, `parallel_for`.
- Integration role: runs after final addresses are known and iterates `ctx.chunks` plus `OutputSection::members` to render map rows. Symbol lists are sorted stably by `Symbol::value` within each input section.
- Risks: output correctness depends on final `ctx.chunks`/member ordering; symbols with no input section are omitted from the per-section map. Parallel string-buffer construction is safe, but order is only preserved because buffers are indexed by member position and emitted sequentially afterward.
- Study notes: this file is a good read to understand the final in-memory/output-section model: `Chunk` is the top-level printable unit, and `OutputSection` owns many `InputSection` members with independent offsets.
