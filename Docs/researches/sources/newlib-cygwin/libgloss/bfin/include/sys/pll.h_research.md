# Research: sources/newlib-cygwin/libgloss/bfin/include/sys/pll.h

## Purpose

`sys/pll.h` exposes startup and runtime interfaces for Blackfin PLL/clock control. It lets startup code decide whether to leave PLL rates alone or set maximum startup rates, and it declares LP Blackfin clock-setting functions.

## Important APIs/Data Structures

- `NO_STARTUP_SET` and `MAX_IN_STARTUP` are numeric constants for startup PLL policy.
- `enum clkctrl_t` names those policies as `no_startup_set` and `max_in_startup`.
- `extern enum clkctrl_t __clk_ctrl` is the runtime-library control variable used by CRT startup to decide whether to set PLL rates.
- On `__ADSPLPBLACKFIN__`, `pll_set_system_clocks(int _csel, int _ssel)` sets CSEL/SSEL bits in `PLL_DIV`.
- On `__ADSPLPBLACKFIN__`, `pll_set_system_vco(int _msel, int _df, int _lockcnt)` sets MSEL/DF in `PLL_CTL` and LOCKCNT in `PLL_LOCKCNT`.

## Control Flow

Compile-time flow separates assembler from C/C++ users. C/C++ builds get the enum, external variable, C++ linkage guards, and LP-only function prototypes. Assembly sees only constants and guards. The function behavior is declared but not implemented in this file.

## Dependencies

The header depends on `__ASSEMBLER__` to hide C declarations from assembly and on `__ADSPLPBLACKFIN__` to expose the PLL function prototypes. It uses `_MISRA_RULES` only for diagnostic suppression.

## Integration Points

CRT startup reads `__clk_ctrl` to decide whether to configure clocks before calling program code. LP Blackfin runtime or board-support code can call the declared PLL helpers to adjust divider and VCO configuration through hardware PLL registers.

## Risks

PLL configuration is hardware-sensitive: invalid divider, multiplier, DF, or lock-count values can destabilize clocks or fail with `-1`. Because `__clk_ctrl` is an external policy variable, duplicate or inconsistent definitions can change startup behavior. Non-LP builds do not see the function prototypes, so code must guard calls by target.

## Test/Build Signals

Build tests should compile C, C++, and assembler users of the header. LP builds should see the two PLL prototypes; non-LP builds should not. Runtime validation on target hardware should check both default `no_startup_set` behavior and `max_in_startup`, plus error returns for invalid clock parameters.
