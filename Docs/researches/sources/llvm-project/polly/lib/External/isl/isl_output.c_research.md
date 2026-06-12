# Research: sources/llvm-project/polly/lib/External/isl/isl_output.c

## Purpose

`isl_output.c` is the central pretty-printing implementation for ISL objects in Polly's vendored ISL copy. It translates sets, maps, union sets/maps, points-related space layouts, affine expressions, quasi-polynomials, folds, piecewise expressions, multi-affine objects, and multi-value/id containers into supported textual formats. The main supported formats are ISL syntax, LaTeX, Omega, C expressions, and PolyLib-style matrices.

The file does not own the mathematical objects it prints. Instead, it walks existing `isl_space`, `isl_basic_map`, `isl_map`, `isl_mat`, `isl_aff`, `isl_qpolynomial`, piecewise, and union structures and emits through `isl_printer`, preserving ISL's take/keep ownership conventions.

## Important APIs And Data Structures

- Public printer entry points include `isl_printer_print_basic_map`, `isl_printer_print_basic_set`, `isl_printer_print_set`, `isl_printer_print_map`, `isl_printer_print_union_map`, `isl_printer_print_union_set`, `isl_printer_print_qpolynomial`, `isl_printer_print_pw_qpolynomial`, `isl_printer_print_qpolynomial_fold`, `isl_printer_print_pw_qpolynomial_fold`, `isl_printer_print_aff`, `isl_printer_print_pw_aff`, `isl_printer_print_multi_aff`, `isl_printer_print_pw_multi_aff`, `isl_printer_print_multi_pw_aff`, `isl_printer_print_multi_val`, `isl_printer_print_multi_id`, and `isl_printer_print_multi_union_pw_aff`.
- `struct isl_print_space_data` comes from `isl_output_private.h` and lets callers customize dimension printing through `print_dim`, `user`, `space`, `type`, and a LaTeX flag.
- `struct isl_aff_split` groups a basic affine equality part with a remaining map. It is used to print explicit affine output expressions separately from residual constraints.
- `struct isl_union_print_data` carries the active printer and first-element state while printing union members.
- Polynomial printing uses private polynomial structures from `isl_polynomial_private.h`: `isl_poly`, `isl_poly_cst`, `isl_poly_rec`, `isl_qpolynomial`, `isl_qpolynomial_fold`, `isl_pw_qpolynomial`, and fold/piecewise variants.
- Format-specific separator tables such as `s_to`, `s_and`, `s_or`, `s_le`, `s_ge`, `s_open_set`, `s_close_set`, and `s_mod` centralize ordinary-text versus LaTeX spelling.

## Control Flow

Printing sets and maps starts by dispatching on `p->output_format`. ISL format flows through `isl_map_print_isl`, `print_body_map`, `isl_print_space`, and `print_disjuncts_map`; LaTeX uses `isl_map_print_latex`; Omega and PolyLib have their own compact branches. Basic objects are printed directly, while non-basic maps/sets iterate over disjuncts.

Constraint printing is a multi-stage pipeline. `print_disjunct` obtains local division definitions from a basic map, decides whether an existential clause is needed with `need_exists`, optionally hides div definitions in dump mode, and calls `print_constraints`. `print_constraints` sorts constraints unless dumping, formats equalities before inequalities, skips printable div constraints in normal mode, combines adjacent opposite bounds when possible, detects strict integer inequalities, and emits affine sides through `print_constraint`, `print_half_constraint`, and `print_eq_constraint`. Equalities involving printable floor divisions may be rendered as modulo expressions through `print_eq_mod_constraint`.

Space printing is shared across object families. `isl_print_space` prints parameter tuples, set tuples, or map tuples, recursing through nested spaces with `print_nested_tuple` and `print_nested_map_dim`. Custom callbacks such as `print_dim_eq`, `print_dim_ma`, `print_dim_mpa`, `print_dim_mv`, and `print_dim_mi` replace variable names with affine expressions, piecewise expressions, values, or ids.

Quasi-polynomial printing goes through `poly_print`, which recursively prints sparse recursive polynomial records and constants. `isl_printer_print_qpolynomial` chooses ISL or C output. Piecewise quasi-polynomials and folds print piece bodies with associated set domains, while union variants use union print templates and per-entry callbacks.

C-format affine and piecewise-affine output uses a separate path. It converts local-space affine rows into C expressions, emits `floord(...)` for divs, and for piecewise affine output delegates to AST build machinery so conditionals and domains are rendered as C expressions.

## Dependencies

This file depends on private ISL internals: `isl_ctx_private.h`, `isl_map_private.h`, `isl_space_private.h`, `isl_mat_private.h`, `isl_vec_private.h`, `isl_printer_private.h`, `isl_aff_private.h`, `isl_local_space_private.h`, `isl_constraint_private.h`, and `isl_polynomial_private.h`. It uses sequence helpers from `isl_seq.h`, sorting from `isl_sort.h`, AST construction from `isl/ast_build.h`, union containers, and conversion snippets included as C files such as `bset_to_bmap.c`, `set_to_map.c`, and `uset_to_umap.c`.

The file also includes generic print templates such as `isl_union_print_templ.c` and `isl_pw_print_templ.c` after defining `BASE`, so several public functions are generated from templates in this compilation unit.

## Integration Points

- `isl_point.c` uses `isl_print_space` and `struct isl_print_space_data` to print point coordinates with the same tuple syntax as sets and maps.
- `isl_polynomial.c` provides the private polynomial representation that this file prints; it also exposes public print wrappers that are implemented here.
- Public ISL printer API callers enter this file whenever they print maps, sets, affine expressions, qpolynomials, piecewise expressions, or union expression containers.
- C-output paths integrate with AST generation, especially for `isl_pw_aff`, because piecewise domains require conditional expression generation rather than simple string concatenation.

## Risks

The printer reads and sometimes temporarily mutates copied coefficient vectors while formatting signs and modulo forms. The logic depends on copying constraints before mutation; missing a copy would corrupt source objects.

Local division handling is delicate. Explicit divs may be printed inline, hidden behind `exists`, or suppressed as div constraints depending on output format and dump mode. Unsupported or unknown divs can change output shape, especially between ISL, C, Omega, and LaTeX formats.

Format dispatch is intentionally partial. Some object/format combinations call `isl_die` as unsupported. New callers need to verify output format compatibility rather than assuming every printable ISL type supports every printer format.

The source contains duplicated-looking lines in a few places, such as repeated assignments in `print_name` and `print_unnamed_pw_multi_aff_c`. They are not fixed here, but they are useful signals that vendored source changes should be audited carefully before local modification.

## Test And Build Signals

Useful build signals are C compilation of Polly's vendored ISL sources and any warnings around generated template inclusions, incomplete prototypes, or format dispatch. Runtime coverage should exercise `isl_printer_print_*` on maps/sets with parameters, nested spaces, local divisions, modulo-style equalities, empty/universe disjunctions, rational basic maps, and piecewise/union objects.

Regression tests should compare textual output across `ISL_FORMAT_ISL`, `ISL_FORMAT_LATEX`, `ISL_FORMAT_C`, `ISL_FORMAT_OMEGA`, `ISL_FORMAT_POLYLIB`, and dump mode where supported. Reparse tests are especially important for ISL-format output, while C-format tests should compile or evaluate generated expressions involving `floord` and piecewise conditionals.
