# Research: sources/valgrind/coregrind/m_debuginfo/priv_storage.h

## Purpose

`priv_storage.h` defines Valgrind's private, format-neutral debuginfo storage model. It stores symbols, source locations, inlined-call records, subprogram references, CFI/unwind summaries, PDB FPO data, strings, filename-directory pairs, variable scopes, type entries, guarded expressions, object mappings, and the top-level `DebugInfo` state.

## Important APIs/data structures

- `DiSym` stores one symbol's actual VMAs, primary and secondary names, size, text/IFunc/global flags.
- `FnDn` stores a filename and optional dirname in a deduplicated pool.
- `DiLoc` packs address, byte size, and line number for one source-location range.
- `DiInlLoc` stores inline-code address ranges, inlined subprogram/name references, caller file/line, and nesting level.
- `DiSubprogram` stores cooked DIE indexes and subprogram name/reference metadata.
- `DiCfSI_m` is architecture-specific CFI machine state; `DiCfSI` stores base, length, and index into the deduplicated machine-state pool.
- `CfiExpr`, `CfiExprTag`, `CfiUnop`, `CfiBinop`, and `CfiReg` represent portable expressions for computed CFA/register locations.
- `FPO_DATA` models MSVC PDB frame-pointer-omission unwind records.
- `DiAddrRange` and `DiVariable` store variable scope ranges and variable metadata.
- `DebugInfoMapping` and `_DebugInfoFSM` track file mappings and decide when an object is ready for debuginfo loading.
- `_DebugInfo` is the top-level object containing lifecycle state, mapping state, section addresses/biases, all parsed tables, dedup pools, variable/type/expression arrays, and lookup caches.
- Add APIs include `ML_(addSym)`, `ML_(addFnDn)`, `ML_(addLineInfo)`, `ML_(addInlInfo)`, `ML_(addSubprogram)`, `ML_(addDiCfSI)`, `ML_(addStr)`, `ML_(addStrFromCursor)`, and `ML_(addVar)`.
- Finalization/search APIs include `ML_(canonicaliseTables)`, `ML_(canonicaliseCFI)`, `ML_(finish_CFSI_arrays)`, `ML_(search_one_symtab)`, `ML_(search_one_loctab)`, `ML_(search_one_cfitab)`, `ML_(search_one_fpotab)`, and `ML_(find_rx_mapping)`.

## Control flow

Format readers fill a `DebugInfo` by calling add functions while parsing object/debug sections. Strings and filename-directory pairs are deduplicated into pools; symbols, line rows, inline rows, variables, CFI rows, and type metadata are accumulated in growable arrays or xarrays. Once reading completes, `ML_(canonicaliseTables)` sorts, compacts, fills derived CFI arrays, and enforces lookup invariants. Public debuginfo queries then binary-search the canonical tables and use mapping caches to speed common address-range checks.

The mapping FSM starts before debuginfo is loaded. It records RX, RW, and RO mappings for a file and reaches an accept state when enough mappings are observed. After loading, `have_dinfo` gates access to all table fields. Epoch fields distinguish allocated, active, and archived `DebugInfo` records.

## Dependencies

This header includes `pub_core_basics.h`, `pub_core_xarray.h`, `pub_core_deduppoolalloc.h`, `priv_d3basics.h`, and `priv_image.h`. It refers to public debuginfo types/macros such as `SymAVMAs`, `DiEpoch`, and `DebugInfo`. It also depends on architecture macros to define the correct `DiCfSI_m` shape.

## Integration points

All listed readers write into this model. `readdwarf.c` uses `ML_(addLineInfo)` for DWARF line rows and `ML_(addDiCfSI)` for summarized call-frame records. `priv_readdwarf3.h`'s reader populates `varinfo`, `admin_tyents`, and `admin_gexprs`. ELF, Mach-O, PDB, and EXIDX readers populate sections, symbols, FPO, and CFI. Public lookup APIs outside this file consume the canonicalized tables for symbolication, source lookup, variable lookup, and stack unwinding.

## Risks

- Dense packing of line numbers and location sizes has explicit maxima; overflow handling must preserve correctness for large generated files or large instruction ranges.
- CFI invariants require non-overlapping ranges across active `DebugInfo` objects; violations can make stack-unwind caches unsound.
- The `cfsi_m_ix` and `loctab_fndn_ix` arrays use variable-width integer storage hidden behind `void*`, which is memory-efficient but easy to misuse.
- Section bias fields distinguish primary and separate debug objects; wrong bias choice causes incorrect addresses.
- `_DebugInfo` is large and stateful. Accessing fields below `have_dinfo` before loading is invalid.
- Architecture-specific `DiCfSI_m` layouts require coordinated updates in readers, summarizers, printers, and unwind consumers.

## Test/build signals

Signals include successful canonicalization after each reader, binary-search lookup correctness for symbols/locations/CFI/FPO, CFI invariant checks, leak-free `DebugInfo` deletion, and stack traces across all supported architectures. Stress tests should include very large symbol/line tables, many duplicate CFI machine states, multiple RX mappings, separate debuginfo objects, inlined functions, and variable/type lookup.
