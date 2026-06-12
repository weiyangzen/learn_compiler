# Research: sources/valgrind/perf/tinycc.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0453cc82efa1_0001: lines 1-7563
- chunk_e016acfc61c3_0002: lines 7564-15966
- chunk_113571e81430_0003: lines 15967-21826

## Synthesized Findings

### chunk_0453cc82efa1_0001 lines 1-7563

# Chunk Research: chunk_0453cc82efa1_0001

Source path: `sources/valgrind/perf/tinycc.c`  
Line range: 1-7563

## Scope Summary

This chunk is the front of an inlined TinyCC 0.9.23 translation unit. It combines configuration, libc/platform includes, ELF/STABS definitions, the public `libtcc` API declarations, core compiler data structures, token tables, forward declarations, the i386 backend implementation, dynamic-symbol stubs, memory/string utilities, section/symbol allocation, diagnostics, token/string helpers, symbol-stack helpers, and the first part of the input I/O layer.

The chunk ends at line 7563 on the opening comment for the next character-fetch helper. The last complete function in range is `tcc_peekc_slow`.

## APIs And Entry Points

- Public `libtcc` declarations are introduced before the implementation: `tcc_new`, `tcc_delete`, `tcc_enable_debug`, `tcc_set_error_func`, `tcc_set_warning`, include/library path APIs, symbol define/undefine APIs, `tcc_add_file`, `tcc_compile_string`, output/link/run/relocation APIs, and `tcc_get_symbol`.
- Core i386 backend functions defined in this chunk include `g`, `o`, `gen_le32`, `gsym_addr`, `gsym`, `load`, `store`, `gfunc_call`, `gfunc_prolog`, `gfunc_epilog`, `gjmp`, `gjmp_addr`, `gtst`, `gen_opi`, `gen_opf`, `gen_cvt_itof`, `gen_cvt_ftoi`, `gen_cvt_ftof`, `ggoto`, and, under bounds checking, `gen_bounded_ptr_add` / `gen_bounded_ptr_deref`.
- Section and ELF-facing helpers include `new_section`, `find_section`, `section_realloc`, `section_ptr_add`, `put_extern_sym2`, `put_extern_sym`, and `greloc`.
- Diagnostics and parser-facing helpers include `error1`, `error_noabort`, `error`, `expect`, `warning`, `skip`, and `test_lvalue`.
- Token and symbol helpers include `tok_alloc_new`, `tok_alloc`, `get_tok_str`, `sym_push2`, `sym_find2`, `struct_find`, `sym_find`, `sym_push`, `global_identifier_push`, and `sym_pop`.
- I/O helpers started here are `tcc_open`, `tcc_close`, and `tcc_peekc_slow`.
- Platform dynamic resolution is stubbed or specialized: static builds define dummy `dlopen`, `dlerror`, a small `tcc_syms` table, and `resolve_sym`; non-Windows non-static builds include `<dlfcn.h>` but `resolve_sym` asserts instead of calling `dlsym`.

## Data Structures And State

- The inlined ELF/STABS region defines ELF32/ELF64 headers, sections, symbols, relocations, program headers, dynamic tags, version records, auxiliary vectors, notes, and architecture relocation constants used later by object output and relocation code.
- `TokenSym`, `CString`, `CType`, `CValue`, `SValue`, `Sym`, `Section`, `DLLReference`, `AttributeDef`, `BufferedFile`, `ParseState`, `TokenString`, and `CachedInclude` form the local compiler model.
- `struct TCCState` centralizes output mode, include/ifdef stacks, include caches, library paths, loaded DLL references, sections, GOT/PLT and dynamic symbol state, warning/error options, language options, assembler labels, fixed-size include/ifdef arrays, cached-include hash, and pragma pack stack.
- Many compiler variables are global rather than per-state: current `file`, `ch`, `tok`, `tokc`, macro pointers, parse flags, predefined sections, symbol sections, debug sections, current code indexes (`ind`, `loc`, `rsym`, `anon_sym`), current function type/state, token tables, token buffer, symbol stacks, `vstack`, predefined types, debug/bounds flags, benchmark counters, extension flags, `tcc_state`, and `tcc_lib_path`.
- The i386 backend defines register classes and registers (`EAX`, `ECX`, `EDX`, `ST0`), return registers, pointer/long-double sizes, ELF target constants, prologue patch offsets, fastcall register order, and relocation aliases.

## Control Flow

- Configuration defaults to i386 when no target is selected, enables bounds checking for non-Windows/non-uClibc/non-ARM/non-C67 builds, enables the integrated assembler except for ARM/C67, and selects COFF for C67.
- Token generation is macro-driven. `enum tcc_token` and `tcc_keywords[]` are both produced from the same inlined keyword/opcode lists, including C keywords, preprocessor directive words, attributes, builtins, bounds-checking runtime names, and i386 assembler tokens.
- Forward declarations bridge this early chunk to later parser, preprocessor, assembler, linker, and output-code chunks. The i386 backend is compiled inline after these declarations and calls into generic value-stack, type, symbol, and relocation helpers.
- i386 code generation appends bytes into `cur_text_section->data` via `g`, `o`, `gen_le32`, and `oad`; jumps are represented as patch chains and resolved by `gsym_addr` / `gsym`.
- `load` and `store` translate `SValue` descriptors into x86 loads/stores. They handle constants, locals, lvalues, integer width/sign extension, floating-point loads/stores, comparison booleans, and pending jump booleans.
- `gfunc_call` consumes arguments and the callee from `vstack`, emits pushes or stack stores, handles struct/float/long-long cases, supports fastcall register pops, calls `gcall_or_jmp`, and cleans the stack for non-stdcall calls.
- `gfunc_prolog` reserves prologue space, maps parameters into local symbols, handles implicit struct-return pointers, records stdcall return pop size, and leaves placeholders for bounds-local setup. `gfunc_epilog` emits optional bounds cleanup, return sequence, and later patches the function prologue with stack allocation.
- `gtst`, `gen_opi`, and `gen_opf` are the early expression backend. They collapse constants, comparison flags, jump lists, integer arithmetic, shifts, division/modulo, multiplication, FP arithmetic, and FP comparisons into x86 instructions.
- Memory and section utilities use doubling allocation strategies. `dynarray_add` expands pointer arrays at powers of two; `section_realloc` expands section data and zero-fills new bytes.
- Diagnostics build include-stack-aware messages from the global `file` plus `TCCState` error callback state, increment `nb_errors`, and either longjmp or exit on fatal errors.
- Token allocation hashes identifier strings into `hash_ident`, assigns monotonic token IDs starting at `TOK_IDENT`, grows `table_ident`, and stores per-token links to define/label/struct/identifier symbols.
- Symbol stacks are maintained by linked lists plus token-table back pointers, allowing lexical pop to restore shadowed identifiers or struct tags.
- `tcc_open` initializes a `BufferedFile`; `tcc_peekc_slow` fills its buffer with `read`, updates global byte counts, appends `CH_EOB`, and returns either the next byte or `CH_EOF`.

## Dependencies

- External system dependencies in this chunk include libc headers, POSIX file I/O (`open`, `read`, `close`), `setjmp`/`longjmp`, `errno`, math conversion helpers, optional Windows APIs, and optional `<dlfcn.h>`.
- The i386 backend depends heavily on later generic compiler helpers declared but not defined in this chunk: `gv`, `gv2`, `get_reg`, `save_reg`, `save_regs`, `vset`, `vswap`, `vstore`, `vpushi`, `gen_op`, `type_size`, `get_sym_ref`, `external_global_sym`, `add_elf_sym`, `put_elf_reloc`, and others.
- The section/symbol helpers depend on later ELF string/symbol/relocation implementations: `put_elf_str`, `put_elf_sym`, `add_elf_sym`, `put_elf_reloc`, and STABS writers.
- Bound-checking code depends on runtime symbols such as `__bound_ptr_add`, `__bound_ptr_indir*`, `__bound_local_new`, and `__bound_local_delete`.
- Public declarations depend on later definitions for most `libtcc` APIs; this chunk only defines some supporting internals and conditional `tcc_set_error_func`.

## Risks And Fragile Points

- The chunk is 32-bit i386-specific in active code: `PTR_SIZE` is 4, `Elf32_*` relocation records are used, addresses are stored in `unsigned int`/`unsigned long` fields inconsistently, and generated code assumes x86 opcodes and stack conventions.
- Global compiler state (`tcc_state`, parser globals, section globals, token tables, value stack) makes concurrent compilation contexts unsafe despite the `TCCState` API shape.
- Several helpers use raw casts and unaligned writes, such as writing `int` into section byte buffers and inspecting `double` as `int *` in `ieee_finite`; this is endian-, alignment-, and aliasing-sensitive.
- `get_tok_str` has explicit `XXX: buffer overflow` and returns a shared static buffer for many token forms, so callers must not retain it across subsequent calls.
- `resolve_sym` on non-Windows non-static builds asserts instead of using `dlsym`, which is intentional for this Valgrind/perf copy but makes runtime symbol resolution incomplete.
- `put_extern_sym2` uses a small local `buf[32]` for `"__bound_" + name` in selected bound-check rewrites; current selected names fit, but the pattern is not generally safe.
- The allocator wrappers redefine `free`, `malloc`, and `realloc` after wrapper definitions, which can surprise later code and relies on all intended callers using `tcc_free`, `tcc_malloc`, or `tcc_realloc`.
- `tcc_realloc` can return NULL without issuing `error`; some callers check and report, but direct callers must preserve old pointers and handle failure carefully.
- `sym_pop` assumes the requested boundary symbol is present in the stack; corrupted stack links or wrong boundary values would walk past NULL.
- The line-range boundary cuts off just before `handle_eob`; character-fetch behavior after buffer refill is a cross-chunk dependency.

## Unresolved Cross-Chunk References

- Parser/preprocessor flow is declared but not defined here: `next`, `next_nomacro`, `macro_subst`, expression parsers, declaration parsers, initializer parsers, and block parsing are later chunks.
- Value-stack/register allocator internals used by i386 generation are external to this chunk: `gv`, `gv2`, `get_reg`, `get_reg_ex`, `move_reg`, `save_reg`, `save_regs`, `vpop`, `vswap`, `vdup`, `vset`, `vstore`, and long-long expansion helpers.
- Type system implementation is later: `type_size`, `pointed_type`, `pointed_size`, `lvalue_type`, `parse_btype`, `type_decl`, `is_compatible_types`, `type_to_str`, and cast helpers.
- ELF and output backends are only partially represented by data structures and prototypes; symbol table writing, relocation writing, STABS writing, PE/COFF output, DLL loading, and file addition are later chunks.
- `tcc_new`, `tcc_delete`, output-type setup, include path management, library management, compilation, relocation, and run APIs are only declared in this chunk.
- The I/O layer continues immediately after the chunk boundary with `handle_eob` and likely higher-level character/token scanning routines.


### chunk_e016acfc61c3_0002 lines 7564-15966

# Chunk Research: chunk_e016acfc61c3_0002

Source path: `sources/valgrind/perf/tinycc.c`
Line range: 7564-15966

## Scope and Role

This chunk contains a large middle section of TinyCC's inlined source. It starts in the lexer/preprocessor support code, covers macro definition and substitution, tokenization, literal parsing, most C expression/type/declaration parsing, generic value-stack code generation, initializer handling, function and translation-unit compilation, public macro-definition helpers, and then enters the inlined i386 assembler support under `CONFIG_TCC_ASM` and `TCC_TARGET_I386`.

The chunk is executable compiler front-end and assembler table logic, not a passive data header. It is highly stateful: most routines operate on global parser/compiler state such as `file`, `ch`, `tok`, `tokc`, `macro_ptr`, `parse_flags`, `tok_flags`, `vtop`, `local_stack`, `global_stack`, `define_stack`, `tcc_state`, and section globals.

The line range begins immediately after a preceding comment context for end-of-buffer handling, and it ends inside the second generated pass over the i386 assembler opcode macro list, at the `sidt` entry. The i386 assembler table and likely parser/encoder routines continue after this chunk.

## Visible API Surface

- Lexing and preprocessing helpers:
  - `handle_eob`, `inp`, `handle_stray`, `handle_stray1`, `minp`, `parse_line_comment`, `parse_comment`, `is_space`, `skip_spaces`, and `parse_pp_string` advance buffered input while handling end-of-buffer sentinels, escaped newlines, comments, and raw preprocessor strings.
  - `preprocess_skip` skips inactive conditional-preprocessor regions, balancing nested `#if`/`#endif` pairs and stopping at active `#else`, `#elif`, or `#endif`.
  - `save_parse_state` and `restore_parse_state` snapshot only line number, macro pointer, token, and token value.
- Token string and macro APIs:
  - `tok_str_new`, `tok_str_free`, `tok_str_realloc`, `tok_str_add`, `tok_str_add2`, `tok_str_add_tok`, `TOK_GET`, and `tok_ext_size` implement compact token-stream storage used by macros, inline functions, and replayed initializers.
  - `define_push`, `define_undef`, `define_find`, `free_defines`, `parse_define`, `macro_arg_subst`, `macro_subst_tok`, `macro_twosharps`, `macro_subst`, `next`, `next_nomacro`, and `unget_tok` implement macro definition, lookup, expansion, argument substitution, stringizing, token pasting, recursion suppression, and one-token pushback.
  - Public helpers `tcc_define_symbol` and `tcc_undefine_symbol` parse or remove preprocessor symbols for embedding/API use.
- Include and pragma support:
  - `hash_cached_include`, `search_cached_include`, and `add_cached_include` manage include-guard skip caching keyed by include type and filename.
  - `pragma_parse` supports `#pragma pack` push/pop/set/reset.
  - `preprocess` handles `#define`, `#undef`, `#include`, `#include_next`, `#if`, `#ifdef`, `#ifndef`, `#else`, `#elif`, `#endif`, `#line`, `#error`, `#warning`, and `#pragma`.
- Literal/token parsing:
  - `parse_escape_string` converts C escapes for narrow and wide strings/chars.
  - `bn_lshift`, `bn_zero`, and `parse_number` parse integer, decimal floating, hexadecimal floating, and TCC binary constants into `tok`/`tokc`.
  - `next_nomacro1` is the main scanner for identifiers, preprocessing numbers, string/char literals, comments, operators, punctuation, preprocessor directives at beginning of line, and EOF/include-stack transitions.
- Value-stack and generic codegen helpers:
  - Stack/value helpers include `vsetc`, `vpushi`, `vpush_ref`, `external_global_sym`, `external_sym`, `vpush_global_sym`, `vset`, `vseti`, `vswap`, `vpushv`, `vdup`, `vpop`, `gv`, `gv2`, `lexpand`, `lbuild`, `vrotb`, `vrott`, and target-conditional `lexpand_nr`/`vnrott`.
  - Register and lvalue helpers include `save_reg`, `get_reg_ex`, `get_reg`, `save_regs`, `move_reg`, `gaddrof`, optional `gbound`, `gv_dup`, `lvalue_type`, and `indir`.
  - Operation/cast helpers include `gen_opl`, `gen_opic`, `gen_opif`, `gen_op`, `gen_cvt_itof1`, `gen_cvt_ftoi1`, `force_charshort_cast`, `gen_cast`, `gen_assign_cast`, `vstore`, and `inc`.
- Type/declaration APIs:
  - `type_size`, `mk_pointer`, `is_compatible_func`, `is_compatible_types`, `type_to_str`, `parse_attribute`, `struct_decl`, `parse_btype`, `convert_parameter_type`, `post_type`, `type_decl`, `parse_expr_type`, and `parse_type` implement C/GNU type construction and compatibility checks.
  - `func_decl_list`, `gen_function`, `gen_inline_functions`, and `decl` parse old-style function parameter declarations, generate function bodies, defer static inline bodies as token strings, and process global/local declarations.
- Expression and statement parsing:
  - `unary`, `uneq`, `expr_prod`, `expr_sum`, `expr_shift`, `expr_cmp`, `expr_cmpeq`, `expr_and`, `expr_xor`, `expr_or`, `expr_land_const`, `expr_lor_const`, `expr_land`, `expr_lor`, `expr_eq`, `gexpr`, `expr_type`, `unary_type`, `expr_const1`, `expr_const`, `is_label`, and `block` implement recursive-descent expression and statement parsing with code generation.
- Initializer APIs:
  - `decl_designator`, `init_putv`, `init_putz`, `decl_initializer`, and `decl_initializer_alloc` handle array/struct designators, string initializers, compound literals, global relocations, local stores, zero fill, unknown array sizing, and bounds metadata.
- Compile entry points:
  - `preprocess_init` initializes per-compilation preprocessor/parser stacks.
  - `tcc_compile` compiles the current `file`, initializes builtin types, emits debug/file symbols, parses declarations, frees per-file defines, emits referenced inline functions, and resets global symbols.
  - Under `LIBTCC`, `tcc_compile_string` builds a synthetic `BufferedFile` around an input string and calls `tcc_compile`.
- i386 assembler structures and tables:
  - Under `CONFIG_TCC_ASM`/`TCC_TARGET_I386`, this chunk defines `ASMInstr`, `Operand`, opcode/operand flag macros, `reg_to_size`, `test_bits`, the first `asm_instrs[]` table pass, and the beginning of the second `op0_codes[]` table pass.
  - Visible instruction groups include zero-operand opcodes, string operations, bit operations, prefixes, system opcodes, moves, pushes/pops, exchanges, I/O, LEA, far loads, arithmetic/test/inc/dec/unary arithmetic, shifts, calls/jumps/returns, conditional jumps/setcc, x87 FPU operations, segment/system descriptor operations, and a visible MMX subset in the first table pass.

## Control Flow

Input scanning flows through `next()` for normal parsing. `next()` calls `next_nomacro()`, which either reads from `macro_ptr` token arrays or delegates to `next_nomacro1()` for source text. `next_nomacro1()` recognizes beginning-of-line `#` directives and dispatches to `preprocess()`, handles include stack unwinding at EOF, updates line flags, and produces raw tokens. `next()` then performs macro expansion when preprocessing is enabled and converts `TOK_PPNUM` tokens to typed numeric constants when `PARSE_FLAG_TOK_NUM` is set.

Preprocessor directives run as a nested state machine. `preprocess()` temporarily enables preprocessing, numeric tokens, and linefeed reporting; parses the directive; may push a new `BufferedFile` for `#include`; may skip inactive branches with `preprocess_skip`; and restores the previous parse flags before returning. Include guard optimization depends on recognizing `#ifndef` at file start and the matching `#endif` at end of file, then caching the include on include-stack pop.

Macro substitution has a two-level flow. `macro_subst_tok()` handles special macros and function-like macro argument collection, then calls `macro_arg_subst()` and `macro_subst()` with a `nested_list` to prevent recursive expansion. `macro_subst()` first invokes `macro_twosharps()` for token pasting, then walks the token stream and expands eligible macro identifiers. Function-like macro detection may temporarily resume file-stream reading after a macro stream ends via `struct macro_level`.

Expression parsing is recursive descent ordered by C precedence. `unary()` handles constants, identifiers, strings, casts, compound literals, statement expressions, builtins, unary operators, function calls, subscripting, field access, and post-increment/decrement. Higher-level functions fold assignments, binary operators, logical short-circuiting, conditional `?:`, and comma expressions. Constant-expression mode toggles `const_wanted`; type-query mode toggles `nocode_wanted`.

Generic code generation operates on the `SValue` stack. `gv()` materializes the top value into a register, loading lvalues, storing float constants in data sections, splitting `long long`, and honoring bounds-check flags. `gen_op()` chooses pointer arithmetic, floating operations, `long long` helper sequences, or integer operations, then delegates to target-specific hooks (`gen_opi`, `gen_opf`, conversion hooks, branch hooks). Statement parsing in `block()` emits branch chains through `gtst`, `gjmp`, `gsym`, `gjmp_addr`, and `gsym_addr`.

Declaration parsing flows from `decl()` to `parse_btype()` and `type_decl()`. Function definitions call `gen_function()` immediately unless they are `static inline`, in which case their tokenized body is stored on the symbol and later replayed by `gen_inline_functions()` if referenced. Variables and compound literals are allocated through `decl_initializer_alloc()`, which may replay initializer tokens twice to infer unknown array size before actual allocation and initialization.

Assembler table construction is compile-time macro expansion. `asm_instrs[]` defines macros so `DEF_ASM_OP*` emits structured `ASMInstr` entries and ignores plain zero-operand definitions where appropriate; `op0_codes[]` redefines the same macros so only zero-operand opcode values are emitted. The duplicated inlined `i386-asm.h` lists must remain synchronized.

## State Model

- Source input state is held in the global `file` (`BufferedFile`) plus `ch`, `file->buf_ptr`, `file->buf_end`, `file->line_num`, include-stack pointers, and per-file include-guard fields.
- Token state is global: `tok`, `tokc`, `tok_flags`, `parse_flags`, `macro_ptr`, `macro_ptr_allocated`, the unget buffer, `tokcstr`, `token_buf`, token hashes, and token symbol tables.
- Macro state is stored in `define_stack`, `table_ident[*]->sym_define`, per-macro `Sym` records, token-string buffers, and the temporary `nested_list` used during expansion.
- Label state is split between `global_label_stack`, `local_label_stack`, and `table_ident[*]->sym_label`. Labels track declared, forward, and defined states; GNU address-of-label references can force symbol emission.
- Type state is encoded in `CType.t` bitfields plus `CType.ref` symbols. Struct/union/enum tags and fields are represented by `Sym` chains; function prototypes use a synthetic function symbol whose `next` chain holds parameters; arrays/pointers use anonymous symbols to store pointed/element type and array length.
- Codegen state uses the global value stack `vstack`/`vtop`. Each `SValue` carries type, primary/secondary register or storage flags, constants, symbols, and lvalue metadata. `long long` uses `r2`; bitfields encode position/width in type bits.
- Storage and object state is spread across `loc` for local stack offsets, `data_section`, `bss_section`, `text_section`, optional bounds sections, current `cur_text_section`, symbol tables, relocation records, and debug/stabs emitters.
- Function compilation state includes `funcname`, `func_vt`, `func_vc`, `func_ind`, `ind`, `rsym`, local/global symbol stacks, and target prolog/epilog side effects.
- Assembler state visible here is mostly static table state: opcode flags, operand type bitsets, condition-code mapping, instruction descriptors, and zero-operand opcode arrays.

## Dependencies and Integration Points

- This chunk depends on earlier definitions for token constants, type/value flags, global variables, `TCCState`, `BufferedFile`, `Sym`, `TokenString`, `CString`, `Section`, `CType`, `SValue`, `AttributeDef`, ELF/stabs constants, register classes, and target register constants.
- Lexer and preprocessor routines depend on support helpers such as `tcc_peekc_slow`, `error`, `warning`, `expect`, `skip`, `tok_alloc`, `tok_alloc_new`, `get_tok_str`, `sym_push`, `sym_push2`, `sym_find`, `sym_find2`, `sym_free`, `sym_pop`, `global_identifier_push`, `dynarray_add`, string helpers, and `tcc_open`/`tcc_close`.
- Numeric and string parsing depend on C library calls and macros including `strtod`, `strtof`, `strtold`, `ldexp`, `errno`, `time`, `localtime`, `snprintf`, character classification helpers, and `LDOUBLE_SIZE`/alignment configuration.
- Generic codegen depends heavily on target-specific functions and globals outside this chunk: `load`, `store`, `gen_opi`, `gen_opf`, `gen_cvt_*`, `gfunc_call`, `gfunc_prolog`, `gfunc_epilog`, `gtst`, `gjmp`, `gsym`, `ggoto`, `o`, `psym`, `encbranch`, and register class tables.
- Initializer and object allocation logic integrates with section management and relocation helpers: `section_ptr_add`, `section_realloc`, `find_section`, `put_extern_sym`, `put_elf_sym`, `put_stabs*`, and `greloc`.
- Bounds checking is conditional on `CONFIG_TCC_BCHECK`/`do_bounds_check` and calls `gen_bounded_ptr_add`, `gen_bounded_ptr_deref`, and uses bounds sections that are defined elsewhere.
- Inline assembly handling calls `asm_instr()` and `asm_global_instr()`, but their implementations are outside this visible range. The assembler data structures and opcode tables visible here are consumed by later assembler parser/encoder code.
- The `tcc_compile_string` API is only visible under `LIBTCC`; compile behavior outside library mode depends on file-opening entry points located outside this chunk.

## Risks and Invariants

- The scanner assumes `CH_EOB` and escaped-newline handling are correct at buffer boundaries. Off-by-one or stale `file->buf_ptr` updates can mis-tokenize source, lose line numbers, or incorrectly report EOF.
- `save_parse_state()` intentionally saves only a small subset of parser state. It is suitable for initializer replay in this chunk, but not for arbitrary include/macro/file context restoration.
- Token-string storage packs variable-sized token payloads into `int` arrays and casts embedded `CString` layouts. Alignment, size, and `LDOUBLE_SIZE` assumptions are critical.
- Macro expansion mutates global `macro_ptr` and uses manual ownership of token strings. Missed frees, incorrect `macro_ptr_allocated`, or bad `can_read_stream` restoration can cause leaks, use-after-free, or skipped tokens.
- `##` token pasting validates only selected token combinations and warns on invalid pastes. The chunk itself notes a security-sensitive weak spot around GNU varargs comma deletion before `##`.
- Include guard caching is heuristic. It relies on a top-of-file `#ifndef` and an end-of-file `#endif`; unusual comments, directives, or nested includes can defeat or confuse caching.
- Numeric parsing has documented limitations: hex/binary float overflow is not handled robustly, long double hex conversion is "not large enough", and integer overflow detection is marked unreliable.
- Many routines assume single-pass compilation. Examples include local bounds tracking, inline-function body replay, incomplete array sizing, and common-symbol handling.
- `gen_cast()` contains delayed char/short cast logic that the code itself marks as potentially incorrect for cascaded casts. It also appears to use `vtop->c.d` for some float-to-int constant conversions even when the source is `float` or `long double`, so this path needs cross-checking against surrounding TCC vintage behavior.
- Bitfield masks use expressions such as `(1 << bit_size) - 1`; a full-width or near-full-width signed shift would be risky. The struct parser tries to avoid some full-width bitfield handling, but initializer/store code still depends on encoded bit sizes being sane.
- `vstore()` relies on ordering assumptions for `long long` second-register stores and target `store()` behavior. Target changes could break this invariant.
- Statement expression and GNU extension paths deliberately accept nonstandard forms, including `&&label`, computed goto, case ranges, omitted middle operand in `?:`, and old-style function definitions. These paths depend on label and jump patching state being balanced.
- `decl_initializer_alloc()` replays initializer token strings for unknown array size. Any initializer with side effects in tokenization, macro time-dependent expansion, or state not captured by `save_parse_state()` is a potential mismatch.
- `tcc_compile()` calls `gen_inline_functions()` after `free_defines()`. Static inline bodies stored as token strings must not depend on macro definitions that have been freed unless already expanded into their token stream.
- The assembler opcode tables are generated by repeated macro-list expansion. Any edit to one pass without the other, or any mistaken macro definition before the inlined list, can desynchronize opcode lookup and zero-operand opcode arrays.
- The line range ends before the assembler instruction list is complete, so treating visible tables as complete would be incorrect.

## Unresolved Cross-Chunk References

- Lines before 7564 contain the beginning of the lexer/end-of-buffer comment and the definitions of many globals, token IDs, type flags, structures, memory helpers, symbol helpers, section helpers, and target codegen hooks used throughout this chunk.
- `tcc_peekc_slow`, low-level character/token allocation helpers, symbol table operations, diagnostics, string buffer helpers, include-file opening, section allocation, relocation, stabs/debug emission, and ELF symbol routines are referenced but not defined in this chunk.
- Target-specific codegen and ABI functions (`load`, `store`, `gen_opi`, `gen_opf`, conversion hooks, function-call/prolog/epilog hooks, branch emitters, bound-check helpers, and register constants/classes) are outside this range.
- The `CONFIG_TCC_ASM` path calls `asm_instr()` and `asm_global_instr()` before their visible definitions; their parser and encoder logic likely appears after this chunk.
- The i386 assembler opcode list starts in this chunk but continues beyond line 15966. The first `asm_instrs[]` table is complete by line 15609, but `op0_codes[]` is still in progress at the chunk boundary.
- Compile entry points for normal file compilation outside `LIBTCC`, command-line driver integration, state creation/destruction, and final linking/output generation are outside this range.


### chunk_113571e81430_0003 lines 15967-21826

# Chunk Research: chunk_113571e81430_0003

Source: `sources/valgrind/perf/tinycc.c`
Line range: 15967-21826

## Scope Overview

This chunk starts at the tail of the i386 assembler opcode table, then covers most of TinyCC's inlined assembler, ELF linker/loader, runtime relocation, public libtcc state APIs, command-line option parsing, and the Valgrind benchmark wrapper `main()`. It is a dense ownership boundary: assembler text is converted into section bytes and relocations, object/archive/DLL inputs are merged into the compiler state, output files or in-memory programs are relocated, and command-line options drive those phases.

## APIs and Entry Points

- `tcc_assemble(TCCState *s1, int do_preprocess)` initializes preprocessing state and assembles a `.s`/`.S` input into the current sections.
- `tcc_assemble_inline(TCCState *s1, char *str, int len)` temporarily replaces `file` with an in-memory `BufferedFile` and assembles inline asm text without preprocessing.
- `asm_instr(void)` parses GCC-style inline `asm(...)`, including operands, clobbers, constraint allocation, operand substitution, prologue/epilogue register moves, and inline assembly.
- `asm_global_instr(void)` assembles global-scope asm strings into `.text`.
- `tcc_get_symbol()`, `tcc_get_symbol_err()`, `tcc_add_symbol()`, `tcc_add_file()`, `tcc_add_library()`, `tcc_add_include_path()`, `tcc_add_sysinclude_path()`, `tcc_add_library_path()`, `tcc_set_output_type()`, `tcc_set_warning()`, and `tcc_set_flag()` are public-ish libtcc control APIs backed by the global section/symbol machinery.
- `tcc_output_file(TCCState *s1, const char *filename)` writes ELF, binary, or COFF output after runtime addition, section layout, symbol relocation, GOT/PLT generation, and section-header serialization.
- `tcc_relocate()` prepares an in-memory output by adding runtime/linker symbols, assigning section addresses to allocated buffers, resolving symbols, and applying relocations.
- `tcc_run()` relocates, finds `main`, optionally installs runtime debug signal handlers, initializes bounds checking, and calls the compiled program.
- `tcc_new()` and `tcc_delete()` allocate and free the compiler state, token tables, default sections, symbol tables, library/include path arrays, DLL references, and cached includes.
- `parse_args()` interprets the CLI options table and mutates global driver state plus `TCCState`.
- `main2()` is the renamed original command-line driver; `main()` runs `main2()` 30 times and always returns zero for Valgrind performance benchmarking.

## Assembler Encoding and Parsing

- Lines 15967-16066 finish the i386 assembler table with system, 486, Pentium, Pentium Pro, FPU conditional move/compare, and MMX opcodes. The table is consumed by `asm_opcode()`.
- `parse_operand()` recognizes AT&T-style registers, immediates, indirect `*`, FPU stack operands, segment/debug/control-style register token ranges, and effective-address forms like `disp(base,index,scale)`. It fills an `Operand` with type bits, register numbers, displacement expression, optional index register, and scale shift.
- `asm_expr_*()` implements a small assembler expression parser rather than using the C expression parser. It supports numeric constants, character constants, symbols, local labels (`1b`/`1f`), unary `+ - ~`, multiplicative and shift operators, bitwise operators, and addition/subtraction with limited relocation support.
- `asm_opcode()` parses operands until line end, finds a matching `ASMInstr`, infers byte/word/long suffixes, emits prefixes, opcodes, ModR/M and SIB bytes, immediates, absolute relocations, PC-relative relocations, and short/long jump variants.
- `asm_parse_directive()` handles data and section directives: `.align`, `.skip`, `.space`, `.quad`, `.byte`, `.word`, `.short`, `.long`, `.int`, `.fill`, `.org`, `.globl`/`.global`, `.string`, `.ascii`, `.asciz`, `.text`, `.data`, `.bss`, `.section`, and `.previous`.
- `tcc_assemble_internal()` is the assembler loop. It sets token and parse flags, dispatches comments/directives/local labels/labels/absolute assignments/instructions, checks end-of-line, and frees assembler labels at completion.

## Inline Asm Constraints

- `constraint_priority()`, `skip_constraint_modifiers()`, `find_constraint()`, and `asm_compute_constraints()` implement GCC-like constraint selection for registers, immediates, memory, references, read/write outputs, early-clobber-ish modifiers, and clobbers.
- Supported register constraints include `A`, `a`, `b`, `c`, `d`, `S`, `D`, `q`, and `r`; immediate/memory/general constraints include `i`, `I`, `N`, `M`, `m`, and `g`.
- `asm_compute_constraints()` reserves clobbered registers, `esp`, and `ebp`, sorts operands by priority, allocates registers, handles output-to-input references, tracks whether an operand is memory-backed, and may reserve an output reload register.
- `subst_asm_operand()` formats constants, locals, lvalues, and registers back into AT&T assembler text, honoring `%c`, `%n`, `%b`, `%w`, and `%h` modifiers.
- `asm_gen_code()` saves callee-saved registers used by asm (`ebx`, `esi`, `edi`), loads input/read-write operands before the asm, stores outputs afterward, and restores saved registers.

## ELF Symbol, Relocation, and Linker Logic

- String/symbol helpers include `put_elf_str()`, `elf_hash()`, `rebuild_hash()`, `put_elf_sym()`, `find_elf_sym()`, and `add_elf_sym()`. They maintain symbol/string/hash sections and patch existing weak/global symbols when definitions arrive.
- `put_elf_reloc()` lazily creates `.rel*` sections and appends `Elf32_Rel` entries. Assembler helpers call it through `gen_expr32()`/`gen_disp32()`.
- Stabs helpers (`put_stabs*`) append debug records and relocations into `.stab`/`.stabstr`.
- `sort_syms()` rewrites a symbol table so local symbols precede global/weak symbols and remaps every relocation entry that links to that table.
- `relocate_common_syms()`, `relocate_syms()`, `relocate_section()`, and `relocate_rel()` assign COMMON symbols to `.bss`, resolve or validate undefined symbols, add section base addresses, apply architecture-specific relocations for i386/ARM/C67, and adjust allocated relocation offsets.
- GOT/PLT support is split across `build_got()`, `put_got_offset()`, `put_got_entry()`, `build_got_entries()`, and target-specific cases. i386 and ARM PLT stubs are emitted directly; C67 dynamic GOT paths are mostly unimplemented.
- `new_symtab()` constructs symbol, string, and hash sections with initial null entries. `put_dt()` appends dynamic-section tags.
- `tcc_add_runtime()` adds bounds-check runtime pieces when configured, libc, `libtcc1.a`, and CRT end files. `tcc_add_linker_symbols()` adds `_etext`, `_edata`, `_end`, init-array bounds, and `__start_*/__stop_*` symbols for C-compatible allocated section names.
- `tcc_output_file()` owns final ELF layout: optional runtime addition, dynamic linker setup, dynamic symbol export/import, GOT/PLT creation, section-name string table creation, segment/section ordering, program header construction, dynamic tag finalization, relocation application, entry-point lookup, file opening, ELF header writing, section payload writing, section header writing, and cleanup.

## Object, Archive, DLL, and Linker Script Loading

- `load_data()` reads an arbitrary file range into allocated memory.
- `tcc_load_object_file()` validates ELF relocatable objects, loads section headers/names/symtab/strtab, merges supported sections into existing/new `Section` objects, handles `.gnu.linkonce*`, updates new section links, converts symbols to merged-section coordinates, adds symbols to the global symtab, and rewrites relocation symbol indices and offsets.
- `tcc_load_alacarte()` reads an archive symbol index and repeatedly loads only archive members that resolve currently undefined symbols.
- `tcc_load_archive()` parses Unix archive headers, handles the `/` symbol table, skips archive-name/symbol-table members, and otherwise loads every object member.
- `tcc_load_dll()` reads ELF dynamic sections and dynamic symbols, determines SONAME, deduplicates DLL references by name, adds dynamic symbols into `dynsymtab_section`, and recursively loads `DT_NEEDED` dependencies through `tcc_add_dll()`.
- `ld_next()` and `tcc_load_ldscript()` implement a small GNU ld script subset for `INPUT`, `GROUP`, `OUTPUT_FORMAT`, and `TARGET`, allowing dummy libc `.so` scripts to pull in real files.
- `tcc_add_file_internal()` dispatches by extension or file magic: C sources, preprocessed/non-preprocessed assembly, PE `.def`, ELF relocatables, ELF shared objects, archives, COFF, or linker scripts.

## Runtime Debug and Execution

- `rt_printline()` maps a program counter to function/file/line information using stabs first and symbol-table functions as a fallback.
- `rt_get_caller_pc()` is stubbed for this benchmark copy: it returns placeholder PC/fp values instead of reading `ucontext_t` registers.
- `rt_error()` prints runtime errors and stack lines, then exits.
- `sig_error()` converts fatal signals such as SIGFPE, SIGBUS/SIGSEGV, SIGILL, and SIGABRT into `rt_error()` messages, using bounds-check error text when present.
- `tcc_relocate()` and `tcc_run()` are the in-memory execution path, separate from `tcc_output_file()`.

## Driver and Global State

- `tcc_new()` initializes global compiler state: `tcc_state`, identifier tables, predefined macros, standard defines, default library paths, section zero, `.text`, `.data`, `.bss`, `.symtab`, `.dynsymtab`, target flags, and alacarte archive loading.
- `tcc_delete()` frees global defines/tokens, symbol hash/string tables, sections, DLL references, library/include path arrays, cached includes, and the `TCCState`.
- `tcc_set_output_type()` configures default system include paths, bounds-check sections, `__CHAR_UNSIGNED__`, debug stabs sections, and startup CRT objects.
- `warning_defs`, `flag_defs`, `set_flag()`, `tcc_set_warning()`, and `tcc_set_flag()` map user-facing `-W`/`-f` names to offsets in `TCCState`.
- `help()`, `tcc_options`, `expand_args()`, and `parse_args()` implement the CLI. `parse_args()` mutates global driver variables: `files`, `nb_files`, `nb_libraries`, `multiple_files`, `print_search_dirs`, `output_type`, `reloc_output`, and `outfile`.
- `main2()` performs command-line setup, argument parsing, default output selection, benchmark timing, output-type setup, input/library loading, optional execution, output file writing, and state cleanup.
- The benchmark-specific `main()` repeats `main2(argc, argv)` 30 times and returns zero even if the underlying link would fail, matching comments that this copy targets `vg_perf`.

## State and Dependencies

- Heavy global dependencies include token/parser globals (`tok`, `tokc`, `ch`, `file`, `parse_flags`, `tok_flags`, `macro_ptr`, `define_stack`), code-generation globals (`cur_text_section`, `last_text_section`, `ind`, `vtop`), core sections (`text_section`, `data_section`, `bss_section`, `symtab_section`, `strtab_section`, `stab_section`, `stabstr_section`, `bounds_section`, `lbounds_section`), and driver globals (`do_debug`, `do_bench`, `do_bounds_check`, `num_callers`, `tcc_lib_path`).
- Internal dependencies outside this chunk include memory helpers (`tcc_malloc*`, `tcc_free`), section allocation (`new_section`, `section_ptr_add`, `find_section`, `free_section`), token helpers (`tok_alloc`, `get_tok_str`, `next`, `skip`, `expect`, `error`, `warning`), expression/codegen helpers (`g`, `load`, `store`, `save_regs`, `gexpr`, `gv`, `test_lvalue`, `vpop`), preprocessing/compilation (`preprocess_init`, `free_defines`, `tcc_compile`, `tcc_open`, `tcc_close`), dynamic arrays, and platform/linker functions (`resolve_sym`, PE/COFF hooks).
- Target-specific compilation controls many paths with `TCC_TARGET_I386`, `TCC_TARGET_ARM`, `TCC_TARGET_C67`, `TCC_TARGET_PE`, `TCC_TARGET_COFF`, `CONFIG_TCC_ASM`, `CONFIG_TCC_BCHECK`, `LIBTCC`, `WIN32`, and `CONFIG_TCCBOOT`.

## Risks and Edge Cases

- The assembler and linker mutate global `cur_text_section`/`ind`; incorrect restoration can corrupt section offsets. `use_section1()`, `tcc_assemble()`, `asm_global_instr()`, and `tcc_output_file()` are sensitive points.
- Inline asm constraints are limited and i386-centric. `esp`/`ebp` are forcibly unavailable, `A` assumes `eax:edx`, memory constraints have comments about unresolved constant cases, and unsupported constraints hard-error.
- Relocation expression support is intentionally weaker than GNU as: only one symbol is stored in `ExprValue`, same-section symbol subtraction is special-cased, and many operations with labels error out.
- Several routines assume little-endian ELF32 and direct unaligned integer stores (`*(int *)ptr`, `Elf32_*` casts, `put32()` comments). Cross-host portability is limited.
- Dynamic linking paths are partial: C67 GOT is unimplemented, ARM DLL path errors, and comments note non-PIC text relocations for DLL output.
- `tcc_output_file()` has a `goto fail` target inside a larger setup block and uses it from later file-open failure paths; cleanup depends on initialized locals and repeated calls must tolerate partially allocated state.
- `tcc_load_dll()` reuses loop variable `i` inside the `DT_NEEDED` loop when scanning already-loaded DLLs, which can perturb outer iteration and is a visible maintenance hazard.
- Archive parsing assumes simple ar headers and symbol table formats. Long-name handling is mostly skipped except for ignoring `//` and related members.
- `rt_get_caller_pc()` is intentionally stubbed with placeholder values in this benchmark file, so runtime debug stack traces are not semantically correct here.
- `main()` repeats `main2()` 30 times, while many driver variables and some global compiler state are static/global. `main2()` reinitializes key driver globals each pass, but any missed global cleanup can accumulate across repetitions.
- `tcc_output_file()` return value is ignored in `main2()`; after calling it, `ret` is set to zero. This matches the benchmark intent but masks real link/output failures.

## Unresolved Cross-Chunk References

- The beginning of the assembler opcode table, operand/type constants (`OP_*`, `OPT_*`, `OPC_*`), token ranges (`TOK_ASM_*`), `ASMInstr`, `Operand`, `ASMOperand`, `ExprValue`, and `SValue` definitions are outside this chunk.
- Core section and symbol structures (`TCCState`, `Section`, `Sym`, `TokenSym`, `BufferedFile`, `CString`, `DLLReference`) are defined earlier.
- The C parser, preprocessor, code generator, and section allocator APIs used here are implemented in earlier chunks.
- Target macros and relocation aliases such as `R_JMP_SLOT`, `R_COPY`, `R_DATA_32`, `EM_TCC_TARGET`, and `ELF_START_ADDR` are defined outside this range.
- PE/COFF output and loader hooks (`tcc_output_pe`, `pe_add_runtime`, `pe_load_def_file`, `tcc_output_coff`, `tcc_load_coff`, `pe_guess_outfile`) are only referenced or conditionally included here.
- The final disabled `__shldi3` body continues after the line range but is under `#if 0`; it has no active behavior in this chunk.

