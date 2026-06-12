# Research: sources/valgrind/coregrind/m_debuginfo/storage.c

## Purpose

`storage.c` is the format-neutral storage and query layer for Valgrind debuginfo. Readers for PDB, ELF, DWARF, stabs, and related formats append symbols, source locations, inline-call records, CFI summaries, subprograms, variables, and strings into `DebugInfo`; this file deduplicates, canonicalizes, compacts, and searches those tables.

## Important APIs and Data Structures

- Diagnostic and printing APIs include `ML_(symerr)()`, `ML_(ppSym)()`, `ML_(ppDiCfSI)()`, and `ML_(ppCfiExpr)()`.
- String and filename storage APIs are `ML_(addStr)()`, `ML_(addStrFromCursor)()`, `ML_(addFnDn)()`, `ML_(fndn_ix2filename)()`, and `ML_(fndn_ix2dirname)()`. They use Valgrind's deduplicating pool allocator.
- Symbol and line APIs include `ML_(addSym)()`, `ML_(addLineInfo)()`, `ML_(fndn_ix)()`, and internal `addLoc()`.
- Inline and subprogram APIs include `ML_(addInlInfo)()`, `ML_(addSubprogram)()`, and internal `addInl()`.
- CFI APIs include `ML_(addDiCfSI)()`, `ML_(get_cfsi_m)()`, `ML_(canonicaliseCFI)()`, `ML_(finish_CFSI_arrays)()`, and constructors for `CfiExpr` variants such as `ML_(CfiExpr_Const)()` and `ML_(CfiExpr_Binop)()`.
- Variable APIs include `ML_(addVar)()` and the address-range splitting helper `add_var_to_arange()`.
- Canonicalization and query APIs include `ML_(canonicaliseTables)()`, `ML_(search_one_symtab)()`, `ML_(search_one_loctab)()`, `ML_(search_one_cfitab)()`, and `ML_(search_one_fpotab)()`.
- Core data structures manipulated here include `DebugInfo`, `DiSym`, `DiLoc`, `FnDn`, `DiInlLoc`, `DiSubprogram`, `DiCfSI`, `DiCfSI_m`, `CfiExpr`, `DiVariable`, and `DiAddrRange`.

## Control Flow

Readers add raw records first. `ML_(addStr)()` lazily creates `di->strpool`, copies strings including their terminator, and deduplicates equal strings. `ML_(addFnDn)()` interns filename/dirname pairs into `di->fndnpool`. `ML_(addSym)()`, `addLoc()`, `addInl()`, and `ML_(addSubprogram)()` grow arrays geometrically and append copied records.

`ML_(addLineInfo)()` validates address order, range size, executable mapping coverage, and line-number limits before appending a `DiLoc`. Adjacent entries for the same line are merged in `addLoc()` when possible. Filename indexes are stored in a parallel `loctab_fndn_ix` array whose element width grows from 1 to 2 to 4 bytes as needed.

`ML_(addDiCfSI)()` validates CFI ranges, rejects ranges outside executable mappings or spanning different mappings, clips partially overlapping ranges to the mapping, stores the range in `cfsi_rd`, and deduplicates the `DiCfSI_m` payload in `cfsi_m_pool`.

`ML_(addVar)()` validates type information, text range, and object size, then stores variables in a per-lexical-level `OSet` of `DiAddrRange` nodes. `add_var_to_arange()` splits existing ranges so variable lifetime ranges align exactly with range boundaries while preserving full address-space coverage without holes.

After all readers finish, `ML_(canonicaliseTables)()` runs the canonicalizers. Symbols are sorted, duplicate identical ranges are merged, mixed text/data duplicates prefer text, overlapping ranges are truncated, and primary names are chosen from aliases. Line entries are sorted with their parallel filename indexes, overlapping ranges are truncated, zero-size entries are removed, and storage is shrunk. Inline records are sorted but may overlap. CFI records are sorted, overlaps are truncated, zero-length records are dropped, and min/max summary addresses are updated. Variable scopes are checked for coverage invariants.

`ML_(finish_CFSI_arrays)()` converts sorted `cfsi_rd` ranges into compact `cfsi_base` plus `cfsi_m_ix` arrays. Adjacent ranges with identical CFI payloads are merged implicitly, and holes are represented by zero payload indexes. Search functions then use binary search over canonical tables.

## Dependencies

The file depends on Valgrind core basics, options, debuginfo, debug logging, assertions, libc helpers, printing, xarrays, ordered sets, and deduplicating pool allocation. Private dependencies are `priv_misc.h`, `priv_image.h`, `priv_d3basics.h`, `priv_tytypes.h`, and `priv_storage.h`. It calls mapping helpers such as `ML_(find_rx_mapping)()`, type helpers such as `ML_(TyEnts__index_by_cuOff)()`, `ML_(TyEnt__is_type)()`, `ML_(sizeOfType)()`, and expression printing/evaluation helpers through data structures defined elsewhere.

## Integration Points

All debug readers feed this storage layer. PDB loading calls `ML_(addSym)()`, `ML_(addLineInfo)()`, and `ML_(canonicaliseTables)()`. DWARF paths can also call `ML_(addVar)()`, CFI expression constructors, `ML_(addDiCfSI)()`, and type helpers. Query users rely on `ML_(search_one_symtab)()`, `ML_(search_one_loctab)()`, `ML_(search_one_cfitab)()`, and `ML_(search_one_fpotab)()` after canonicalization has established sorted, non-overlapping ranges. Deferred debuginfo loading is integrated via `VG_(di_load_di)(di)` in search paths and the `di->deferred` checks in canonicalization/finalization.

## Risks

- Many invariants are enforced with `vg_assert`; malformed reader input that bypasses earlier filtering can abort instead of degrading gracefully.
- Canonicalization mutates ranges by truncating overlaps. This enables binary search but can discard ambiguous debug information and affect stack traces or line mapping.
- Symbol name preference is an intentional heuristic and can choose misleading aliases for equal-address symbols.
- The variable range splitter is correctness-sensitive: it assumes the `OSet` initially covers the entire address space exactly once and carefully preserves no-hole/no-overlap invariants.
- `ML_(addLineInfo)()` and `ML_(addDiCfSI)()` require `di->fsm.have_rx_map`; readers must populate mappings first.
- Compact index arrays for filename and CFI payload indexes require correct width upgrades and post-canonicalization layout. A missed width transition would corrupt lookups.
- Some warnings are rate-limited or verbosity-gated, so problematic debug input can be silently ignored under normal settings.

## Test and Build Signals

Build signals include clean compilation for all architecture-specific CFI print sections and no assertion failures around enum cases. Runtime signals include stable canonicalization statistics, no zero-sized entries after canonicalization, sorted non-overlapping symbol/line/CFI tables, valid variable scope coverage, and correct lookup results for addresses at range starts, ends, holes, and outside all ranges. Focused tests should exercise duplicate symbols, overlapping symbol ranges, line range truncation, filename-index width growth past 255 and 65535, CFI clipping against executable mappings, CFI hole insertion, deferred `DebugInfo` loading, variable lifetime splitting, and FPO binary search.
