# Research: sources/llvm-project/polly/lib/External/isl/isl_output_private.h

## Purpose

`isl_output_private.h` exposes the small internal interface shared by ISL output code and other modules that need to reuse ISL's tuple/space printer. Its main job is to define the customization data passed into `isl_print_space` so callers can print spaces with normal dimension names or with caller-specific replacement expressions.

## Important APIs And Data Structures

- `struct isl_print_space_data` is the core data structure. It contains:
  - `latex`, selecting ordinary text or LaTeX tokens.
  - `print_dim`, an optional callback for printing one dimension.
  - `user`, arbitrary callback data.
  - `space`, the global space currently being printed.
  - `type`, the current tuple type being printed.
- `isl_print_space(space, p, rational, data)` prints a parameter/set/map space to an `isl_printer`, optionally prefixing rational spaces and using `data->print_dim` for per-dimension rendering.

## Control Flow

Callers allocate or stack-initialize `struct isl_print_space_data`, optionally set `latex`, `print_dim`, and `user`, and pass it to `isl_print_space`. The implementation in `isl_output.c` fills `data->space` and `data->type` as it recurses through tuple and nested-map printing. When `print_dim` is set, dimension printing is delegated to the callback; otherwise the default name printer is used.

## Dependencies

The header includes only public `isl/space.h` and `isl/printer.h`. It deliberately avoids including the many private map, affine, or polynomial headers used by the implementation, which keeps the private interface narrow.

## Integration Points

- `isl_output.c` defines `isl_print_space` and supplies most callbacks that use this structure.
- `isl_point.c` includes this header and provides a point-specific callback that prints coordinate values instead of variable names.
- Any internal code that wants standard ISL tuple syntax with custom dimension rendering can depend on this header without exposing the full output implementation.

## Risks

The structure fields `space` and `type` are implementation-managed during printing. Callers should not rely on their input values surviving unchanged after recursive printing. Callback implementations need to interpret `pos` relative to `data->type` and `data->space`, which is easy to get wrong for nested spaces or map input/output tuples.

The callback returns a possibly new `isl_printer *` under ISL take/give ownership. A callback that frees or drops the printer incorrectly will propagate failures through the print path.

## Test And Build Signals

Build coverage should catch ABI or prototype mismatches between this header and `isl_output.c`. Runtime test signals come indirectly from printing points, affine maps, multi-affine objects, multi-values, and multi-ids because they all customize dimension rendering through this structure.
