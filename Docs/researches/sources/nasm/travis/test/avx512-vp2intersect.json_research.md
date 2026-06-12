# Research: sources/nasm/travis/test/avx512-vp2intersect.json

## Purpose

This JSON file registers the AVX512-VP2INTERSECT encoding regression test and defines two runner entries: a source assembly test and a raw-byte reference test.

## Important APIs/Data Structures

The top-level value is a two-object JSON array:

- First object: `id` is `avx512-vp2intersect`, `format` is `bin`, `source` is `avx512-vp2intersect.asm`, `option` is `-Ox -DSRC`, and target output is `avx512-vp2intersect.bin`.
- Second object: `ref` points to `avx512-vp2intersect`, `option` is `-O0 -DBIN`, and `update` is `false`.

The `ref` object reuses the source and target metadata from the primary object while changing macro mode.

## Control Flow

The runner first has enough metadata to assemble the source-instruction path. It can then run the referenced entry with `-DBIN` to emit the embedded byte oracle without updating tracked outputs. This pairs NASM's encoded output with the literal byte stream in the assembly file.

## Dependencies

The metadata depends on runner support for `format`, `ref`, and `update`, in addition to the common `id`, `source`, `option`, and `target` fields. It also depends on `avx512-vp2intersect.asm` supporting both `SRC` and `BIN` macro paths.

## Integration Points

This JSON is the test harness entry point for VP2INTERSECT coverage. The `id` is the stable handle for filtered runs, and `target.output` is the expected binary artifact name.

## Risks

If the `ref` value diverges from the primary `id`, the byte-reference path may stop pairing with the source assembly path. If `update` is changed, the reference mode could accidentally refresh generated artifacts. Changing either option string can invalidate the intended `SRC` versus `BIN` comparison.

## Test/Build Signals

Healthy output is a passing `avx512-vp2intersect` binary test under `-Ox -DSRC` and a stable non-updating reference under `-O0 -DBIN`. Metadata failures usually appear as missing source, missing target, unknown test id, or mismatched artifact names.
