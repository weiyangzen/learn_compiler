# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strcmp-stub.c

Purpose: Selects generic newlib `strcmp` for ARC size/RF16 configurations.

Important APIs/data structures: Includes `../../string/strcmp.c` when active; otherwise emits no symbol and expects an assembly variant.

Control flow: Pure preprocessor dispatch based on `__OPTIMIZE_SIZE__`, `PREFER_SIZE_OVER_SPEED`, or `__ARC_RF16__`.

Dependencies: Depends on generic `strcmp.c` and the same selection macros used by ARC assembly files.

Integration points: Works with `strcmp.S` and `strcmp-archs.S` to ensure exactly one `strcmp` implementation is present.

Risks: Misaligned guards between C stub and assembly can break linking.

Test/build signals: Size/RF16 ARC builds should link with generic string code and pass `strcmp` conformance tests.
