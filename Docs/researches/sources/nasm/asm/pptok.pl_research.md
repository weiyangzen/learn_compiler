# Research: sources/nasm/asm/pptok.pl

## Purpose

`pptok.pl` is a Perl code-generation script for NASM preprocessor token metadata. Given `pptok.dat`, it generates C and Perl/header artifacts for preprocessor directive enums, directive string tables, token length tables, perfect-hash lookup functions, TASM compatibility lookup, and documentation index source entries.

## Important APIs/data structures

- Command-line arguments are `($what, $in, $out)`, where `$what` selects output kind: `h`, `c`, `ph`, or `src`.
- Input token classes are accumulated in arrays:
  - `@cctok` for conditional directive stems from lines like `%if*`.
  - `@cond` for conditional tails from lines like `*idn`.
  - `@pptok` for normal preprocessor directives.
  - `@ppitok` for directives with case-insensitive variants marked by `!`.
  - `@tasm` for TASM compatibility directives marked by `@`.
- Generated `@cptok` expands conditional stems and tails, including negative forms, then prepends them to normal tokens.
- `$first_uncond` and `$first_itoken` delimit conditional and case-variant ranges used in generated macros.
- The script requires `phash.ph` and uses `gen_perfect_hash()` plus `verify_hash_table()` to generate compact lookup tables.

## Control flow

The script first reads `pptok.dat`, strips line endings, leading whitespace, comments, and blank lines, then classifies each token line by prefix/pattern. It sorts token classes, with `%if` forced first among conditional stems. Conditional tails are padded to a power of two so generated enum values can encode condition identity, negation, and directive type with simple masks.

For header output (`h`), it writes `enum preproc_token`, `PP_count`, `PP_invalid`, condition macros (`PP_COND`, `PP_IS_COND`, `PP_COND_NEGATIVE`), case-variant macros (`PP_HAS_CASE`, `PP_INSENSITIVE`), maximum token length, and `CASE_PP_*` switch-case macro groups for conditional directive stems.

For C output (`c`), it writes include directives, `pp_directives[]`, `pp_directives_len[]`, and two generated functions: `pp_token_hash(const char *token)` for normal `%` directives and `pp_tasm_token_hash(const char *token)` for TASM compatibility tokens without the leading `%`. Both use CRC64-derived two-index perfect-hash tables and validate candidate matches with case-insensitive string comparison before returning an enum value.

For Perl hash output (`ph`), it writes `%pptok_hash` and `@pptok_list` mappings for use by other Perl-side generation logic. For documentation source output (`src`), it emits index directives describing conditional forms and `%is...()` aliases, omitting internal uppercase tokens and the TASM-only `difi` tail.

## Dependencies

The script depends on Perl, `phash.ph`, and the token database supplied as `$in`. Generated C depends on NASM headers `compiler.h`, `nctype.h`, `nasmlib.h`, `hashtbl.h`, and `preproc.h`, plus runtime functions/macros such as `crc64i`, `nasm_stricmp`, and `UINT64_C`. It assumes token names avoid characters that would collide with the generated downcasing/prehash behavior for normal lookup.

## Integration points

- The generated header defines `enum preproc_token` values used by the preprocessor and other generated code.
- The generated C lookup functions are part of preprocessor directive recognition.
- TASM compatibility lookup integrates with `PP_TASM` mode selected by `nasm.c`.
- Generated `.ph` data supports other Perl generators that need preprocessor token identities.
- Generated `.src` output feeds documentation/index generation for preprocessor conditionals.

## Risks

- Enum layout is semantically encoded: condition tails must remain power-of-two padded, negative forms must follow positive forms, and case-insensitive variants are paired. Reordering can break mask macros or consumers that depend on ranges.
- The script rejects token characters that resemble uppercase letters to the quick downcasing logic; adding new directive spellings can fail generation.
- TASM tokens must correspond to an existing NASM `%` directive or generation dies.
- Perfect-hash generation failure stops the build. Token set changes can require hash regeneration and verification.
- Generated outputs are marked "Do not edit"; manual changes belong in `pptok.dat` or this generator.

## Test/build signals

- Build success requires all selected outputs (`pptok.c`, `pptok.h`, `pptok.ph`, `pptok.src`) to regenerate from the same input without hash verification failures.
- Useful checks include confirming `PP_count` matches generated table lengths, `pp_token_hash()` recognizes all generated public `%` directives, `pp_tasm_token_hash()` recognizes every `@` compatibility token, and invalid identifiers return `PP_invalid`.
- Documentation generation should verify that conditional index entries are produced for expected `%if...` and `%is...()` forms without internal padding tokens.
