# Research: sources/yasm/libyasm/section.h

## Purpose

`section.h` declares the object, section, bytecode-list, relocation, directive, and optimization-facing APIs for libyasm.

## Important APIs/Data Structures

`struct yasm_object` owns filenames, symbol table, arch, object/debug formats, current section, section list, directive HAMT, and global symbol prefix/suffix. `struct yasm_reloc` stores a section-relative address and symbol. Public calls create/destroy/finalize/print/optimize objects, manage sections, add associated data and relocations, traverse bytecodes/sections, and access section metadata.

## Control Flow

Parsers create an object, switch or create sections, append bytecodes, declare directives and symbols, finalize after parsing, optimize for final offsets, and pass the object to output/debug/listing modules.

## Dependencies

The header references many libyasm opaque types: `yasm_symtab`, `yasm_arch`, `yasm_objfmt`, `yasm_dbgfmt`, `yasm_section`, `yasm_bytecode`, `yasm_intnum`, `yasm_symrec`, `yasm_valparamhead`, `yasm_assoc_data_callback`, and `yasm_errwarns`.

## Integration Points

This is the main shared contract used by parsers, object formats, debug formats, architecture back ends, bytecode implementations, and symbol handling.

## Risks

`yasm_object` is not opaque in this header, so consumers can depend on layout or mutate fields directly. Relocation ownership is split: the section destroys `addr`, while the caller-provided destructor handles the rest. Bytecode append discards empty bytecodes, so callers must not reuse pointers after append.

## Test and Build Signals

Signals include all parser/object-format builds, assembly fixtures that create sections and relocations, optimizer tests passing, and object destruction without leaks after parse errors.
