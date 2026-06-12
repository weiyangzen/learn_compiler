# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF607.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7c562487e890_0001: lines 1-2634
- chunk_f63ccfc5e053_0002: lines 2635-5345
- chunk_01d8ac141567_0003: lines 5346-8120
- chunk_a65fb0f7697b_0004: lines 8121-10946
- chunk_c410d03f00f0_0005: lines 10947-13775
- chunk_f8bd4976431d_0006: lines 13776-16795
- chunk_3e061390200c_0007: lines 16796-17724

## Synthesized Findings

### chunk_7c562487e890_0001 lines 1-2634

# Chunk Research: chunk_7c562487e890_0001

Source: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`
Line range: 1-2634

## Scope

This chunk is the opening slice of the generated Analog Devices ADSP-BF607 register-definition header. It establishes the file guard, MISRA diagnostic suppression around function-like macros, the `_ADI_MSK(mask, type)` helper used by nearly every mask constant, the generated-header marker, and the feature-presence macros for BF607 MMR modules. It then defines register addresses and bitfield constants for the core register-file status/configuration area and the early system MMR blocks: CNT0, RSI0, CAN0, LP0-LP3, and the start of TIMER0.

The chunk is declarative preprocessor data. It exports no functions, structs, typedefs, or storage, and it performs no runtime register access itself.

## APIs And Entry Points

- Header contract:
  - `_DEF_BF607_H` is the include guard for the full file.
  - `__ADI_GENERATED_DEF_HEADERS__` is defined to `1` if no earlier ADI generated-def header has set it.
  - `_ADI_MSK(mask, type)` returns raw literals for assembly (`_LANGUAGE_ASM` or `__ASSEMBLER__`) and typed casts for C/C++ users.
  - `_MISRA_RULES` gates compiler diagnostic pragmas suppressing MISRA warnings for ADI's generated function-like and token-operator macro style.
- Module availability macros:
  - `__ADI_HAS_*__` macros advertise BF607 hardware module presence, including SYS, SIMENV, CNT, RSI, CAN, LP, TIMER, CRC, TWI, UART, PORT, PADS, PINT, SMC, WDOG, EPPI, PWM, VID, SWU, SDU, EMAC, SPORT, SPI, DMA, ACM, DMC, SCB, L2CTL, SEC, TRU, RCU, SPU, CGU, DPM, EFS, USB, L1DM, L1IM, ICU, TMR, DBG, TB, WP, and PF.
- Register-file bitfield macros:
  - `ASTAT` exposes arithmetic status bits for overflow, sticky overflow, carry, rounding mode, quotient, condition code, negative, and zero flags.
  - `LT` exposes loop-top address and LSB fields.
  - `SEQSTAT` exposes hardware/error/reset/parity/exception-cause fields plus `ENUM_SEQSTAT_*` exception cause values.
  - `SYSCFG` exposes self-nesting interrupt enable, cycle-counter enable, and supervisor single-step bits.
- CNT0/CNT API surface:
  - `REG_CNT0_*` maps the counter block registers at `0xFFC00400` through `0xFFC0041C`.
  - `CNT_CFG`, `CNT_IMSK`, `CNT_STAT`, `CNT_CMD`, and `CNT_DEBNCE` define 16-bit fields, masks, and enum-style values for counter mode, boundary behavior, pin polarity, debounce, interrupt masking/status, write-one command operations, and debounce prescale.
- RSI0/RSI API surface:
  - `REG_RSI0_*` maps SD/MMC/CE-ATA style control, command, response, data, status, FIFO, boot timing, configuration, read-wait, and PID registers in the `0xFFC00604` to `0xFFC006DC` range.
  - `RSI_CTL`, `RSI_CMD`, `RSI_RESP_CMD`, `RSI_DATA_CTL`, `RSI_XFRSTAT`, `RSI_XFRSTAT_CLR`, `RSI_XFR_IMSK0`, `RSI_XFR_IMSK1`, `RSI_FIFO_CNT`, `RSI_CEATA`, `RSI_BLKSZ`, `RSI_STAT0`, `RSI_IMSK0`, `RSI_CFG`, `RSI_RD_WAIT`, and `RSI_PID0` through `RSI_PID3` define bus width, clock divider, command flags, response type, data transfer direction/mode, transfer-status bits, exception bits, interrupt masks, boot/CE-ATA controls, FIFO count, card detect/read-wait, and peripheral IDs.
- CAN0/CAN API surface:
  - `REG_CAN0_*` maps mailbox control/status registers, CAN control/status/error registers, acceptance masks, and 32 mailbox register groups under `0xFFC00A00` through `0xFFC00FFC`.
  - Mailbox register macros are grouped by bank and field: `MC`, `MD`, `TRS`, `TRR`, `TA`, `AA`, `RMP`, `RML`, `MBTIF`, `MBRIF`, `MBIM`, `RFH`, `OPSS`, then per-mailbox data words, length, timestamp, and ID registers.
  - Shared `CAN_*` bitfield macros cover two 16-mailbox banks, clock divider, timing segments, debug mode, status, error counters, global interrupt status/mask/flag, master control, pending interrupts, temporary mailbox disable, error warning/status, universal counter configuration, and mailbox length/ID fields.
- Link Port API surface:
  - `REG_LP0_*` through `REG_LP3_*` map four similar link-port instances at `0xFFC01000`, `0xFFC01100`, `0xFFC01200`, and `0xFFC01300`.
  - Shared `LP_CTL`, `LP_STAT`, and `LP_DIV` macros define enable, transfer direction, interrupt masks, bus/FIFO/status flags, and divisor value.
- TIMER0/TIMER API surface visible in this chunk:
  - `REG_TIMER0_*` maps revision, run/run-set/run-clear, stop configuration, interrupt mask/latch, trigger, error, broadcast, and eight timer channel CFG/CNT/PER/WID/DLY register sets starting at `0xFFC01400`.
  - The chunk begins shared `TIMER_*` bitfield definitions for `TIMER_REVID`, `TIMER_RUN`, `TIMER_RUN_SET`, and starts `TIMER_RUN_CLR` before the line-range boundary.

## Control Flow

- There is no runtime control flow. Consumers include this header and use its macros in register access expressions elsewhere.
- Compile-time control flow is limited to:
  - The include guard, which prevents duplicate macro definition in one translation unit.
  - MISRA-specific diagnostic push/suppress/pop when `_MISRA_RULES` is defined.
  - The `_ADI_MSK` assembly-vs-C/C++ branch, which avoids typed casts in assembler input while preserving explicit integer widths for C/C++ constants.
  - The `__ADI_GENERATED_DEF_HEADERS__` default definition branch.
- The file's organization is regular and generated: each register field usually has `BITP_*` position constants, `BITM_*` mask constants, and sometimes `ENUM_*` named values for accepted field settings.

## State And Data Model

- Persistent state is hardware state external to this header. The macros describe memory-mapped registers and bit encodings; they do not allocate or mutate program state.
- Register-address macros use numeric physical/system MMR addresses, mostly in the `0xFFC0....` range for this chunk.
- Bit-position macros are untyped decimal integer constants intended for shifts or field extraction.
- Bit-mask macros are wrapped in `_ADI_MSK(..., uint16_t)` or `_ADI_MSK(..., uint32_t)` to encode the register width expected by ADI's generated headers.
- Enum-style macros are not C `enum`s. They are named mask values for writing or comparing encoded fields, usually including a zero-valued default and one or more nonzero alternatives.
- Several register groups model indexed hardware with repetitive names rather than array abstractions:
  - CAN mailboxes `MB00` through `MB31`, with each mailbox occupying a `0x20` byte stride and per-field offsets.
  - TIMER channels `TMR0` through `TMR7`, with each channel occupying a `0x20` byte stride for CFG/CNT/PER/WID/DLY.
  - Link ports `LP0` through `LP3`, with each instance at a `0x100` byte stride.

## Dependencies

- C/C++ use depends on fixed-width integer type names `uint16_t` and `uint32_t` being visible before these typed mask macros are expanded. This header itself does not include `<stdint.h>` in this chunk.
- Assembly use depends on `_LANGUAGE_ASM` or `__ASSEMBLER__` being set so `_ADI_MSK` does not emit C casts.
- The MISRA pragmas depend on an ADI-compatible compiler accepting `#pragma diag(...)`; they are gated by `_MISRA_RULES`.
- Semantic correctness depends on the BF607 hardware manual / ADI generator data matching these addresses and masks. The source banner identifies it as auto-generated for `BF60X_TOOLS_CCES_1_0_1` dated `06-07-2012`.
- Downstream code is expected to provide volatile memory access helpers or direct pointer/register access patterns; this chunk only supplies symbolic constants.

## Risks And Edge Cases

- Including this header from C/C++ without `uint16_t` and `uint32_t` definitions can fail once any `BITM_*` or `ENUM_*` macro is expanded.
- `_ADI_MSK` is intentionally different in assembler versus C/C++; parsers or generators that compare macro text across language modes should account for cast elision.
- `ENUM_*` names are preprocessor macros, not scoped enum constants, so name collisions are possible in large low-level codebases.
- Zero-valued enum macros are semantically meaningful but disappear under simple bitwise OR accumulation; code must use the companion `BITM_*` mask when replacing multi-bit fields.
- Hardware side effects are not encoded in the macro names. Some mapped registers are status-clear, write-one command, interrupt latch, FIFO, or alias registers; treating all `REG_*` addresses as ordinary read/write memory can acknowledge interrupts, clear status, trigger transfers, or discard data.
- Register-width assumptions matter. Many masks are typed as `uint16_t` even though addresses are word-aligned; consumers must use the access width required by the hardware/register definition rather than inferring width only from address alignment.
- The CAN address surface is highly repetitive. Mechanical users should derive mailbox offsets carefully because low/high acceptance masks are interleaved, while mailbox data/length/timestamp/ID fields are grouped by field across mailbox indices in this header.
- The chunk ends inside the `TIMER_RUN_CLR` definition block; any report or generated index based only on this chunk has incomplete timer bitfield coverage.

## Unresolved Cross-Chunk References

- The rest of `TIMER_RUN_CLR` and subsequent TIMER shared bitfields are outside this chunk, as are the later TIMER, CRC, TWI, UART, PORT, DMA, memory-map, interrupt, and trigger definitions in the full file.
- The closing include-guard `#endif` is outside this chunk.
- Any volatile register accessor macros, device structs, startup code, interrupt handlers, or drivers that consume these definitions are outside this chunk.
- The authoritative interpretation of reserved bits, read/write side effects, reset values, and access widths is not present in this header slice; those details require later ADI headers or the BF607 hardware reference.
- The module-presence macros advertise many blocks whose actual register definitions begin after line 2634, so a merged per-file report must reconcile the advertised modules with the later sections.


### chunk_f63ccfc5e053_0002 lines 2635-5345

# Chunk Research: chunk_f63ccfc5e053_0002

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`
Line range: 2635-5345

## Scope

This chunk is a generated-style hardware definition slice for the ADSP-BF607 Blackfin header. It contains C preprocessor constants only: no functions, structs, runtime branches, storage definitions, include directives, or include-guard boundaries are visible in this range.

The visible API is a register and bitfield macro surface. Register address macros use `REG_*` names, bit-position macros use `BITP_*`, bit-mask macros use `BITM_*`, and value macros use `ENUM_*`. All masks are expressed through `_ADI_MSK(...)`, which is defined earlier in the file and casts or preserves literal masks depending on assembly/MISRA preprocessing context.

The chunk starts inside the timer block and ends inside the pin-interrupt pin-state block, so both ends are partial views of larger generated sections.

## APIs And Data Defined

The chunk exports the tail of the timer module's shared register field definitions:

- `TIMER_RUN_CLR` tail entries for timer clear aliases are visible at the opening boundary.
- `TIMER_STOP_CFG`, `TIMER_STOP_CFG_SET`, and `TIMER_STOP_CFG_CLR` provide per-timer stop-mode bit positions and masks for timers 0-7.
- `TIMER_DATA_IMSK`, `TIMER_STAT_IMSK`, `TIMER_TRG_MSK`, `TIMER_TRG_IE`, `TIMER_DATA_ILAT`, and `TIMER_STAT_ILAT` provide one-bit-per-timer interrupt mask, trigger, and latch macros.
- `TIMER_ERR_TYPE` defines two-bit error fields for timers 0-7, with enumerated no-error, counter-overflow, period-programming, and width/delay-programming error values for each timer.
- `TIMER_TMR_CFG` defines a 16-bit timer configuration register layout: emulation run, broadcast period/width/delay enables, output disable, timer input select, clock select, polarity response, slave trigger response, interrupt mode, and timer mode enumerations including idle, width capture, PWM, external clock, pin interrupt, and watchdog modes.

It then defines complete register address blocks and common bitfield layouts for several system peripherals:

- CRC0 and CRC1 register addresses: `CTL`, data count and reload, compare, fill value, data FIFO, interrupt enable/set/clear, polynomial, status, captured data count, final/current results, and revision ID. Shared CRC bitfields cover mirroring, FIFO data select, byte/word/bit transformations, stall behavior, auto-clear mode, operation mode, block enable, interrupt enable/set/clear bits, status flags, and revision nibbles.
- TWI0 and TWI1 register addresses: clock divider, control, slave control/status/address, master control/status/address, interrupt status/mask, FIFO control/status, and 8/16-bit TX/RX data registers. Shared TWI bitfields cover SCL high/low timing, SCCB compatibility, enable/prescale, slave ACK/general-call/data-valid controls, master override/count/restart/stop/fast/direction/enable controls, bus/error/status indicators, interrupt status/mask bits, FIFO flush/interrupt thresholds, and 8-bit data values.
- UART0 and UART1 register addresses: revision ID, control, status, scratch, clock, interrupt mask/set/clear, receive/transmit buffers, transmit address/insert pulse, shift registers, and TX/RX counters. Shared UART bitfields cover flow control, IrDA polarity, break and forced error injection, parity/stop/word length/mode/loopback/enables, status/error/FIFO indications, divisor configuration, interrupt enables, and data/counter payload fields.
- PORTA through PORTG register addresses: function enable/set/clear, data/set/clear/toggle, direction/set/clear, input enable/set/clear, multiplexer, polarity/set/clear, lock, and revision ID. Shared port bitfields expose 16 GPIO bits for function enable, data, direction, input enable, polarity, set/clear/toggle aliases, two-bit mux fields for pins 0-15, lock controls, and revision fields.
- PADS0 register addresses and shared bitfields: EMAC/PTP clock source selection, TWI voltage selection, and port hysteresis controls.
- PINT0 through PINT5 register addresses: mask set/clear, request, assign, edge set/clear, invert set/clear, pin state, and latch. Shared PINT bitfields cover 32 pin-interrupt bits for mask/request/edge/invert/pin-state style registers and byte mapping fields for `PINT_ASSIGN`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow only in consumers that include this header and use these constants to configure or poll memory-mapped hardware.

Typical consuming flow is:

1. Firmware, runtime, board-support, or low-level driver code includes `defBF607.h`.
2. Code writes to `REG_*` addresses through Blackfin MMIO access helpers or assembly, constructing values with the matching `BITM_*` masks and `ENUM_*` value constants.
3. Code reads status registers and tests `BITM_*` masks or shifts by `BITP_*` positions to branch on hardware state such as UART errors, TWI transfer status, CRC compare results, timer latch/error state, GPIO pin state, or PINT requests.

Set/clear/toggle aliases visible in this range are an important control-flow simplifier for callers: instead of read-modify-write sequences, code can write a mask to dedicated alias registers such as `*_SET`, `*_CLR`, or `*_TGL` when the hardware supports atomic bit updates.

## State And Data Effects

The chunk itself declares no storage and performs no reads or writes. Its constants describe mutable hardware state in the BF607 system MMR region:

- Timer macros govern per-timer run/stop behavior, data/status interrupts, trigger routing, interrupt latches, error decoding, and timer mode configuration.
- CRC macros describe state for two CRC engines, including feed/count registers, polynomial/result/compare state, data FIFO behavior, interrupt enables, and ready/error flags.
- TWI macros describe two I2C-like controllers with separate master/slave state machines, FIFO state, transfer direction/count, bus-sense lines, transfer-complete/error interrupts, and data registers.
- UART macros describe two serial ports with mode configuration, flow control, line status, interrupt masking, buffers, shift-register visibility, and TX/RX counters.
- PORT and PADS macros describe GPIO/peripheral muxing, pin data, direction, input enable, polarity, lock state, pad voltage, pad hysteresis, and EMAC/PTP clock source selection.
- PINT macros describe six pin-interrupt blocks, each with interrupt mask, pending request, input assignment, edge/level selection, polarity inversion, pin state, and latch registers.

Because the data is compile-time metadata, the direct local failure mode is compile-time macro misuse. The practical runtime failure mode is hardware misconfiguration: a wrong address, shift, mask, or enum value could enable the wrong peripheral function, acknowledge the wrong interrupt, program an invalid serial mode, or select the wrong pin behavior.

## Dependencies

- `_ADI_MSK(mask, type)` is required by every `BITM_*` and `ENUM_*` macro in this chunk. Its definition is outside the chunk near the top of the header and changes behavior for assembly versus C compilation contexts.
- The mask casts reference `uint16_t` and `uint32_t`; consumers must compile this header in an environment where those types are available as intended by the surrounding newlib/libgloss Blackfin headers.
- The address constants assume the BF607 system MMR map. They are useful only with the platform's MMIO access conventions and the processor memory map defined elsewhere in `defBF607.h`.
- Register families in this chunk depend on earlier module-presence macros such as `__ADI_HAS_TIMER__`, `__ADI_HAS_CRC__`, `__ADI_HAS_TWI__`, `__ADI_HAS_UART__`, `__ADI_HAS_PORT__`, `__ADI_HAS_PADS__`, and `__ADI_HAS_PINT__`, which are outside this chunk.
- Peripheral-function correctness depends on cross-module coordination not visible here: PORT mux and PADS settings must match TWI/UART/EMAC/PINT uses, interrupt controller routing must match peripheral interrupt masks, and timer/PINT trigger interactions depend on trigger-routing definitions outside this range.

## Risks And Invariants

- Numeric fidelity is the main invariant. These macros are hardware ABI data; changing a literal address, shift, mask, or enum value can silently program the wrong hardware field.
- Macro names are part of the public API. Existing C and assembly code may use exact generated spellings such as `BITM_UART_CTL_WLS`, `ENUM_TWI_MSTRCTL_RX`, or `REG_PORTA_FER`; renaming breaks source compatibility even when values are unchanged.
- Width fidelity matters. Many timer and TWI masks are cast as `uint16_t`, while CRC, UART, PORT, PADS, and PINT masks are commonly `uint32_t`; using the wrong access width in consumers can truncate fields or touch reserved bits.
- Repeated instance layouts must stay aligned. CRC0/1, TWI0/1, UART0/1, PORTA-G, and PINT0-5 share field macros while their `REG_*` base addresses differ by regular offsets; copy/paste or generation drift would compile but target the wrong peripheral instance.
- Set/clear/toggle alias registers should not be treated as ordinary read/write state registers by consumers. Their intended behavior is write-mask side effects.
- Some comments appear generic or mechanically copied, for example PORT data toggle comments mentioning input-enable toggle. Consumers should trust the macro names and hardware manual over generated comments when semantics are ambiguous.
- The chunk is boundary-partial: local analysis cannot prove completeness for `TIMER_RUN_CLR` or `PINT_PINSTATE` because their first or final entries are outside the requested line range.

## Unresolved Cross-Chunk References

- Lines before 2635 contain the beginning of `TIMER_RUN_CLR`, including at least the heading and the `TMR00` bit-position entry. This chunk starts at `BITP_TIMER_RUN_CLR_TMR01`, so a merged report must combine it with the previous chunk for the complete run-clear alias description.
- Earlier timer register address definitions and earlier timer field groups are outside this chunk. This range only finishes part of the timer field API.
- Lines after 5345 complete `PINT_PINSTATE`, including the remaining low-numbered masks for pin interrupts 13 down to 0, and likely continue into `PINT_LATCH` or later PINT fields. This chunk ends before the visible pin-state block is complete.
- The include guard, file generator metadata, `_ADI_MSK` definition, module availability macros, core/system register definitions, memory map, interrupt IDs, and later peripheral modules are outside this range.
- Actual users of these macros are not visible in the chunk. Any final per-file research should correlate these definitions with Blackfin startup, interrupt, GPIO, serial, timer, and board-support code elsewhere in `libgloss` or downstream applications.


### chunk_01d8ac141567_0003 lines 5346-8120

# Chunk Research: chunk_01d8ac141567_0003

Source: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`
Line range: 5346-8120

## Scope

This chunk is a generated-style BF607 hardware definition segment. It contains only preprocessor definitions: memory-mapped register addresses, bit positions, bit masks, and enumerated field values. There are no C functions, data objects, includes, or executable statements in this line range.

The slice begins in the tail of the pin interrupt controller definitions, covers several complete peripheral definition families, and ends inside the Ethernet MAC MMC transmit interrupt-mask field table.

## APIs And Macro Surface

The exposed API is macro-only:

- `REG_*` macros map peripheral registers to absolute MMIO addresses.
- `BITP_*` macros expose bit positions for register fields.
- `BITM_*` macros expose typed bit masks through `_ADI_MSK(..., uint32_t)`.
- `ENUM_*` macros expose named field encodings for multi-bit register fields.

The main peripheral families visible in this chunk are:

- `PINT_LATCH`: latch bits for pin interrupt inputs `PIQ0` through `PIQ31`. The preceding `PINT_PINSTATE` section starts before this chunk, so this chunk begins at the final `BITM_PINT_PINSTATE_*` definitions before introducing the latch table.
- `SMC0` and generic `SMC_*`: static memory controller register addresses and common bank-control/timing/extended-timing bitfields for banks 0 through 3.
- `WDOG0`, `WDOG1`, and `WDOG_CTL`: watchdog control, count, and status register addresses plus enable/reset-option fields.
- `EPPI0`, `EPPI1`, `EPPI2`, and generic `EPPI_*`: enhanced parallel peripheral interface register maps and common status, count, delay, control, frame-sync, interrupt-mask, clipping, and secondary-control fields.
- `PWM0`, `PWM1`, and generic `PWM_*`: pulse-width modulator register maps and common global control, channel config, trip config, status, interrupt mask/latch, chop, timer, delay, duty, and per-channel control fields.
- `VID0` and `VID_CONN`: video subsystem connection routing bits for PPI transmit and broadcast paths.
- `SWU0` through `SWU6` and generic `SWU_*`: system watchpoint unit register maps for global control/status and four watchpoint slots per unit, with address, ID, count, target bandwidth, history, and current bandwidth fields.
- `SDU0` and generic `SDU_*`: system debug unit ID, control, status, memory-access control, message, and group-halt fields.
- `EMAC0`, `EMAC1`, and generic `EMAC_*`: Ethernet MAC register maps for MAC configuration/filtering, SMI, flow control, VLAN, debug, interrupt status/mask, MAC address, MMC counters, IPC checksum counters, timestamping, and DMA registers. The generic bitfield coverage starts at `EMAC_MACCFG` and reaches `EMAC_MMC_TXIMSK`, where this chunk ends before the transmit interrupt-mask section is complete.

The chunk contains 2094 `#define` directives. Register-address macros include duplicated layout patterns for multiple instances, especially EPPI0-2, PWM0-1, SWU0-6, and EMAC0-1.

## Control Flow

There is no runtime control flow in this chunk. All behavior is deferred to code that includes this header and uses the macros to form MMIO reads/writes or bit manipulations.

The implicit hardware-control flow encoded by the macros is:

- Software selects a `REG_*` address for a peripheral instance.
- Software composes values using `BITM_*`, `BITP_*`, and `ENUM_*`.
- Writes to control/mask/latch registers change peripheral state, enable interrupts, acknowledge latches, configure routing, or initiate hardware actions.
- Reads from status/counter/debug registers observe hardware state.

## State And Side Effects

Although the header itself has no storage, most macros name mutable hardware state:

- `SMC_*` control/timing fields affect external static-memory transactions, including bank enable, access mode, ready/abort behavior, burst settings, and read/write timing.
- `WDOG_CTL` can enable watchdog operation and configure watchdog reset behavior; misuse can reset or halt the target.
- `EPPI_*` fields configure video/parallel transfer direction, clocking, frame syncs, packing/swapping/skipping, data length, FIFO/error reporting, clipping, and interrupt masks.
- `PWM_*` fields control global PWM enable, synchronization, software trip, channel reference timers, output polarity, chopping, trip handling, interrupt latches, timer periods, delays, duty cycles, and channel output disable/override behavior.
- `VID_CONN` routes PPI transmit/broadcast connections inside the video subsystem.
- `SWU_*` fields enable and configure watchpoint/bandwidth monitoring. Status fields report matches, interrupts, over/under-bandwidth events, and address errors.
- `SDU_*` fields expose debug/security/reset/halt status and controls for system debug, memory-access proxy operations, message set/clear state, and group halt control.
- `EMAC_*` fields configure MAC transmit/receive operation, frame filtering, SMI/MDIO access, flow control, VLAN tag handling, debug FIFO state, high-level interrupt reporting, MMC counter behavior, MMC Rx/Tx interrupt events, and MMC interrupt masks.

The macros do not encode access width, volatile semantics, read-clear/write-one-clear behavior, reset values, or required ordering. Those semantics must come from adjacent headers, startup code, device manuals, or caller conventions.

## Dependencies

This chunk depends on definitions outside the line range:

- `_ADI_MSK` must be defined elsewhere and is used by every `BITM_*` mask macro.
- `uint32_t` must be visible before using the mask macros; this likely comes from an earlier include or from the translation unit including this header.
- Register consumers need a separate MMIO access mechanism. This file only provides integer addresses, not typed volatile lvalues.
- Peripheral semantics depend on the BF607 hardware manual and on surrounding header sections for fields split across chunk boundaries.

Naming dependencies are also important:

- Generic field names such as `BITM_PWM_CTL_GLOBEN` are shared by `REG_PWM0_*` and `REG_PWM1_*`; the caller chooses the instance by selecting the matching `REG_PWMn_*` address.
- Generic `EMAC_*` bitfields apply to both `REG_EMAC0_*` and `REG_EMAC1_*`.
- Generic `SWU_*` bitfields apply to all `REG_SWU0_*` through `REG_SWU6_*` instances.

## Risks

- Absolute addresses are hard-coded. Any silicon revision, memory-map variant, or wrong target selection will produce silent MMIO accesses to the wrong location.
- The chunk mixes instance register maps and generic bitfield definitions. Callers must pair the correct generic field family with the correct register; the preprocessor cannot enforce that.
- Multi-bit fields need shifting with `BITP_*` and masking with `BITM_*`. Using raw `ENUM_*` values without the documented shift pattern can produce incorrect register values.
- Some fields trigger hardware actions rather than passive configuration, such as watchdog enable/reset behavior, PWM software trip, SDU reset/halt/message control, interrupt latch handling, SMI operations, and EMAC DMA poll registers.
- Read/modify/write sequences can be unsafe for status, latch, interrupt, and counter registers if the underlying hardware uses write-one-clear, read-clear, or asynchronously updated bits.
- The line range ends in the middle of `EMAC_MMC_TXIMSK`: only the `BITP_EMAC_MMC_TXIMSK_*` definitions and initial `BITM_*` definitions through `OCTCNTGB` are visible in this chunk. The rest of the transmit interrupt-mask macros, if present, are in the next chunk.
- Several generated comments contain spelling/case inconsistencies such as `FLow`, `Auxilary`, `Deffered`, and `Exess`. These are documentation quality issues, but they can also indicate that names/comments should be verified against the vendor source before relying on comment text.

## Unresolved Cross-Chunk References

- The beginning of the `PINT_PINSTATE` section is before line 5346; this chunk only sees its final mask definitions before `PINT_LATCH`.
- Any earlier file prologue, include guards, base typedefs, `_ADI_MSK`, and `uint32_t` availability are outside this chunk.
- Full field enumerations for the visible peripherals may begin before or continue after this chunk; this report only covers encodings visible in lines 5346-8120.
- The `EMAC_MMC_TXIMSK` section continues after line 8120, so the full transmit MMC interrupt-mask API must be merged with the next chunk.
- Later EMAC definitions for IPC checksum interrupt masks/events, timestamp registers, DMA operation/status, and remaining DMA bitfields are not visible here even though their register addresses are.



### chunk_a65fb0f7697b_0004 lines 8121-10946

# Chunk Research: chunk_a65fb0f7697b_0004

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`  
Line range: 8121-10946

## Scope

This chunk is a generated-style BF607 hardware register definition slice. It contains preprocessor constants only: register addresses, bit positions, bit masks, and enumerated field values for the tail of EMAC definitions, SPORT0-2, SPI0-1, DMA0-46, common DMA fields, and the beginning of ACM0 register addresses.

Within this range there are about 2,205 `#define` entries: 933 `REG_*` address aliases, 444 `BITP_*` bit-position aliases, 449 `BITM_*` masks, and 379 `ENUM_*` field values. There are no C functions, types, storage objects, inline assembly blocks, or conditional compilation blocks visible in the chunk.

## APIs And Data Defined

- EMAC continuation: line 8121 starts inside `EMAC_MMC_TXIMSK`, so the chunk inherits that register section from the previous slice. It then defines full `EMAC_IPC_RXIMSK`, `EMAC_IPC_RXINT`, `EMAC_TM_*`, and `EMAC_DMA_*` bitfield APIs.
- EMAC IPC receive counters expose masks and interrupt latches for IPv4/IPv6, UDP, TCP, and ICMP good/error frame and octet counters.
- EMAC timestamp definitions expose PTP/time-stamp control fields (`TSENA`, `TSINIT`, `TSUPDT`, `TSTRIG`, protocol filtering, rollover mode), subsecond/nanosecond/target-time fields, timestamp status flags, and PPS control.
- EMAC DMA definitions expose bus mode, status, operating mode, interrupt enable, missed-frame, receive watchdog, and bus-mode status fields. Enumerations model transmit/receive DMA process states, threshold sizes, normal/abnormal interrupt classes, and buffer error conditions.
- SPORT address aliases cover `REG_SPORT0_*`, `REG_SPORT1_*`, and `REG_SPORT2_*` for half SPORT A and B control, divisor, multichannel control, channel-select registers, error/status/control2 registers, and primary/secondary TX/RX data buffers.
- Common SPORT bit APIs define both suffix-specific and generic aliases for half A (`BITP_SPORT_CTL_A_*` plus `BITP_SPORT_CTL_*`, and corresponding masks), while half B has `*_B` bit positions/masks and comments pointing users back to the common `ENUM_SPORT_*` values.
- SPORT enumerations cover primary/secondary FIFO status, data error state, RX/TX direction, secondary channel enable, gated clock, transmit-finish interrupt behavior, frame-sync polarity/timing/source, clock edge/source, I2S versus DSP/multichannel mode, packing, bit order, companding/right-justify data type, multichannel packing DMA, multichannel enable, and control2 clock/frame-sync muxing.
- SPI address aliases cover `REG_SPI0_*` and `REG_SPI1_*` control, RX/TX control, clock/delay, slave-select, word counters/reloads, interrupt mask clear/set, status, interrupt latch/clear, and FIFO data registers.
- SPI bit APIs cover module control (`MIOM`, fast mode, flow control, bit order, word size, MISO, slave-select behavior, clock polarity/phase, open-drain, master/slave, enable), RX/TX FIFO watermarks and data-request thresholds, word-counter enables, transfer initiation, delay/baud/count fields, slave-select inputs/enables, interrupt masks, status flags, and interrupt latch clearing.
- DMA address aliases cover DMA channels 0 through 46. Each channel exposes the same register set: `DSCPTR_NXT`, `ADDRSTART`, `CFG`, `XCNT`, `XMOD`, `YCNT`, `YMOD`, `DSCPTR_CUR`, `DSCPTR_PRV`, `ADDR_CUR`, `STAT`, `XCNT_CUR`, `YCNT_CUR`, `BWLCNT`, `BWLCNT_CUR`, `BWMCNT`, and `BWMCNT_CUR`.
- DMA channel base addresses are grouped, not one contiguous flat block: DMA0-9 begin at `0xFFC41000`, DMA10-12 at `0xFFC05000`, DMA13-20 at `0xFFC07000`, DMA21-28 at `0xFFC09000`, DMA29-32 at `0xFFC0B000`, DMA33-34 at `0xFFC0D000`, DMA35-37 at `0xFFC10000`, DMA38-41 at `0xFFC12000`, and DMA42-46 at `0xFFC14000`.
- Common DMA bit APIs define `DMA_CFG`, `DMA_DSCPTR_PRV`, `DMA_STAT`, `DMA_BWLCNT`, and `DMA_BWLCNT_CUR` fields. Enumerations cover descriptor flow modes, 1D/2D addressing, trigger/interrupt generation, transfer sizes, read/write direction, enable state, FIFO fill, bus widths, run state, and error causes.
- The chunk ends by opening the ACM register section and defining only the first ACM0 address aliases through `REG_ACM0_EVCTL5`; ACM bitfield definitions are outside this range.

## Control Flow

There is no executable control flow in this chunk. The C preprocessor makes these constants available to code that includes `defBF607.h`; all runtime behavior occurs in external code that reads or writes the memory-mapped addresses using these macros.

The hardware control flow implied by the constants is still visible:

- EMAC timestamp state is driven by control bits that initialize, update, trigger, and enable PTP time stamping. Status bits report target-time reached, timestamp overflow, auxiliary snapshot trigger/miss, and target programming errors.
- EMAC DMA operation is controlled by start/stop transmit and receive bits, threshold settings, store-and-forward controls, interrupt enables, and DMA process state fields.
- SPORT operation is configured through paired half-port A/B controls. Code using these definitions enables primary/secondary channels, chooses TX/RX direction, establishes clocks/frame sync, optionally enables multichannel windows, then monitors data and frame-sync error status.
- SPI operation is configured through module control, RX/TX controls, word counters, FIFO thresholds, slave select, and interrupt masks. Status and latch definitions expose the transfer lifecycle: start, FIFO movement, finish, collision, mode fault, underrun/overrun, and urgent watermark events.
- DMA channels are configured by writing descriptor pointers/counts/modifiers and `DMA_CFG`; state is observed in `DMA_STAT`, current descriptor/address/count registers, and bandwidth limit/monitor counters.

## State And Data Effects

- The chunk itself has no mutable C state. Its constants name external memory-mapped peripheral state in the BF607 address space.
- `REG_*` macros are raw numeric addresses, not typed pointers. Callers must apply the correct volatile access mechanism elsewhere; this header does not enforce width, volatility, alignment, or read/write permissions.
- `BITP_*` constants encode shift positions. `BITM_*` constants encode masks using `_ADI_MSK(..., uint32_t)`, so this slice depends on a prior definition of `_ADI_MSK` and availability of `uint32_t`.
- `ENUM_*` constants are pre-shifted field values, usually intended to be ORed into register writes after clearing the associated `BITM_*` field.
- Several status and clear/set registers represent hardware side effects: SPI `IMSK_CLR`, `IMSK_SET`, and `ILAT_CLR`; EMAC/DMA status flags; and DMA current pointer/count registers may be read-only, write-one-to-clear, self-clearing, or hardware-updated depending on the BF607 register semantics. The macro names do not encode those access rules.
- SPORT and SPI definitions duplicate field shapes across instances. The address aliases distinguish hardware instances, while common `BITM_`/`ENUM_` definitions let driver code share register manipulation logic.
- DMA channel addresses share a repeated `0x80` stride inside each local channel group, with per-channel register offsets repeating inside each block. Code can use this regularity, but this header exposes only explicit per-channel macros.

## Dependencies

- Earlier lines of `defBF607.h` must define `_ADI_MSK` and include or otherwise make `uint32_t` available. Every `BITM_*` and `ENUM_*` macro in this chunk depends on that.
- The line range starts mid-`EMAC_MMC_TXIMSK`; the section header and first bit definitions for that register are in the previous chunk.
- Hardware driver code must provide volatile memory-mapped I/O helpers or pointer casts. This header only supplies numeric constants.
- Correct interpretation depends on the Analog Devices BF607 memory map and register reference. The comments provide short descriptions but not full reset values, access modes, ordering requirements, or required programming sequences.
- SPORT half-B comments explicitly reference the common `ENUM_SPORT_*` definitions colocated with half-A definitions in this same chunk.
- SPI `IMSK_CLR`, `IMSK_SET`, `ILAT`, and `ILAT_CLR` comments reference common `ENUM_SPI_*` values from `SPI_IMSK`; consumers must understand that the same bit positions are intentionally reused across related interrupt registers.
- ACM0 register addresses at the end depend on later chunks for ACM bit positions, masks, and enumerations.

## Risks And Invariants

- Address constants are ABI-level hardware contracts. An incorrect `REG_*` value can redirect a driver write to a different peripheral or reserved address.
- The repeated DMA channel block is high-risk for copy/paste or generator errors because the register names are nearly identical while the base address groups change.
- `_ADI_MSK` wrapping makes the mask type explicit, but consumers may still combine these with narrower or signed integer temporaries. Driver code should preserve 32-bit unsigned semantics.
- Some comments contain apparent spelling issues inherited from the source, such as `Auxilary`, `Exess`, `IDP`, and `KeDiscard`. These should not be treated as semantic differences unless cross-checked against the hardware manual.
- `BITP_*`, `BITM_*`, and `ENUM_*` names for related fields are not always perfectly symmetrical. For example, half-A SPORT definitions have both generic and `_A` aliases, while half-B definitions rely on shared `ENUM_SPORT_*` names.
- Register side effects are not visible from these macros. In particular, clear/set/latch/status registers should not be manipulated by generic read-modify-write code without consulting the hardware rules.
- The chunk contains no include guard context. Any generated-report consumer should treat this as part of the larger guarded header rather than a standalone include.
- Line 10946 cuts after `REG_ACM0_EVCTL5`; a per-file report must not infer that the ACM0 register set is complete from this chunk alone.

## Unresolved Cross-Chunk References

- The beginning of `EMAC_MMC_TXIMSK` is before line 8121, so this chunk cannot fully describe that register's field list.
- Earlier file context is needed for the header guard, type includes, `_ADI_MSK`, and any device-family comments or generation provenance.
- Later chunks are needed for the rest of ACM0 and any additional ACM instances or shared ACM bitfield definitions.
- Code that uses these constants is outside this chunk; no local evidence shows which register APIs are actually consumed by newlib/libgloss startup, board support, or device drivers.
- The full hardware access semantics, reset values, reserved-bit behavior, and required write ordering must be resolved from the BF607 hardware reference, not from this header slice.


### chunk_c410d03f00f0_0005 lines 10947-13775

# Chunk Research: chunk_c410d03f00f0_0005

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`
Line range: 10947-13775

## Scope

This chunk is part of a generated Blackfin BF607 hardware definition header. It contains preprocessor APIs for memory-mapped register addresses, bit positions, bit masks, and selected enum values for several SoC blocks: ACM, DMC/DDR, SCB, L2CTL, SEC, TRU, RCU, SPU, CGU, DPM, EFS, and the beginning of USB0. There are no C functions or runtime branches in this range; consumers get symbolic constants for MMIO access and register field construction.

The range begins in the middle of the `ACM0` register address list at `REG_ACM0_EVCTL6` and ends in the middle of `USB_POWER` enum definitions after `ENUM_USB_POWER_NO_SUSPEND`.

## APIs and Macro Surface

- `REG_*` macros map peripheral registers to fixed physical addresses. The largest address groups in this chunk are `SEC0`, `USB0`, `TRU0`, and `SPU0`, with smaller groups for `ACM0`, `DMC0`, `L2CTL0`, `RCU0`, `CGU0`, `DPM0`, and `EFS0`.
- `BITP_*` macros expose bit positions for fields within a register. Example families include `BITP_DMC_CTL_*`, `BITP_SEC_SCTL_*`, `BITP_TRU_GCTL_*`, `BITP_CGU_STAT_*`, and `BITP_USB_POWER_*`.
- `BITM_*` macros expose typed masks built through `_ADI_MSK(value,type)`. Most system/peripheral blocks use `uint32_t`; the visible USB `FADDR` and `POWER` fields use `uint8_t`.
- `ENUM_*` macros provide pre-shifted field values for selected fields, especially enable/disable, lock/unlock, reset/no-reset, error/no-error, mode, and clock/divider choices. These appear heavily in `DMC`, `SEC`, `CGU`, and `USB_POWER`.

## Register Blocks Covered

- ACM: completes visible event control/time/order register addresses and defines control, timing, status, event status/mask, missed event status/mask, event control, and event order masks. Several status bits are documented as W1C.
- DMC/DDR: defines DDR memory controller registers and masks for control, status, efficiency, priority IDs, SDRAM configuration, timing registers, mode-register shadows, DLL control, PHY controls, and pad drive/power settings.
- SCB: defines system crossbar arbitration read/write registers for SCB0-SCB11 plus shared masks for arbitration slot/slave fields and slave/master interface count registers.
- L2CTL: defines L2 memory controller control/access/status registers, ECC mapping and error status fields, priority counters, refresh address fields, and error-type fields for two error ports.
- SEC: defines core interface, fault management, global, and source-interface registers. It includes 140 `SCTL` addresses and 140 `SSTAT` addresses, then shared masks for SCI status/pending/active, masks/priority, fault state, global errors, source control, and source status.
- TRU: defines 87 slave-select registers plus master trigger, error address, status, revision, and global control masks.
- RCU: defines reset control/status, core reset control/status, system-interface disable/status, software-vector lock, and boot-code masks.
- SPU: defines control/status and 86 write-protect registers, with shared write-protect masks for system and core masters.
- CGU: defines clock control/status/divisor/clock-output selection masks for PLL, clock buffer, divider, and clock alignment state.
- DPM: defines dynamic power-management control/status and wake/hibernate/clock-buffer masks, including restore registers by address but no restore-register bitfield definitions in this chunk.
- EFS: defines eFUSE control/data register addresses and the single visible read-control bit.
- USB0: defines a large address map for USB core registers, endpoint-indexed views, FIFO aliases by byte/halfword/word width, host/peripheral alias registers, DMA channels, request packet counters, LPM/VBUS/PHY registers, and starts USB bitfield masks for `USB_FADDR` and `USB_POWER`.

## Control Flow and State

This chunk has no executable control flow. Control semantics are implicit in hardware state machines:

- ACM event status, missed-event status, and event ordering depend on timer triggers, event enables, W1C clearing, and order reset controls.
- DMC sequencing depends on control bits such as DRAM initialization, self-refresh, power-down, deep power-down, DLL calibration, and status acknowledgements.
- SEC has multiple state views: core pending/active/source ID, source enable/fault/interrupt state, global errors, and fault end/raise behavior.
- TRU, RCU, SPU, CGU, and DPM include lock bits that guard writes; writes while locked can surface as lock-write errors in status registers.
- USB exposes mode and signaling state through aliases for host/peripheral endpoint registers and `USB_POWER` fields such as high-speed enable/mode, reset, resume, suspend, and soft connect.

Runtime side effects occur only when other code includes this header and writes the corresponding MMIO addresses using these constants.

## Dependencies

- Every `BITM_*` and `ENUM_*` macro depends on `_ADI_MSK` being defined before or through this header's surrounding include context.
- The typed mask macros require fixed-width integer types such as `uint32_t` and `uint8_t`.
- Register address constants assume the BF607 memory map and the newlib/libgloss Blackfin support code's convention for using raw `REG_*` physical addresses.
- Hardware-specific behavior, including W1C status clearing, lock behavior, reset sequencing, PLL/divider restrictions, and USB host/peripheral aliasing, is defined by the BF607 hardware manual rather than by executable code in this file.

## Risks and Maintenance Notes

- This is a generated-style header with many patterned macros. Manual edits risk breaking address strides, alias relationships, or field widths.
- Some registers intentionally share the same address under different names, especially USB endpoint 0 and host/peripheral CSR aliases. Deduplicating these would lose semantic names used by different driver modes.
- `uint8_t` masks in the USB section differ from the common `uint32_t` masks used by most blocks; code that assumes all masks are 32-bit may mishandle USB byte registers.
- W1C fields in ACM and error/status fields in SEC, TRU, RCU, SPU, CGU, and DPM require careful write patterns. Read-modify-write on W1C or lock/error registers can unintentionally clear or trigger hardware state.
- Lock bits at bit 31 recur across SEC, TRU, RCU, SPU, CGU, DPM, and L2CTL access-control registers. Configuration code must account for lock state before changing protected fields.
- Clock, reset, power, DDR, and USB fields represent high-impact hardware state. Incorrect constants can cause hangs, memory instability, lost interrupts, or broken enumeration rather than ordinary software exceptions.

## Unresolved Cross-Chunk References

- The `ACM0` register address list starts before line 10947; this chunk only covers `EVCTL6` onward plus subsequent ACM field masks.
- The USB bitfield section continues after line 13775. This chunk stops before completing `USB_POWER` and before masks for the rest of the USB0 register set.
- The definitions of `_ADI_MSK`, include guards, fixed-width type includes, and any volatile MMIO accessor helpers are outside this chunk.
- Consumers that use these macros, including startup, board support, interrupt setup, clock/power configuration, DDR initialization, and USB support code, are outside this chunk.


### chunk_f8bd4976431d_0006 lines 13776-16795

# Chunk Research: chunk_f8bd4976431d_0006

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`  
Line range: 13776-16795

## Scope

This chunk is a declarative hardware-definition slice of the BF607 register header. It contains no executable functions or C control statements. Its public API is a large set of preprocessor constants used by low-level firmware, board support code, interrupt handlers, and device drivers to address memory-mapped registers and compose register values.

The range starts in the USB register bitfield definitions, covers BF60x core/L1/debug/watchpoint/performance monitor register addresses and masks, and ends partway through the DMA alias table, specifically through `MDMA2_DST_DSCPTR_PRV`.

## APIs and Definitions

### USB bitfield API

Lines 13776-15529 define USB controller masks, positions, and enumerated values. The API naming pattern is consistent:

- `BITP_USB_*` gives the bit position or field shift.
- `BITM_USB_*` gives a typed mask via `_ADI_MSK(value,type)`.
- `ENUM_USB_*` gives ready-to-OR symbolic field values.

The visible USB groups include:

- Endpoint interrupt status and enable masks for transmit and receive endpoints: `USB_INTRTX`, `USB_INTRRX`, `USB_INTRTXE`, and `USB_INTRRXE` at lines 13782-13888. The transmit side includes endpoint 0 through 11, while receive-side macros in this range cover endpoint 1 through 11.
- Common USB interrupt status and enable fields: `USB_IRQ` and `USB_IEN` at lines 13890-13976 for VBUS errors, session requests, disconnect/connect, SOF, reset/babble, resume, and suspend.
- Frame and endpoint selector fields: `USB_FRAME` and `USB_INDEX` at lines 13978-13988.
- USB test modes at lines 13990-14002, including FIFO access and USB electrical test patterns.
- Indexed endpoint register fields: `USB_EPI_TXMAXP`, `USB_EPI_TXCSR_P`, `USB_EPI_TXCSR_H`, `USB_EP0I_CSR_P`, `USB_EP0I_CSR_H`, `USB_EPI_RXMAXP`, `USB_EPI_RXCSR_H`, `USB_EPI_RXCSR_P`, counts, types, NAK limits, and configuration data at lines 14004-14574.
- Global USB device and FIFO layout fields: `USB_DEV_CTL`, `USB_TXFIFOSZ`, `USB_RXFIFOSZ`, `USB_TXFIFOADDR`, `USB_RXFIFOADDR`, `USB_EPINFO`, `USB_RAMINFO`, `USB_LINKINFO`, and `USB_SOFT_RST` at lines 14576-14709.
- Multipoint host addressing fields for transmit and receive function/hub/port selection at lines 14711-14749.
- Non-indexed endpoint register fields mirroring the indexed forms: `USB_EP_TXMAXP`, `USB_EP0_CSR_H`, `USB_EP_TXCSR_H`, `USB_EP0_CSR_P`, `USB_EP_TXCSR_P`, `USB_EP_RXMAXP`, `USB_EP_RXCSR_H`, `USB_EP_RXCSR_P`, `USB_EP0_CNT`, `USB_EP_RXCNT`, `USB_EP0_TYPE`, `USB_EP_TXTYPE`, `USB_EP0_NAKLIMIT`, `USB_EP_RXTYPE`, and `USB_EP0_CFGDATA` at lines 14751-15321.
- USB DMA channel interrupt and control fields at lines 15323-15396. `USB_DMA_CTL` encodes burst mode, bus error status, endpoint assignment, interrupt enable, DMA mode, transfer direction, and channel enable.
- USB timing, Link Power Management, VBUS, charger-detection, PHY, and PLL/oscillator fields at lines 15398-15529.

These USB constants are intended for register read/modify/write code. There are several write-one/action-oriented fields visible in the comments, such as FIFO flush, data-toggle clear, service setup-end, and DMA enable/start. Call sites need hardware-sequence awareness; the macros themselves only encode bit values.

### Data memory unit API

Lines 15531-15766 define L1 data-memory register addresses and fields:

- Register addresses include `SRAM_BASE_ADDRESS`, `DMEM_CONTROL`, `DCPLB_STATUS`, `DCPLB_FAULT_STATUS`, `DCPLB_FAULT_ADDR`, `DCPLB_ADDR0` through `DCPLB_ADDR15`, `DCPLB_DATA0` through `DCPLB_DATA15`, `DTEST_COMMAND`, `DTEST_DATA0`, `DTEST_DATA1`, `L1DBNKA_PELOC`, and `L1DBNKB_PELOC`.
- `DCPLB_STATUS` and `DCPLB_FAULT_STATUS` intentionally alias the same address at lines 15540-15542.
- `DMEM_CONTROL` fields control parity, DAG port preferences, read parity checking, cache bypass, bank select, data memory configuration, and DCPLB enable.
- `DCPLB_DATA` enumerates page sizes from 1 KB through 64 MB, write-through/write-back, L2/L1 cacheability, dirty state, SRAM indication, supervisor/user write/read permissions, lock, and valid status.
- `DTEST_COMMAND` exposes fields for parity control/select, way selection, instruction/data access, bank/subbank selection, set index, double-word index, and command value.
- L1 data-bank parity error location fields expose bank-specific error address/bit location masks.

### Instruction memory unit API

Lines 15768-15953 mirror the data-memory structure for instruction memory:

- Register addresses include `IMEM_CONTROL`, `ICPLB_STATUS`, `ICPLB_FAULT_STATUS`, `ICPLB_FAULT_ADDR`, `ICPLB_ADDR0` through `ICPLB_ADDR15`, `ICPLB_DATA0` through `ICPLB_DATA15`, `ITEST_COMMAND`, `ITEST_DATA0`, `ITEST_DATA1`, `L1IBNKA_PELOC`, `L1IBNKB_PELOC`, and `L1IBNKC_PELOC`.
- `ICPLB_STATUS` and `ICPLB_FAULT_STATUS` share an address.
- `IMEM_CONTROL` fields control parity, cache bypass, instruction memory configuration, and ICPLB enable.
- `ICPLB_DATA` fields define page size, cacheability, CPLB user/supervisor permissions, lock, and validity for instruction fetch mappings.
- `ITEST_COMMAND` and instruction-bank parity location registers expose cache/test and parity diagnostics.

### Interrupt controller, core timer, debug, trace, watchpoint, and performance monitor API

Lines 15955-16357 provide core-visible register addresses and masks:

- Interrupt controller `ICU0` addresses: `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`. The masks define IVG7-IVG15 bits plus timer, hardware error, global interrupt enable, exception, NMI, reset, and emulator state bits. `IPRIO` exposes a priority watermark and `CEC_SID` exposes an 8-bit system interrupt ID.
- Core timer `TMR0` addresses: `TCNTL`, `TPERIOD`, `TSCALE`, and `TCOUNT`. `TCNTL` exposes sticky interrupt status, auto-reload, enable, and low-power mode bits; `TSCALE` exposes an 8-bit scaling value.
- Debug `DBG0` address: `DSPID`, with company, major architecture, and core-id fields. The visible enum names the major value as BF533-compatible.
- Trace buffer `TB0` addresses: `TBUFCTL`, `TBUFSTAT`, and `TBUF`. Control fields cover compression, overflow, enable, and power; status exposes a trace-buffer count.
- Watchpoint `WP0` addresses: instruction watchpoint control/address/counter registers for `WPIA0` through `WPIA5`, data watchpoint control/address/counter registers for `WPDA0` and `WPDA1`, and `WPSTAT`. Masks control instruction range pairs, inversion, counters, trigger actions, power, data access/source selection, and match status bits.
- Performance monitor `PF0` addresses: `PFCTL`, `PFCNTR0`, and `PFCNTR1`. Masks select events for monitor 0/1, enable each monitor, select emulator/exception event behavior, choose cycle/edge counting, and power the block.

### DMA alias API

Lines 16359-16795 start the peripheral-friendly DMA alias table. These macros do not introduce new addresses directly; they map semantic channel names onto generic `REG_DMA<n>_*` register macros defined elsewhere.

The visible aliases cover:

- `SPORT0_A_DMA` through `SPORT2_B_DMA` mapped to `REG_DMA0_*` through `REG_DMA5_*`.
- `SPI0_TXDMA`, `SPI0_RXDMA`, `SPI1_TXDMA`, and `SPI1_RXDMA` mapped to `REG_DMA6_*` through `REG_DMA9_*`.
- `RSI0_DMA` mapped to `REG_DMA10_*`.
- `SDU0_DMA` mapped to `REG_DMA11_*`.
- No alias for `REG_DMA12_*` is present in this visible slice; the sequence resumes with `LP0_DMA` on `REG_DMA13_*`.
- `LP0_DMA` through `LP3_DMA` mapped to `REG_DMA13_*` through `REG_DMA16_*`.
- `UART0_TXDMA`, `UART0_RXDMA`, `UART1_TXDMA`, and `UART1_RXDMA` mapped to `REG_DMA17_*` through `REG_DMA20_*`.
- `MDMA0_SRC`, `MDMA0_DST`, `MDMA1_SRC`, `MDMA1_DST`, `MDMA2_SRC`, and the beginning of `MDMA2_DST` mapped to `REG_DMA21_*` through `REG_DMA26_*`.

Each complete channel alias repeats the same register shape: `DSCPTR_NXT`, `ADDRSTART`, `CFG`, `XCNT`, `XMOD`, `YCNT`, `YMOD`, `DSCPTR_CUR`, `DSCPTR_PRV`, `ADDR_CUR`, `STAT`, `XCNT_CUR`, `YCNT_CUR`, `BWLCNT`, `BWLCNT_CUR`, `BWMCNT`, and `BWMCNT_CUR`. The chunk ends before the `MDMA2_DST` alias set is complete.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is imposed by hardware programming sequences in external code:

- USB drivers will combine masks/enums, select indexed endpoints via `USB_INDEX`, manipulate endpoint CSR bits, then respond to pending status bits from interrupt registers.
- Memory-management code will configure L1 data/instruction cache and CPLB entries by writing the address and data registers defined here.
- Interrupt code will inspect or modify `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`.
- Debug, trace, watchpoint, and performance-monitor users will power/enable blocks, configure match or event fields, and read status/counter registers.
- DMA users will use the semantic alias names to program the generic DMA channel registers without hard-coding channel numbers.

## State

The state represented by this chunk is entirely memory-mapped hardware state:

- USB endpoint state, FIFO sizing/addressing, interrupt pending/enabled state, DMA state, LPM state, PHY state, and VBUS/charger-detection state.
- L1 memory and CPLB configuration state, cacheability/protection descriptors, fault registers, and parity/test diagnostics.
- Core interrupt mask/pending/latch/priority state.
- Core timer control, period, scale, and count state.
- Debug identification, trace-buffer control/status/data, watchpoint configuration/status, and performance-counter state.
- Generic DMA channel state accessed through peripheral aliases.

The macros do not store state themselves; they are compile-time constants used to read and write volatile hardware locations.

## Dependencies

This chunk depends on definitions outside the range:

- `_ADI_MSK` must be defined earlier in the header or included support headers; every `BITM_*` and `ENUM_*` value uses it for typed masks.
- Fixed-width integer type names such as `uint8_t`, `uint16_t`, and `uint32_t` must be available.
- USB register address macros are outside this range; this chunk supplies many USB bitfield names but not the full USB address map.
- Generic DMA register macros `REG_DMA0_*` through at least `REG_DMA26_*` must be defined before the alias table can be used.
- Later interrupt-vector, trigger, channel-id, and parameter definitions likely bind these aliases to SIC/trigger metadata; this chunk only starts the DMA alias map.
- Consumers depend on hardware reference-manual semantics for side effects, clear-on-write behavior, sticky status, FIFO flushing, DMA start, CPLB validity, and protected register access.

## Risks and Edge Cases

- This header is generated-style hardware metadata. A one-bit error in a mask or position can silently break low-level firmware, and there is no local executable test surface in this chunk.
- Similar USB register groups exist in indexed and non-indexed forms, plus peripheral and host variants. The names are close enough that a driver can accidentally mix `USB_EPI_*` with `USB_EP_*`, or `_P` peripheral-mode fields with `_H` host-mode fields.
- Several USB bits are command or sticky-status bits rather than ordinary stored configuration. Using masks mechanically in read/modify/write code can accidentally clear, set, flush, stall, or start transfers if the hardware requires write-one semantics.
- `USB_DMA_CTL_EP` enumerates endpoints 0-15, while endpoint interrupt masks in this chunk only show endpoint bits through 11. This may be an intentional hardware split, but it is a cross-section mismatch that callers should not infer away.
- `DCPLB_STATUS`/`DCPLB_FAULT_STATUS` and `ICPLB_STATUS`/`ICPLB_FAULT_STATUS` are duplicate-address aliases. Any tooling that assumes unique macro-to-address mappings must account for intentional aliases.
- `REG_DMA12_*` has no visible semantic alias in this chunk. This may be reserved or defined in another chunk, but an automated channel map should not assume all numeric DMA channels are contiguous in alias form.
- The chunk ends in the middle of the `MDMA2_DST` alias set. A merged report must reconcile the remaining `MDMA2_DST` aliases and following DMA channels from the next chunk.

## Unresolved Cross-Chunk References

- The beginning of USB power-control definitions precedes line 13776; this chunk only contains the tail of `USB_POWER` fields.
- USB register address definitions and any top-level USB register block layout are outside this chunk.
- `_ADI_MSK`, integer typedef/includes, and global header guards are outside this chunk.
- Generic `REG_DMA<n>_*` definitions are outside this chunk, probably earlier in the file.
- The remainder of `MDMA2_DST` and any following DMA aliases, channel IDs, interrupt IDs, trigger IDs, and parameter macros occur after line 16795.
- Any whole-file synthesis should merge this chunk with adjacent chunks to verify endpoint count assumptions, DMA channel numbering, and whether reserved channel 12 is documented elsewhere.


### chunk_3e061390200c_0007 lines 16796-17724

# Chunk Research: chunk_3e061390200c_0007

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`
Line range: 16796-17724

## Scope

This chunk is the final macro-definition region of the generated ADSP-BF607 hardware header. It begins in the middle of the memory-DMA alias table at `MDMA2_DST_ADDR_CUR`, continues through the remaining DMA-channel aliases, then defines DMA error channel IDs, system interrupt IDs, hardware parameter constants, trigger-routing master/slave IDs, memory map constants, and the closing `#endif` for `_DEF_BF607_H`.

The range is C preprocessor data only. It contains no functions, structs, enums, inline helpers, or executable statements. The visible API is 670 `#define` constants consumed by Blackfin board, startup, driver, and low-level runtime code that needs symbolic names for BF607 DMA channels, interrupt slots, trigger endpoints, peripheral capabilities, and memory regions.

## APIs And Data Defined

- DMA register aliases map user-facing channel names onto lower-level `REG_DMA<n>_*` register macros. This chunk completes `MDMA2_DST_*` aliases, then defines complete alias groups for `MDMA3_SRC`, `MDMA3_DST`, `EPPI0_CH0_DMA`, `EPPI0_CH1_DMA`, `EPPI2_CH0_DMA`, `EPPI2_CH1_DMA`, `EPPI1_CH0_DMA`, and `EPPI1_CH1_DMA`.
- Each DMA alias group exposes the same descriptor/address/config/count/status shape: `DSCPTR_NXT`, `ADDRSTART`, `CFG`, `XCNT`, `XMOD`, `YCNT`, `YMOD`, current/prior descriptors, current address, status, current X/Y counts, and bandwidth limit/monitor counters.
- `CHID_*` constants assign DMA-controller error channel numbers 0-34. Reserved channel 12 is intentionally left as a comment-only gap.
- `INTR_*` constants assign system event controller interrupt source IDs. The visible list covers core faults, timers, pin interrupts, PWM, TWI, software interrupts, ACM, CAN, SPORT, SPI, RSI, SDU, EMAC, link ports, UART, MDMA/CRC, EPPI, USB, TRU, DMAC, CGU, DPM, and SWU events. Reserved interrupt IDs are preserved as comments.
- `PARAM_*` constants describe generated hardware capabilities and defaults, including system core/MDMA/software interrupt counts, RSI/link-port widths, timer count, GPIO port widths, SMC bus widths, EPPI widths, PWM feature flags, absent video blocks, SDU IDs, EMAC RX/TX counts, SPI capabilities, ACM trigger/address counts, DDR geometry, SCB topology, SEC/TRU/RCU/SPU counts, CGU defaults, DPM counts, USB capabilities, and one L1 data-memory parameter.
- `TRGM_*` constants define trigger-routing master IDs; `TRGS_*` constants define trigger-routing slave IDs. Both preserve reserved numeric gaps and include DMA, timer, pin interrupt, EMAC, EPPI, software, wakeup, and SWU trigger endpoints.
- `MEM_*` constants define the BF607 memory map: two cores, external/internal ranges, DDR, async memory and banks, shared L2 ROM/SRAM, per-core L1 data/instruction/scratchpad regions, system MMR space, and core MMR space.
- Line 17724 closes the file's include guard.

## Control Flow

There is no local runtime control flow. These macros affect external control flow indirectly through compile-time symbol selection and constant folding.

Typical consuming flow:

1. Platform-selection headers such as `cdefBF607.h` or `sys/_adi_platform.h` include `defBF607.h` for BF607 targets.
2. Driver or startup code uses `*_DMA_*` aliases to program the correct `REG_DMA<n>_*` registers without hard-coding DMA channel numbers.
3. Interrupt setup code uses `INTR_*` constants to route or enable SEC interrupt sources.
4. DMA error handling code uses `CHID_*` constants to decode DMAC error channel IDs.
5. Trigger-routing code uses `TRGM_*` and `TRGS_*` IDs to connect trigger masters to trigger slaves through TRU registers defined earlier in the file.
6. Linker scripts, boot code, memory tests, or platform code may use `MEM_*` constants to reason about valid BF607 address ranges.

Because the chunk is macro-only, a bad value does not create control flow locally; it redirects later low-level MMIO, interrupt, trigger, or memory-range logic in consumers.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- DMA alias macros name hardware state outside this file. Consumers writing through these aliases can change DMA descriptors, start addresses, transfer geometry, status handling, and bandwidth counters for MDMA and EPPI DMA channels.
- `INTR_*`, `CHID_*`, `TRGM_*`, and `TRGS_*` constants are numeric contracts with BF607 interrupt, DMA error, and trigger hardware. They control which external hardware source or sink a consumer addresses.
- `PARAM_*` constants expose static SoC configuration data. They may be used for array sizing, bounds checks, feature detection, and default clock/power setup.
- `MEM_*` constants describe address-space state but do not allocate or reserve memory by themselves.

## Dependencies

- The DMA aliases depend on `REG_DMA26_*` through `REG_DMA34_*` register-address macros defined earlier in `defBF607.h`.
- Interrupt, trigger, and parameter constants depend on the BF607 hardware manual or generator database for their numeric assignments. This chunk alone does not provide field-level register semantics.
- `sources/newlib-cygwin/libgloss/bfin/include/cdefBF607.h` includes this file and provides C-level dereference macros around the raw register definitions.
- `sources/newlib-cygwin/libgloss/bfin/include/sys/_adi_platform.h` selects `defBF607.h` or `cdefBF607.h` for BF607 platform builds.
- Neighbor headers `defBF606.h`, `defBF608.h`, and `defBF609.h` contain closely related generated maps. BF606 appears to match this chunk closely, while BF608/BF609 have shifted line positions and larger visible maps; they are useful comparison points but not substitutes for the BF607 contract.
- The include guard and earlier register definitions begin before this chunk, so this line range is not a standalone header.

## Risks And Invariants

- Numeric IDs are ABI-like hardware contracts. Changing a `CHID_*`, `INTR_*`, `TRGM_*`, `TRGS_*`, or `MEM_*` value can silently target the wrong channel, interrupt source, trigger endpoint, or address range.
- DMA alias groups must stay aligned with the underlying `REG_DMA<n>_*` channels. In this chunk, `MDMA3_SRC` maps to DMA27, `MDMA3_DST` to DMA28, EPPI0 channels to DMA29-30, EPPI2 channels to DMA31-32, and EPPI1 channels to DMA33-34.
- The chunk starts mid-group. `MDMA2_DST_DSCPTR_NXT` through `MDMA2_DST_DSCPTR_PRV` are outside this range, while `MDMA2_DST_ADDR_CUR` and later fields are inside it. Chunk-local completeness checks must account for this split.
- Reserved numeric gaps are intentional and should not be compacted. Examples include CHID 12, interrupt IDs 65-67, 69, 71, 130, 132, trigger master IDs 0, 32, 70, and trigger slave IDs 10-11, 32, 70, 79.
- The interrupt list jumps from EPPI1 status at 106 to USB at 122; the missing range is not annotated line-by-line in this chunk and should be treated as reserved or externally defined by the hardware map.
- `PARAM_L1DM0_L1_BASE_ADDRESS` is a decimal-looking value `1111111110`, unlike the later hexadecimal `MEM_*` address constants. This may be generated data, but it is visually anomalous and should be verified against the upstream generator or BF607 reference before reuse as an address.
- Core 0 and Core 1 core-MMR ranges both use `0xFFE00000-0xFFFFFFFF`. That overlap may reflect per-core local addressing rather than shared physical uniqueness; consumers should not infer a single global non-overlapping map from these macros alone.
- The file closes at line 17724. Any edit above this line can affect the validity of the whole include guard, not just this final chunk.

## Unresolved Cross-Chunk References

- The beginning of the `MDMA2_DST_*` alias group is in the previous chunk.
- All `REG_DMA<n>_*` macro definitions referenced by the DMA aliases are earlier in `defBF607.h`.
- Register-level definitions for SEC, TRU, DMAC, CGU, RCU, SPU, DPM, USB, and memory-controller registers are outside this line range.
- Field masks, bit meanings, and register access idioms are not defined in this chunk.
- Consumers that rely on these constants are mostly outside this header, especially platform-selection headers, startup code, interrupt controllers, DMA code, trigger-routing code, linker/memory setup, and board support files.

