# Research: sources/yasm/libyasm/md5.h

## Purpose

`md5.h` declares the libyasm MD5 context and digest functions.

## Important APIs/Data Structures

`yasm_md5_context` contains `buf[4]` digest state, `bits[2]` bit count, and a 64-byte input buffer. The declared operations initialize, update, finalize, and transform one block.

## Control Flow

Callers allocate a context, call `yasm_md5_init()`, stream data with one or more `yasm_md5_update()` calls, and finish with `yasm_md5_final()` to fill a 16-byte digest.

## Dependencies

The header is minimal and only handles `YASM_LIB_DECL` exports. It assumes `size_t` and related declarations are available through compile-unit includes.

## Integration Points

The context API is suitable for file, buffer, or generated-output fingerprinting inside Yasm without linking an external MD5 provider.

## Risks

The transform function is public for alternate implementations but should be used carefully because it mutates raw state without updating bit counts. MD5 should not be treated as a security primitive.

## Test and Build Signals

Signals include known-vector digest matches and ABI compatibility for consumers that include only this header plus normal utility headers.
