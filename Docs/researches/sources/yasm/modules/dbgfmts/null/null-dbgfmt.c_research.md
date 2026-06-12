# Research: sources/yasm/modules/dbgfmts/null/null-dbgfmt.c

## Purpose
This file implements the `null` debug format, a no-op debug backend that creates no debug sections or records.

## Important APIs/Data Structures
The module exports `yasm_null_LTX_dbgfmt`, a `yasm_dbgfmt_module` with keyword `null`. It allocates a `yasm_dbgfmt_base` in `null_dbgfmt_create`, frees it in `null_dbgfmt_destroy`, and provides an empty `null_dbgfmt_generate`.

## Control Flow
Module creation allocates the base object and stores the module pointer. Destruction frees the object. Generation receives the object, line map, and warning collector but intentionally performs no work.

## Dependencies
The implementation depends on `util.h`, `libyasm.h`, `yasm_xmalloc`, `yasm_xfree`, and Yasm's debug-format module ABI.

## Integration Points
Object formats can list `null` as an allowed or default debug format. The bin object format in this subset uses `null` as its only valid debug format.

## Risks
Because `generate` is intentionally empty, accidental addition of side effects would change object output. Conversely, failure to register this module breaks formats that default to `null` debugging.

## Test/Build Signals
Build success confirms the module ABI matches. Runtime signals are that `-g null` or default no-debug configurations assemble without creating debug data.
