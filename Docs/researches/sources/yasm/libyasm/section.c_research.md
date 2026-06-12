# Research: sources/yasm/libyasm/section.c

## Purpose

`section.c` manages Yasm objects, sections, built-in object directives, relocations, bytecode lists, and the Robertson-style span optimizer that decides final bytecode sizes and offsets.

## Important APIs/Data Structures

The file defines `struct yasm_section` with parent object, name, associated data, alignment, flags, bytecode queue, relocation queue, and relocation destructor. Built-in directive handlers cover extern/global/private extern/common/section. Optimizer internals include `yasm_span`, `yasm_span_term`, `yasm_offset_setter`, and `optimize_data` with interval tree and QA/QB queues.

## Control Flow

`yasm_object_create()` initializes filenames, prefix/suffix, symbol table, directive HAMT, object/debug formats, default section, and directive registration. Sections are looked up or created by name with an initial empty bytecode. Finalization walks bytecodes and calls `yasm_bc_finalize()`. Optimization first assigns bytecode indexes and minimum offsets, creates spans, pre-expands known-long spans, recalculates offsets, builds an interval tree for active spans, checks cycles, processes queued expansions, propagates offset changes through dependent spans and offset setters, then performs a final offset pass.

## Dependencies

The file depends on utility allocation, `libyasm-stdint.h`, `coretype.h`, `hamt.h`, `valparam.h`, `assocdat.h`, `linemap.h`, `errwarn.h`, `intnum.h`, `expr.h`, `value.h`, `symrec.h`, `bytecode.h`, `arch.h`, `section.h`, `dbgfmt.h`, `objfmt.h`, and `inttree.h`.

## Integration Points

It is central glue between parser directives, symbol records, object formats, debug formats, architecture callbacks, bytecode callbacks, and optimizer span expansion. `inttree.c` is used to find spans affected by bytecode index changes.

## Risks

Ownership is broad: object destruction must tear down formats, sections, bytecodes, relocations, directives, symbols, and arch state in the right order. Relocations in a section must all use the same non-NULL destroy function. The optimizer is sensitive to circular dependencies, offset setters, TIMES expressions, and threshold handling; small changes can create incorrect jump sizes or nonterminating expansion behavior.

## Test and Build Signals

The listed `jmpsize1`, `opt-align*`, and `opt-circular*-err` assembly fixtures are direct optimizer signals. Symbol/directive fixtures such as `externdef.asm`, `duplabel-err.asm`, and `data-rawvalue.asm` also exercise object/section integration. Build success of object-format modules is required because this file dispatches through their callbacks.
