# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1947.rs

## Purpose
validates generation of multi-storage C bitfields in `V56AMDY`, including u8/u16 aliases, two independent bitfield units, and concrete layout assertions.

## Important APIs/Data Structures
`__BindgenBitfieldUnit<Storage>`, `U8`, `U16`, `V56AMDY`, accessor/setter pairs for `MADZ`, `MAI0`, `MAI1`, `MAI2`, `MATH`, `MATE`, `MATW`, `MASW`, `MABW`, and `MAXN`.

## Control Flow
bitfield reads and writes flow through endian-aware helper methods, typed accessors transmute masked integer values, and `new_bitfield_1`/`new_bitfield_2` populate storage units before embedding them in `V56AMDY`.

## Dependencies
depends only on `std`/`core` memory, pointer, offset, and C integer APIs; no project-local modules are imported.

## Integration Points
snapshot integrates with bindgen expectation tests by preserving field offsets, alignment, and generated accessor names for a C struct containing packed bitfields.

## Risks
risks concentrate around endian handling, unsafe raw pointer accessors, 64-bit masking, and layout drift if bindgen changes bitfield storage sizing.

## Test/Build Signals
compile-time `const` layout checks assert size 8, alignment 2, and offsets for `MADK`, `MABR`, and `_rB_`; successful compilation is the main signal.
