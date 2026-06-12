# Research: sources/pahole/ctf.h

## Purpose
`ctf.h` defines the on-disk Compact C Type Format structures, constants, and encoding/decoding macros used by the CTF loader and encoder. It is the shared schema contract between `ctf_encoder.c`, `ctf_loader.c`, and lower-level CTF helpers.

## Important APIs/Data Structures
- `struct ctf_header` describes the CTF blob header, magic/version/flags, parent metadata, section offsets, and string-section length.
- String reference macros: `CTF_REF_OFFSET`, `CTF_REF_TBL_ID`, `CTF_STR_TBL_ID_0`, `CTF_STR_TBL_ID_1`, and `CTF_REF_ENCODE`.
- Type records: `struct ctf_short_type` and `struct ctf_full_type`, selected by whether size fits in 16 bits.
- Type info macros: `CTF_GET_KIND`, `CTF_GET_VLEN`, `CTF_ISROOT`, and `CTF_INFO_ENCODE`.
- Type kind constants cover integer, float, pointer, array, function, struct, union, enum, forward declaration, typedef, and qualifiers.
- Payload records include `struct ctf_enum`, `struct ctf_array`, `struct ctf_short_member`, and `struct ctf_full_member`.

## Control Flow
This header has no runtime control flow. Loader code reads raw records using these structures and macros, while encoder code writes records with matching layout decisions. Struct/union member representation switches at `CTF_SHORT_MEMBER_LIMIT`: small aggregate offsets use `ctf_short_member`; larger aggregates use `ctf_full_member`.

## Dependencies
The header depends only on `<stdint.h>` and the CTF binary format expectations implemented by project CTF helpers.

## Integration Points
`ctf_loader.c` uses these definitions to parse headers, type records, array/function/member records, and kind/vlen fields. `ctf_encoder.c` uses kind constants and `CTF_SHORT_MEMBER_LIMIT` while emitting CTF types and members through `libctf` helpers.

## Risks
The structures assume the surrounding CTF helper layer handles endianness through `ctf__get16`/`ctf__get32`; direct field access in portable code would be risky. Format constants must match the producer/consumer CTF implementation exactly. The comment in `ctf_header` contains a minor wording issue but the field semantics are clear.

## Test/Build Signals
Compile signals are successful inclusion by both CTF loader and encoder. Runtime validation comes from encoding a CTF section and loading it back without offset/kind/member mismatches, including small and large structs crossing `CTF_SHORT_MEMBER_LIMIT`.
