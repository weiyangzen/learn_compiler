# Research: sources/yasm/libyasm/parser.h

## Purpose

`parser.h` declares the module interface for Yasm parser front ends.

## Important APIs/Data Structures

`yasm_parser_module` contains parser description, keyword, valid preprocessors, default preprocessor keyword, parser-specific standard macros, and the `do_parse()` callback.

## Control Flow

The assembler selects a parser module by keyword, selects a compatible preprocessor, constructs an object and linemap, then calls `do_parse()` to populate the object while reporting errors and optionally saving source input.

## Dependencies

The callback references `yasm_object`, `yasm_preproc`, `yasm_linemap`, `yasm_errwarns`, and `yasm_stdmac` types from libyasm.

## Integration Points

Parser modules connect text syntax to object/section/symbol/bytecode creation. The preprocessor keyword lists constrain valid parser/preprocessor combinations.

## Risks

The interface trusts parsers to propagate errors into `errwarns`, maintain linemap state, and honor `save_input`. A parser that omits raw preprocessor support may remove the documented no-preprocessing path.

## Test and Build Signals

Signals include parser modules compiling against this struct, valid module lookup, accepted source files producing expected bytecode, and diagnostics being associated with correct virtual lines.
