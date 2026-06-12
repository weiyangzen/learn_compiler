# Research: sources/pahole/btf_encoder.h

## Purpose
`btf_encoder.h` exposes the BTF encoder interface used by pahole code that wants to create, feed, flush, and destroy a BTF encoder instance. It keeps the concrete encoder implementation private while publishing the lifecycle and CU-encoding operations.

## Important APIs/Data Structures
- Opaque forward declarations: `struct btf_encoder`, `struct btf`, `struct cu`, and `struct list_head`.
- `enum btf_var_option` defines variable emission bit flags: `BTF_VAR_NONE`, `BTF_VAR_PERCPU`, and `BTF_VAR_GLOBAL`.
- `btf_encoder__new(struct cu *cu, const char *detached_filename, struct btf *base_btf, bool verbose, struct conf_load *conf_load)` creates an encoder for a CU and optional detached raw output/base BTF.
- `btf_encoder__delete` releases encoder-owned state.
- `btf_encoder__encode_cu` encodes one CU into the encoder's BTF object.
- `btf_encoder__encode` finalizes deferred functions/datasecs, deduplicates, and writes output.

## Control Flow
Callers construct an encoder with an initial CU and configuration, call `btf_encoder__encode_cu` for one or more compilation units, then call `btf_encoder__encode` to flush deferred state and persist the BTF. `btf_encoder__delete` is the cleanup path for both success and failure. The header deliberately does not expose field-level access to `struct btf_encoder`.

## Dependencies
The header includes `<stdbool.h>` for the constructor's `verbose` flag and relies on external declarations of `struct conf_load` through translation units that include the larger project headers before or alongside this header.

## Integration Points
The declarations match the implementation in `btf_encoder.c`. Callers that drive pahole's BTF output use this header to bridge from loaded `struct cu` data to libbpf-backed BTF serialization. The `enum btf_var_option` mirrors `btf_encoder.c`'s internal `encode_vars` bitmask.

## Risks
`struct conf_load` is referenced without a forward declaration in this header, so include ordering matters unless another included header has already declared it. The variable-option enum is exposed but the public constructor actually derives variable behavior from `conf_load`, so external code should not assume it can pass these flags directly.

## Test/Build Signals
The header is validated by compiling users of `btf_encoder__new`, `btf_encoder__encode_cu`, `btf_encoder__encode`, and `btf_encoder__delete` with `btf_encoder.c`. ABI stability is signaled by the opacity of `struct btf_encoder`; build failures around `struct conf_load` include ordering would reveal missing declarations.
