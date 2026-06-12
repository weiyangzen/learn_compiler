# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF535.h

## Purpose

`defBF535.h` defines the system and memory-mapped register interface for ADSP-BF535-compatible Blackfin processors. It provides symbolic constants for the BF535 memory map, system MMR addresses, peripheral DMA register windows, and register bit masks so low-level firmware and libgloss support code can configure hardware without embedding numeric literals.

The file is macro-only and guarded by `_DEF_BF535_H`. It warns when `__ADSPLPBLACKFIN__` is defined, indicating that this header should not be used for newer LP Blackfin-compatible chips. It includes `<defblackfin.h>` for shared core definitions and conditionally suppresses MISRA macro diagnostics under `_MISRA_RULES`.

## Important APIs/Data Structures

The exported interface consists of preprocessor macros:

- Memory-region constants define core MMR and system MMR bases/sizes, L1 data/code/scratch regions, L2 SRAM, PCI configuration/I/O/memory windows, asynchronous memory bank regions, and SDRAM bank bases.
- System MMR address constants cover L2 MISR, PLL/system control, chip ID, system interrupt controller, watchdog, RTC, UART0/UART1, timers 0-2, general-purpose I/O flags, SPORT0/SPORT1, PPI, SPI, external bus control, and DMA-style register windows embedded in UART/SPORT/PPI/SPI blocks.
- BF535-specific naming includes both underscore names and older compact aliases, such as `PLLCTL`, `PLLSTAT`, `LOCKCNT`, `IOCKR`, `WDOGCTL`, `RTCSTAT`, and their underscore equivalents.
- Peripheral register windows use 16-bit-spaced addresses for many registers and split high/low address or counter words, for example `UART0_START_ADDR_HI_RX`, `TIMER0_COUNTER_LO`, and `SPORT0_START_ADDR_LO_TX`.
- Bit-mask macros cover PLL/system fields, interrupt assignment, watchdog and RTC controls, UART status/control bits, timer modes, flag I/O, SPORT configuration, PPI, SPI flags and bit positions, and EBIU async memory timing values for banks 4-7.

No structs, typedefs, enums, inline functions, global variables, or executable definitions are present. All state represented by this header lives in the BF535 hardware.

## Control Flow

The header's flow is preprocessor-only:

1. The include guard prevents duplicate macro definitions.
2. A chip-family warning is emitted if `__ADSPLPBLACKFIN__` suggests the build is targeting an incompatible Blackfin family.
3. `<defblackfin.h>` is included for common core symbols.
4. `_MISRA_RULES` conditionally pushes diagnostics and suppresses the expected macro-substitution rule warning.
5. Macro groups are laid out from broad memory map constants to system MMR addresses, then peripheral bit masks and bit positions.
6. `_MISRA_RULES` diagnostics are popped and the header ends.

There is no runtime control flow. Downstream code creates runtime effects by using these constants in volatile memory accesses or assembly sequences.

## Dependencies

- Depends directly on `<defblackfin.h>`, the shared non-LP Blackfin core definition header.
- Uses compiler preprocessor support for `#warning`.
- Uses ADI-style `#pragma diag` directives when `_MISRA_RULES` is enabled.
- Depends on BF535 hardware documentation for correctness of the register map, bank sizes, DMA windows, and bit encodings.

## Integration Points

`defBF535.h` is consumed by BF535-specific startup code, board support packages, low-level drivers, and tests that need the original BF535 register layout. It integrates with libgloss by supplying target-specific constants beneath the common Blackfin include directory.

The header is intentionally distinct from the BF534/BF536/BF537-style LP headers. Its warning and use of `<defblackfin.h>` signal that it belongs to an older compatibility line, so target-selection code must avoid mixing it with LP Blackfin device headers.

## Risks

- Including this header for an LP Blackfin or another BF53x variant can silently produce incorrect hardware accesses after the compile-time warning.
- The final include-guard comment says `__DEF_BF535_H` while the actual guard is `_DEF_BF535_H`; this is only a comment mismatch but can mislead maintainers.
- Short and legacy aliases increase macro-collision risk, especially names like `LOCKCNT`, `IOCKR`, and bank/timing constants.
- Address spacing differs from newer BF53x headers: many BF535 registers are halfword-addressed or split into high/low words. Porting code by name alone can cause width and alignment bugs.
- PCI and memory-bank constants are fixed hardware assumptions; incorrect linker scripts or memory tests could fail if they rely on these without checking the actual board configuration.
- Host builds can verify macro expansion but cannot prove that the hardware constants are correct.

## Test/Build Signals

Relevant validation signals include:

- Preprocess and compile a minimal BF535-targeted file that includes `defBF535.h` and accesses representative macros from memory map, PLL, UART, timer, SPORT, SPI, and EBIU groups.
- Compile with `__ADSPLPBLACKFIN__` deliberately enabled to confirm the compatibility warning remains visible.
- Compile with `_MISRA_RULES` under the intended ADI-compatible toolchain to verify diagnostic push/pop handling.
- Build any BF535 board support, simulator, or libgloss target that initializes UART, timers, external memory, and interrupt masks.
- For changes, compare macro values with the BF535 hardware reference and existing BF535 assembly/C startup code, because automated C tests cannot detect a plausible but wrong register address.
