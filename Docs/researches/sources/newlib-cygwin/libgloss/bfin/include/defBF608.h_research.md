# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF608.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3268ddf6b9b9_0001: lines 1-2635
- chunk_ceca0975158d_0002: lines 2636-5346
- chunk_4871e42f5c9f_0003: lines 5347-8171
- chunk_d66232b56fa0_0004: lines 8172-10833
- chunk_e861e04d9955_0005: lines 10834-13732
- chunk_0c63fa9090f1_0006: lines 13733-16642
- chunk_61788dd83c0b_0007: lines 16643-19426

## Synthesized Findings

### chunk_3268ddf6b9b9_0001 lines 1-2635

# Chunk Research: chunk_3268ddf6b9b9_0001

Source: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 1-2635

## Scope

This chunk is the opening part of the generated Analog Devices ADSP-BF608 register definition header. It covers the file license/provenance banner, include guard, MISRA diagnostic handling, the `_ADI_MSK` helper macro, feature-presence macros for BF608 MMR modules, core register-field definitions for `ASTAT`, `LT`, `SEQSTAT`, and `SYSCFG`, and the first several peripheral register blocks.

The peripheral coverage in this range is:

- `CNT0` register addresses plus shared `CNT_*` bit position, mask, and enum macros.
- `RSI0` register addresses plus shared `RSI_*` bitfields for SD/MMC/CE-ATA transfer, exception, boot, FIFO, and identification registers.
- `CAN0` register addresses for the whole CAN controller mailbox/register space plus shared `CAN_*` bitfields for mailbox control/status, global interrupts, timing, error state, acceptance masks, and mailbox data/ID layout.
- `LP0` through `LP3` register addresses plus shared `LP_*` control/status/divider bitfields.
- The beginning of `TIMER0` register addresses and shared `TIMER_*` bitfields through `TIMER_RUN_SET`; the chunk ends at the `TIMER_RUN_CLR` section header before its macros begin.

## APIs And Entry Points

- Header inclusion API:
  - `_DEF_BF608_H` guards the full header.
  - `__ADI_GENERATED_DEF_HEADERS__` is defined to `1` unless already supplied by an including translation unit.
  - `_ADI_MSK(mask, type)` is the central macro used by all `BITM_*` and `ENUM_*` definitions in this chunk.
- Compile-time feature flags:
  - `__ADI_HAS_*` macros advertise BF608 hardware module presence, including core/system modules, timers, RSI, CAN, link ports, serial ports, DMA, memory controllers, security/trigger/reset/power blocks, USB, debug, watchpoint, and parity-fault support.
- Register address macros:
  - `REG_CNT0_*`, `REG_RSI0_*`, `REG_CAN0_*`, `REG_LP[0-3]_*`, and `REG_TIMER0_*` expose memory-mapped register addresses as integer constants.
  - The CAN region is the densest: it enumerates base control/status registers, 32 acceptance-mask low/high pairs, and 32 mailbox slots with data, length, timestamp, and ID registers.
- Bitfield position macros:
  - `BITP_*` macros give the shift position of a field or single-bit flag.
  - Examples include core flags (`BITP_ASTAT_AZ`, `BITP_SEQSTAT_EXCAUSE`), counter fields (`BITP_CNT_CFG_CNTMODE`), RSI status bits (`BITP_RSI_XFRSTAT_RXFIFORDY`), CAN mailbox bits (`BITP_CAN_MC1_MB00` through `MB15`), link-port FIFO status, and timer run bits.
- Bit mask macros:
  - `BITM_*` macros wrap literal masks with `_ADI_MSK`, typed mostly as `uint16_t` or `uint32_t`.
  - The apparent register width must be inferred from the type argument, not the address macro.
- Enumerated value macros:
  - `ENUM_*` macros provide named field values for multi-mode control fields and enable/disable choices.
  - This chunk includes enums for exception cause, counter modes and interrupt masks, RSI command/response/data-transfer control, link-port control/status states, and selected other register fields.

## Control Flow

There is no runtime control flow in this chunk. It is a declarative hardware-register header consumed by C or assembly code.

The relevant preprocessor flow is:

- If `_MISRA_RULES` is defined, compiler diagnostic pragmas suppress MISRA complaints around function-like macros and preprocessor operators before `_ADI_MSK` is declared, then restore diagnostics afterward.
- If `_LANGUAGE_ASM` or `__ASSEMBLER__` is defined, `_ADI_MSK(mask, type)` expands to the raw `(mask)` literal so assembly sources do not see C casts.
- Otherwise, `_ADI_MSK(mask, type)` expands to `((type)(mask))`, giving C consumers typed integer constants.
- If `__ADI_GENERATED_DEF_HEADERS__` is not already defined, it is set to `1`.
- After the setup macros, the rest of the chunk is a flat sequence of `#define`s. The section comments impose grouping only; they do not change preprocessing behavior.

The register-control flow implied by the data is hardware-level:

- `CNT` exposes configuration, interrupt mask/status, command, and debounce fields. Command fields are write-one action aliases for loading or clearing counter/min/max state.
- `RSI` separates command issuance (`CTL`, `CMD`, `ARG`), data transfer (`DATA_*`, `FIFO`, `XFRSTAT`, `XFRSTAT_CLR`, `XFR_IMSK[0-1]`), and exception/boot state (`STAT0`, `IMSK0`, `CFG`, timeouts, boot counters).
- `CAN` models mailbox state in two 16-mailbox banks. Repeated `MC`, `MD`, `TRS`, `TRR`, `TA`, `AA`, `RMP`, `RML`, `MBTIF`, `MBRIF`, `MBIM`, `RFH`, and `OPSS` fields describe per-mailbox enable, direction, transmit/abort requests, acknowledgements, pending/lost messages, interrupt enables, remote handling, and overwrite/single-shot behavior.
- `LP` exposes enable/direction and interrupt masks in `LP_CTL`, request/error/FIFO state in `LP_STAT`, and clock division in `LP_DIV`.
- `TIMER` begins with revision and run-state aliases: `RUN` reflects start/stop bits, while `RUN_SET` sets timers. The clear-alias definition starts outside this chunk.

## State And Data Model

- This header stores no mutable state itself. It names hardware state that exists in BF608 memory-mapped registers.
- Address constants target the system MMR region beginning at `0xFFC00000`-style addresses in this chunk:
  - `CNT0` starts at `0xFFC00400`.
  - `RSI0` starts at `0xFFC00604`.
  - `CAN0` starts at `0xFFC00A00`, with mailboxes spanning through `0xFFC00FFC` in this chunk.
  - `LP0` through `LP3` start at `0xFFC01000`, `0xFFC01100`, `0xFFC01200`, and `0xFFC01300`.
  - `TIMER0` starts at `0xFFC01400`.
- Naming conventions encode the data model:
  - `REG_<INSTANCE>_<REGISTER>` is a concrete memory-mapped register address for a hardware instance.
  - `BITP_<MODULE>_<REGISTER>_<FIELD>` is a shift amount.
  - `BITM_<MODULE>_<REGISTER>_<FIELD>` is a pre-shifted mask for testing, setting, or clearing the field.
  - `ENUM_<MODULE>_<REGISTER>_<VALUE>` is a pre-shifted value suitable for OR-ing into a register field.
- Core register fields use 32-bit masks for processor state like arithmetic flags, loop top address, exception cause, hardware error cause, parity errors, and supervisor/system configuration.
- Many peripheral fields use 16-bit masks even though addresses are 32-bit literals. Consumers must use the width prescribed by the device register definition, not infer width from C integer defaults.
- CAN mailbox state is regular and table-like:
  - Mailboxes 0-15 live in bank `1` macros; mailboxes 16-31 are represented by bank `2` control/status macros but still use field names `MB00`-`MB15` within each bank.
  - Individual mailbox register addresses follow a 0x20 stride, with offsets for `DATA0`-`DATA3`, `LENGTH`, `TIMESTAMP`, `ID0`, and `ID1`.
- Timer state in this chunk is partial. Address macros list all eight timer subregister groups (`TMR0` through `TMR7`) for `CFG`, `CNT`, `PER`, `WID`, and `DLY`, but shared bitfield macros are only present through `TIMER_RUN_SET`.

## Dependencies

- The header assumes `uint16_t` and `uint32_t` are visible to C consumers before these macros are expanded. This file does not include `<stdint.h>` in this chunk.
- Assembly consumers depend on `_LANGUAGE_ASM` or `__ASSEMBLER__` being defined so `_ADI_MSK` avoids C casts.
- MISRA-specific pragmas depend on a compiler that understands `#pragma diag(push)`, `#pragma diag(suppress:...)`, and `#pragma diag(pop)` when `_MISRA_RULES` is defined.
- Hardware semantics depend on the ADSP-BF608 memory map. The file comments identify the generated source as `BF60X_TOOLS_CCES_1_0_1`, dated 2012-06-07.
- Downstream code is expected to combine these macros with volatile memory access definitions or inline assembly elsewhere. This chunk only provides numeric constants; it does not provide lvalue register objects, accessors, barriers, or typed structs.
- Later chunks of the same file continue the timer definitions and likely define the remaining BF608 peripherals advertised by the `__ADI_HAS_*` flags.

## Risks And Edge Cases

- The file is generated and explicitly says not to make local changes. Manual edits risk diverging from the vendor memory map.
- `_ADI_MSK` casts rely on `uint16_t`/`uint32_t` being in scope. Including this file without a prior fixed-width integer typedef source can fail in C compilation.
- Some macros name reserved or unusual values, especially in FIFO-status and CAN mailbox areas. Consumers should not assume all enum-like values are valid operational modes just because they are named.
- Several fields are write-one action or clear/set aliases. Treating `BITM_*` masks uniformly as ordinary read-modify-write fields can produce unintended hardware side effects, especially `CNT_CMD`, RSI status clear, CAN request/acknowledge registers, and timer run set/clear aliases.
- CAN bank naming can be misleading: `CAN_MC2_MB00` refers to bit 0 of the second bank, not global mailbox 0. Code mapping global mailbox numbers must translate 16-31 to bank 2 and bit `n - 16`.
- `_ADI_MSK` protects assembly from casts but still leaves C code with typed constants. Mixing these constants with wider arithmetic or untyped integer literals can trigger sign/width surprises if callers do not preserve the intended register width.
- The chunk ends in the middle of a section boundary: it includes the `TIMER_RUN_CLR` heading at lines 2633-2635, but none of the `BITP_TIMER_RUN_CLR_*` or `BITM_TIMER_RUN_CLR_*` macros that follow.

## Unresolved Cross-Chunk References

- The `TIMER_RUN_CLR` section is opened at the chunk boundary and continues immediately after line 2635. The actual run-clear bit positions and masks are outside this chunk.
- The rest of the shared timer bitfield model is outside this range, including stop configuration, interrupt masks/latches, trigger controls, error types, broadcast timing, and per-timer configuration fields.
- The header include guard closes outside this chunk, so this range is not independently syntactically complete as a standalone header slice.
- Feature flags for many modules are declared here but their register blocks are outside this chunk, including CRC, TWI, UART, PORT/PADS/PINT, SMC, WDOG, EPPI, PIXC, PVP, PWM/VID, SWU/SDU/EMAC/SPORT/SPI/DMA, memory controllers, SEC/TRU/RCU/SPU/CGU/DPM/EFS/USB, and core debug/watchpoint/parity fault areas.
- `REG_*` address constants require external access machinery not visible here, such as volatile pointer macros or compiler-specific MMR intrinsics.


### chunk_ceca0975158d_0002 lines 2636-5346

# Chunk Research: chunk_ceca0975158d_0002

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`  
Line range: 2636-5346

## Scope

This chunk is a macro-only hardware definition slice for the ADSP-BF608 Blackfin register map. It continues timer bit definitions from the previous chunk, then defines register addresses and shared bitfield macros for CRC, TWI, UART, GPIO ports, pads, and pin interrupt controllers. There are no functions, types, storage objects, or executable control flow in this range.

## APIs And Exports

- Timer tail definitions at lines 2636-2960 export `BITP_TIMER_*`, `BITM_TIMER_*`, and `ENUM_TIMER_*` macros for timer run-clear, stop configuration, interrupt masks/latches, error typing, and per-timer configuration. `TIMER_ERR_TYPE` uses two bits per timer for timers 0-7, while `TIMER_TMR_CFG` exposes mode, IRQ, clock, trigger, polarity, input, output, broadcast, and emulation options.
- CRC register addresses at lines 2969-3002 export two instances, `REG_CRC0_*` at `0xFFC01C00` and `REG_CRC1_*` at `0xFFC01D00`. Shared CRC bitfield macros at lines 3010-3091 cover control mirroring/swapping/stall/autoclear/opmode/block-enable fields, interrupt enable/set/clear, status bits, data-count expiry, compare errors, FIFO status, result-ready flags, and revision fields.
- TWI register addresses at lines 3100-3135 export `REG_TWI0_*` and `REG_TWI1_*` address blocks. Shared TWI macros at lines 3143-3454 cover clock divider high/low fields, module enable and SCCB compatibility, slave control/status/addressing, master control/status/addressing, interrupt status/masks, FIFO control/status, and 8-bit TX/RX data fields. The address map also exposes 16-bit TX/RX data registers, but this chunk only defines bit masks for the 8-bit data registers.
- UART register addresses at lines 3463-3496 export `REG_UART0_*` and `REG_UART1_*` blocks. Shared UART macros at lines 3504-3860 define revision, control, status, scratch, clock divisor, interrupt mask/set/clear, receive/transmit data, address/insert pulse, shift-register, and TX/RX counter fields. Enumerations cover UART/MDB/IrDA mode, word length, parity, stop bits, flow control, polarity, loopback, status flags, and interrupt mask enable states.
- GPIO port register addresses at lines 3869-4025 export identical register layouts for `PORTA` through `PORTG`: function enable/set/clear, data/set/clear/toggle, direction/set/clear, input enable/set/clear, mux, polarity/set/clear, lock, and revision ID. Shared `PORT_*` bitfield macros at lines 4033-4666 define 16-bit per-pin masks for FER, data, direction, input enable, toggle, polarity, two-bit mux selectors, lock bits, and revision fields.
- Pads-controller register addresses at lines 4675-4677 export `REG_PADS0_EMAC_PTP_CLKSEL`, `REG_PADS0_TWI_VSEL`, and `REG_PADS0_PORTS_HYST`. Shared pads macros at lines 4685-4714 define EMAC/PTP clock selection, TWI voltage-selection fields, and per-port hysteresis enables for ports A-G.
- Pin interrupt register addresses at lines 4723-4802 export six `PINT` instances, `PINT0` through `PINT5`, with mask set/clear, request, assign, edge set/clear, invert set/clear, pinstate, and latch registers. Shared `PINT_*` macros at lines 4810-5346 define 32-bit PIQ masks for mask set/clear, request, edge set/clear, invert set/clear, and the first part of pinstate.

## Control Flow

This header slice contributes no runtime branches, calls, loops, or initialization code. Its effective "control flow" is compile-time symbol substitution: client code combines `REG_*` address macros with `BITM_*` masks and `ENUM_*` values to perform memory-mapped register reads/writes. Set/clear alias registers in timer, GPIO, UART interrupt mask, and PINT sections are meant to reduce read-modify-write requirements in consuming code.

## State Model

- All state described here is external hardware state reachable through memory-mapped addresses. The file itself owns no RAM state.
- Timer state in this chunk includes run clearing, stop-mode selection, data/status interrupt masks and latches, trigger masks/input enables, error classification, and per-timer mode configuration.
- CRC state includes control mode, data count/reload/capture, compare/fill/polynomial values, FIFO writes, interrupt enables, status, final/current results, and revision IDs for two instances.
- TWI state includes bus timing, master/slave mode controls, current master/slave status, addresses, interrupt status/masks, FIFO controls/status, and data windows.
- UART state includes configuration, line/status flags, scratch data, baud divisor, interrupt masks, RX/TX data holding and shift registers, and counters.
- GPIO/PADS/PINT state includes pin function routing, GPIO data/direction/input/polarity, mux configuration, lock protection, pad voltage/hysteresis/clock-source selections, and pin interrupt mask/request/edge/invert/pinstate/latch bits.

## Dependencies

- Every mask macro depends on `_ADI_MSK(value,type)`, defined outside this chunk. Correct behavior depends on that helper preserving the intended constant width and cast type.
- The chunk depends on `uint16_t` and `uint32_t` being visible before these macros are expanded. That is likely handled in earlier header content or included standard headers.
- Consumers must know the BF608 memory map and the access width of each register. The macros provide addresses and masks, but not volatile accessors, barriers, or read/write helper functions.
- The repeated shared macro families assume that each hardware instance in a family has the same register layout and bit layout: CRC0/CRC1, TWI0/TWI1, UART0/UART1, PORTA-PORTG, and PINT0-PINT5.

## Risks And Edge Cases

- The range starts mid-timer section. `REG_TIMER*` addresses and earlier timer bitfields are outside this chunk, so standalone interpretation of timer programming is incomplete.
- `ENUM_TWI_MSTRCTL_NORM` is defined twice with different comments but the same zero value: once for `STOP` normal operation and once for `FAST` standard mode at lines 3234 and 3238. This does not change the preprocessor value, but duplicate macro definitions can trigger warnings in stricter build modes or confuse generated documentation.
- Several enum names encode zero-valued alternatives. Combining fields by OR-ing enums works only when the caller also masks or clears old field contents before applying a zero-valued enum.
- Widths vary by subsystem: many timer and TWI fields are `uint16_t`, while CRC, UART, PORT, PADS, and PINT masks are mostly `uint32_t`. Consumers that write through the wrong access width can truncate or over-access hardware registers.
- Register address macros are untyped integer constants. Without volatile typed access wrappers, compiler reordering, incorrect pointer casts, or host-side accidental use are possible in consuming code.
- The GPIO and PINT sections are highly repetitive. Manual edits or generator drift could create a single-pin mask mismatch that is hard to spot by review; generated consistency checks would be valuable.
- The chunk ends in the middle of `PINT_PINSTATE`: masks for `PIQ14` through `PIQ0`, plus likely `PINT_LATCH` definitions, are in a later chunk.

## Unresolved Cross-Chunk References

- `_ADI_MSK`, header guards, include ordering, and integer type availability are defined before this range.
- Timer register address declarations and earlier timer fields precede line 2636. This chunk only has the tail of the timer register-field API.
- TWI 16-bit data-register field definitions may be absent or located elsewhere; this chunk defines `REG_TWI*_TXDATA16` and `REG_TWI*_RXDATA16` addresses but only `TWI_TXDATA8` and `TWI_RXDATA8` bit masks.
- PINT `PINSTATE` continues after line 5346, and `PINT_LATCH` shared bitfield macros are expected in the next chunk because latch registers are declared at lines 4732, 4746, 4760, 4774, 4788, and 4802.
- Later chunks likely continue with additional peripherals after the PINT definitions; relationships between PINT assignment values and PORT pin numbering may require those adjacent definitions or the hardware manual.


### chunk_4871e42f5c9f_0003 lines 5347-8171

# Chunk Research: chunk_4871e42f5c9f_0003

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 5347-8171

## Scope

This chunk is a slice of the generated ADSP-BF608 register definition header. It contains C preprocessor constants only: memory-mapped register addresses, bit-position macros, bit-mask macros, and enumerated field values. There are no functions, structs, runtime variables, or executable branches in this range.

The range begins inside the `PINT_PINSTATE` mask list at `BITM_PINT_PINSTATE_PIQ14` and ends after the `PWM_DLYD` delay-value mask. It fully covers several module sections (`SMC`, `WDOG`, `EPPI`, `PIXC`, most visible `PVP` definitions, and the opening shared `PWM` definitions) while cutting across neighboring PINT and PWM groups.

Visible macro counts in this chunk:

- 409 `REG_*` address macros.
- 562 `BITP_*` bit-position macros.
- 577 `BITM_*` bit-mask macros.
- 494 `ENUM_*` symbolic field-value macros.

## API Surface

The exported API is macro-only. Downstream C or assembly code includes this header and uses the macros to access ADSP-BF608 memory-mapped peripheral registers. The common pattern is:

- `REG_<INSTANCE>_<REGISTER>` names expose absolute MMR addresses such as `REG_SMC0_GCTL`, `REG_EPPI0_CTL`, `REG_PVP0_CTL`, and `REG_PWM0_CTL`.
- `BITP_<MODULE>_<REGISTER>_<FIELD>` gives a field's low-bit position.
- `BITM_<MODULE>_<REGISTER>_<FIELD>` gives the already-shifted field mask, wrapped with `_ADI_MSK(..., uint32_t)` or `_ADI_MSK(..., uint16_t)`.
- `ENUM_<MODULE>_<REGISTER>_<VALUE>` gives named encoded values for selectable states such as enable/disable, mode, polarity, interrupt mask/unmask, transfer type, pixel format, PVP block ID, or PWM timer reference.

Major visible module APIs:

- PINT continuation: low half of `PINT_PINSTATE` masks and complete `PINT_LATCH` position/mask macros for pin interrupt latch bits `PIQ31` through `PIQ0`.
- SMC0 static memory controller: grant control/status plus bank 0-3 control, timing, and extended-timing register addresses and shared `SMC_*` field macros.
- WDOG0/WDOG1 watchdog timers: control/count/status register addresses and `WDOG_CTL` rollover/enable fields.
- EPPI0/EPPI1/EPPI2 enhanced parallel peripheral interfaces: instance register maps and shared status, count, delay, frame/line, clock-divisor, control, FS2, interrupt mask, clipping, and `CTL2` macros.
- PIXC0 pixel compositor: register map for overlay geometry, transparency, conversion coefficients, bias, transparency color, interrupt state, revision, and corresponding field macros.
- PVP0 pixel/vector processor: a large register map and shared field macros for global control, interrupt mask/status/latch/request, OPF, PEC, IIM, ACU, UDS, IPF, CNV, THC, and PMA blocks.
- PWM0/PWM1 pulse-width modulators: instance register maps and shared control, channel configuration, trip configuration, status, interrupt mask/latch, chop, dead-time, sync-width, timer, and channel delay field macros up to `PWM_DLYD`.

## Control Flow

There is no runtime control flow. The only ordering is declarative and generated:

1. Emit a module banner.
2. Emit per-instance `REG_*` absolute address macros.
3. Emit shared register field groups with all `BITP_*` positions first.
4. Emit matching `BITM_*` masks and, where applicable, `ENUM_*` field values.
5. Repeat the same pattern for repeated banks, channels, pipes, and instances.

Runtime behavior is external. Code using this header will combine address macros with volatile MMR access helpers, then use the bit masks and enum values for read/modify/write sequences. This chunk does not encode access ordering, locking, reset sequencing, read-only/write-one-to-clear semantics, or timing constraints.

## State And Register Groups

Lines 5347-5430 finish PINT state/latch definitions. The chunk starts with `PINT_PINSTATE` masks for interrupt bits 14 down to 0, then defines `PINT_LATCH` positions and masks for all 32 pin interrupt latch bits.

Lines 5432-5679 define SMC0. The register map covers one static memory controller instance at `0xFFC16004` through `0xFFC16044`, with four banks. Shared fields cover bus grant disable/status, bank enable, memory access mode, select control, ARDY enable/polarity/abort, page size, burst clock/type, read/write setup/hold/access timing, and extended timing fields such as page wait states, idle time, transition time, pre-access, and pre-setup.

Lines 5681-5710 define watchdog timer addresses and `WDOG_CTL`. Two watchdog instances are mapped at `0xFFC17000` and `0xFFC17800`. The visible control fields expose watchdog rollover status and watchdog enable encoding.

Lines 5712-6116 define three EPPI instances at `0xFFC18000`, `0xFFC18400`, and `0xFFC18800`. The shared EPPI state includes frame/line counts, horizontal/vertical counts and delays, clock divisor, status latches for transfer and FIFO conditions, ITU/preamble/frame/line errors, control fields for packing, DMA mode, RGB/YUV ordering, split/compression/sign extension, internal clock/frame-sync generation, blanking, interlaced/progressive mode, field select, sync mode, transfer type, direction, enable, FS2 blanking/active dimensions, interrupt mask fields, clipping thresholds, and `CTL2` finish behavior.

Lines 6118-6259 define PIXC0 at `0xFFC19000`. The state model is an overlay/compositing engine: pixels/lines per frame, overlay A/B geometry, transparency ratios, interrupt state, color conversion coefficients (`CONRY`, `CONGU`, `CONBV`), conversion bias, transparency color, and revision. Field macros encode input/output data formats, overlay enables, transparent color enable, up/down sampling mode, conversion matrix entries, bias vector entries, and revision IDs.

Lines 6261-7553 define PVP. The chunk starts with block-level IDs for graph-style PVP blocks (`GCFG`, `OPF0-3`, `PEC`, `IIM0-1`, `ACU`, `UDS`, `IPF0-1`, `CNV0-3`, `THC0-1`, `PMA`), then maps the PVP0 register space from `0xFFC1A000` through `0xFFC1A600`. Shared fields cover:

- Global revision/control and camera/memory pipe enables.
- Interrupt mask/status/latch/request fields for ACU saturation/divide errors, IIM overflow, THC report-ready, pipe ready/drain, camera-pipe overrun, first-pixel events, DDE stall errors, MMR write errors, and data-complete conditions.
- OPF and OPF3 routing and data-size controls.
- PEC configuration/control and edge/zero-crossing thresholds.
- IIM configuration, mode, width, scaling, and overflow coordinate status.
- ACU configuration and arithmetic selection for sum/product/divide, accumulator, shift, min/max, offset/factor/shift constants.
- UDS configuration and averaging/output-size/filter-tap fields.
- IPF camera/memory pipe configuration, pipe drain/status enable, color space/data format, port enables, pack/unpack, sign extension, tag, frame/count/position/status fields.
- CNV configuration/control and a 5x5 coefficient matrix plus scale factor.
- THC histogram/RLE configuration/control and PMA routing.

Lines 7555-8171 define PWM0/PWM1 addresses and the start of shared PWM fields. Two PWM instances are mapped at `0xFFC1B000` and `0xFFC1B400`. Shared fields cover module enable, emulation behavior, software trip, external/internal sync, internal sync reference timer, per-channel delay-counter enables, channel chopping and high/low polarity, low-side mode, timer reference, trip source/mode configuration for TRIP0/TRIP1, trip/status and interrupt mask/latch fields, chop divisor, dead time, sync pulse width, timer periods `TM0-TM4`, and channel delay values `DLYA-DLYD`.

## Dependencies

This chunk depends on file-level definitions outside the range:

- `_ADI_MSK(mask, type)` is defined near the top of the file and changes behavior for assembly versus C. In C it casts masks to `uint32_t` or `uint16_t`; in assembly it leaves literal constants uncast.
- The include guard, generated-header metadata, MISRA pragmas, and module-presence macros are outside this chunk.
- The fixed-width type names used in `_ADI_MSK(..., uint32_t)` and `_ADI_MSK(..., uint16_t)` must be available in the consuming translation environment through surrounding platform headers or compiler-provided definitions.

Hardware and integration dependencies:

- The absolute `REG_*` addresses are ADSP-BF608-specific MMR addresses. They must match the silicon/reference manual and any linker/startup assumptions for Blackfin memory-mapped I/O.
- Correct behavior depends on external volatile register access helpers or direct MMR access code. This header only gives numeric constants.
- Repeated shared field macros such as `SMC_B0CTL` through `SMC_B3CTL`, PVP common interrupt fields, and PWM channel fields assume identical layout across banks/channels/instances.
- PVP comments explicitly state that `PVP_IMSK`, `PVP_ILAT`, and `PVP_IREQ` share the common `ENUM_PVP_*` definitions located with `PVP_STAT`, creating an intra-chunk dependency on the `PVP_STAT` enum block.

## Risks

- Boundary risk: the chunk starts at line 5347 inside `PINT_PINSTATE`; masks for `PIQ31` through `PIQ15` and all `BITP_PINT_PINSTATE_*` positions are in the previous chunk.
- Boundary risk: the chunk ends immediately before `PWM_ACTL`; channel A control fields and the matching B/C/D control field groups continue in the next chunk.
- Generated-header drift risk: any manual edit to a mask, position, enum value, or address can compile cleanly while producing incorrect hardware access.
- Width risk: most masks use `uint32_t`, but PIXC transparency and interrupt macros use `uint16_t`. Consumers that assume all masks are 32-bit may still compile but can obscure intended register width.
- Read/write semantics risk: status, latch, interrupt request, trip, FIFO error, overflow, and watchdog rollover fields may have side effects when read or written, but this chunk does not say which bits are read-only, write-one-to-clear, sticky, self-clearing, or reserved.
- Reserved/undefined bit risk: several control masks leave gaps or expose compact fields without named enum coverage. Callers must preserve unrelated bits during read/modify/write sequences.
- Repetition risk: SMC bank 0-3, EPPI0-2, PVP CNV0-3/THC0-1, and PWM0-1/channel A-D patterns are highly similar. Downstream copy/paste mistakes can select the wrong instance, channel, or bank while using a syntactically valid macro.
- Safety risk: PWM trip, watchdog enable, SMC timing, and PVP/EPPI DMA-facing controls affect hardware-level operation. Invalid combinations can cause faults, bus timing problems, stalled pipelines, or unsafe output behavior.

## Unresolved Cross-Chunk References

- Previous chunk: full `PINT_PINSTATE` context is incomplete here. The previous chunk should define the section banner, positions, and high-bit masks for pin-state bits above `PIQ14`.
- Previous chunk or file prologue: `_ADI_MSK`, include guard, MISRA handling, generation metadata, and module availability macros are outside this line range.
- Next chunk: `PWM_ACTL` starts at line 8173, so the next chunk must cover channel control masks/enums and likely the remaining PWM duty-cycle/channel-control groups.
- Whole-file merge: this chunk cannot determine all modules in `defBF608.h`, whether later peripherals reuse enum names, or whether file epilogue conditionals alter inclusion behavior.
- Integration context: no call sites are visible, so access width, volatile semantics, endian assumptions, interrupt-clearing conventions, and hardware initialization order must be resolved from consumers or the BF608 hardware documentation.


### chunk_d66232b56fa0_0004 lines 8172-10833

# Chunk Research: chunk_d66232b56fa0_0004

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 8172-10833

## Scope

This chunk is a register-definition slice from the BF608 hardware header. It contains only preprocessor constants: memory-mapped register addresses (`REG_*`), bit positions (`BITP_*`), bit masks (`BITM_*`), and enumerated field values (`ENUM_*`). There are no C functions, structs, or executable statements in this range.

The chunk begins inside the PWM register field-definition area and ends inside the SPI slave-select field-definition area, so both boundaries depend on adjacent chunks for complete peripheral coverage.

## APIs and Macro Surface

### PWM tail, lines 8172-8351

The chunk starts at `PWM_ACTL` field definitions and covers channel A-D output control and duty-count registers:

- `PWM_ACTL`, `PWM_BCTL`, `PWM_CCTL`, and `PWM_DCTL` expose high/low pulse-position fields, crossover enable, and high/low-side output-disable bits.
- `ENUM_PWM_SYM_*`, `ENUM_PWM_ASYM_*`, `ENUM_PWM_LEFT_*`, and `ENUM_PWM_RIGHT_*` are defined with `PWM_ACTL` and reused by B/C/D control comments.
- `PWM_AH0/AH1/AL0/AL1`, `PWM_BH0/BH1/BL0/BL1`, `PWM_CH0/CH1/CL0/CL1`, and `PWM_DH0/DH1/DL0/DL1` define 16-bit duty count masks.

### Video subsystem, lines 8354-8383

Defines `REG_VID0_CONN` at `0xFFC1D000` and shared `VID_CONN` bitfields for routing/broadcast control:

- Broadcast bits for PPI0, PPI1, and PPI2.
- Four-bit connectivity fields for `PPI2TX`, `PPI1TX`, `PPI0TX`, `PVP0IN`, and `PIXC0IN`.

### System Watchpoint Unit, lines 8386-8776

Defines register address blocks for `SWU0` through `SWU6`, each with the same four-watchpoint layout:

- Global registers: `GCTL`, `GSTAT`.
- Per-watchpoint registers: `CTLn`, `LAn`, `UAn`, `IDn`, `CNTn`, `TARGn`, `HISTn`, `CURn`.

Shared `SWU_*` field macros cover:

- `SWU_GCTL`: global reset and enable.
- `SWU_GSTAT`: address error, bandwidth over/under target flags for groups 0-3, interrupt status, and match status.
- `SWU_CTL`: actions for bandwidth limits, burst-length count mode, bandwidth/count/trace/trigger/interrupt/debug enables, locked/secure/ID comparisons, address comparison mode, direction, and per-watchpoint enable.
- `SWU_ID`, `SWU_CNT`, `SWU_TARG`, `SWU_HIST`, and `SWU_CUR`: identity masks, count values, bandwidth targets, historic bandwidth windows, and current bandwidth/count.

### System Debug Unit, lines 8778-8911

Defines `SDU0` registers:

- Identification/control/status: `IDCODE`, `CTL`, `STAT`.
- Memory access: `MACCTL`, `MACADDR`, `MACDATA`.
- DMA access: `DMARD`, `DMAWD`.
- Message and halt controls: `MSG`, `MSG_SET`, `MSG_CLR`, `GHLT`.

Shared `SDU_*` field macros cover revision/product/manufacturer ID, emulator halt selection, emulation event enable, DMA enable, core scan path enable, system reset, core halt/reset status, DMA FIFO/read/write readiness, memory access size and direction, boot-code message flags, resource initialization flags, and group halt master/slave selectors.

### Ethernet MAC, lines 8913-10067

Defines two mirrored Ethernet MAC register maps, `EMAC0` at `0xFFC20000` and `EMAC1` at `0xFFC22000`. Each map includes:

- MAC configuration/filtering and SMI/MDIO registers.
- MAC address registers.
- MMC control, RX/TX counters, RX/TX interrupt and mask registers.
- Error/statistics counters for CRC, alignment, runt, jabber, FIFO overflow, watchdog, collision, carrier, underflow, pause, VLAN, frame-size buckets, and good/bad frame/octet totals.
- IPC checksum offload counters and masks.
- IEEE 1588-style timestamp registers for seconds/nanoseconds, addend, target time, auxiliary timestamp, PPS interval, and PPS width.
- DMA registers for bus mode, poll demand, descriptor addresses, status, operation mode, interrupt enable, missed frame accounting, receive watchdog, SCB bus mode/status, current descriptors, and current buffers.

Shared `EMAC_*` field macros cover:

- `EMAC_MACCFG`: transmitter/receiver enable, duplex/speed, loopback, checksum offload, retry/backoff/deferral controls, jabber/watchdog behavior, jumbo frames, and inter-frame gap.
- `EMAC_MACFRMFILT`: receive filtering modes, promiscuous mode, multicast/hash filtering, broadcast disable, source/destination address inversion, and receive-all.
- `EMAC_SMI_ADDR`/`SMI_DATA`: MDIO/SMI register, PHY address, clock range, read/write/busy state, and 16-bit data.
- `EMAC_FLOWCTL`, `VLANTAG`, `DBG`, `ISTAT`, and `IMSK`: pause-frame control, VLAN tag comparison, FIFO/debug state, and interrupt bits/masks.
- MMC and IPC registers: counter reset/stop/rollover controls, RX/TX counter interrupt bits, RX/TX interrupt masks, and checksum-offload interrupt/mask bits.
- Timestamp registers: timestamp enable/update/init/addend/rollover/snapshot controls, subsecond/nanosecond fields, target time, high seconds, status, and PPS command/frequency control.
- DMA registers: software reset and arbitration (`DMA_BUSMODE`), interrupt/error/process state (`DMA_STAT`), RX/TX start and threshold/store-and-forward controls (`DMA_OPMODE`), interrupt enable mirrors (`DMA_IEN`), missed-frame counters, RX watchdog, SCB burst/outstanding-request controls, and SCB bus active status.

### Serial ports, lines 10069-10552

Defines three SPORT register maps, `SPORT0`, `SPORT1`, and `SPORT2`, each with half-port A and B address blocks:

- Control/divisor/multichannel control registers.
- Channel-select registers `CS0` through `CS3`.
- Error and multichannel status registers.
- Control 2 registers.
- Primary and secondary TX/RX buffer registers.

Shared SPORT field macros cover:

- `SPORT_CTL_A` plus unqualified aliases (`BITP_SPORT_CTL_*`, `BITM_SPORT_CTL_*`) for A-half control fields: primary/secondary buffer status, data error status, transfer direction, secondary and primary enable, gated clock, transmit-finish interrupt, frame sync edge/polarity/timing, clock edge/source, I2S vs serial multichannel mode, packing, word length, bit order, and data type.
- `SPORT_DIV_A`: frame-sync and clock divisors.
- `SPORT_MCTL_A`: multichannel window offset/size, frame delay, packing DMA enable, and multichannel enable.
- `SPORT_ERR_A`: frame sync and data error status/mask fields.
- `SPORT_MSTAT_A`: current multichannel number.
- `SPORT_CTL2_A`: clock and frame-sync mux selection.
- B-half versions of the same fields (`SPORT_CTL_B`, `SPORT_DIV_B`, `SPORT_MCTL_B`, `SPORT_ERR_B`, `SPORT_MSTAT_B`, `SPORT_CTL2_B`) mostly reuse the common `ENUM_SPORT_*` values defined with the A-half fields.

### SPI opening, lines 10554-10833

Defines two SPI register maps, `SPI0` and `SPI1`, each with:

- Core control, RX/TX control, baud clock, delay, slave-select, RX/TX word counts and reloads.
- Interrupt mask, mask-clear, mask-set, status, masked interrupt latch, latch clear.
- RX and TX FIFO data registers.

Shared SPI field macros in this chunk cover:

- `SPI_CTL`: start-on-MOSI, multiple-I/O mode (disabled/dual/quad), fast mode, flow-control watermark/polarity/channel/enable, bit order, word size, MISO enable, slave-select polarity/control, clock polarity/phase, open-drain mode, protected slave select, master/slave mode, and module enable.
- `SPI_RXCTL`: receive FIFO urgent/regular watermarks, overrun behavior, receive data request thresholds, receive word counter enable, transfer initiate, and receive enable.
- `SPI_TXCTL`: transmit FIFO urgent/regular watermarks, underrun behavior, transmit data request thresholds, transmit word counter enable, transfer initiate, and transmit enable.
- `SPI_CLK`: 16-bit baud-rate field.
- `SPI_DLY`: clock lead/lag extension bits and 8-bit transfer stop delay.
- `SPI_SLVSEL`: begins slave-select input and enable field definitions but is incomplete in this chunk.

## Control Flow

There is no runtime control flow. The file provides declarative constants for client code, assembly, or low-level drivers to compose register reads/writes. Hardware state transitions are implied by fields such as enable/reset/start/stop bits, interrupt masks, FIFO watermarks, and status flags, but this chunk does not implement those transitions.

## State Model

The represented state is hardware register state:

- Configuration state: PWM pulse mode, VID routing, SWU watchpoint modes, SDU debug controls, EMAC MAC/DMA modes, SPORT serial format, and SPI bus format.
- Runtime status state: SWU match/bandwidth/interrupt flags, SDU halt/error/readiness flags, EMAC MAC/MMC/DMA/debug/timestamp status, SPORT buffer/error/multichannel status, and SPI FIFO/request/transfer state.
- Counters and accumulators: PWM duty counts, SWU counters and bandwidth windows, EMAC packet/octet/error counters, timestamp seconds/nanoseconds, DMA missed-frame counters, SPORT multichannel current channel, and SPI word counts.
- Data windows: SPORT primary/secondary TX/RX buffers, SPI FIFOs, SDU MAC/DMA data access registers, and EMAC descriptor/current-buffer address registers.

## Dependencies

- All masks depend on `_ADI_MSK(value,uint32_t)`, and therefore on the earlier header infrastructure that defines `_ADI_MSK` and includes or defines `uint32_t`.
- Register address macros are BF608-specific memory-map constants. Correct use depends on volatile memory-mapped I/O accessors elsewhere; this chunk only supplies numeric addresses.
- Shared enumeration groups are intentionally reused across sibling registers:
  - `ENUM_PWM_*` values are defined under `PWM_ACTL` and referenced by `PWM_BCTL`, `PWM_CCTL`, and `PWM_DCTL`.
  - `ENUM_SPORT_*` values are defined primarily under A-half SPORT fields and referenced by B-half comments.
  - `EMAC_*` shared field definitions apply to both `EMAC0` and `EMAC1`.
  - `SPI_*` shared field definitions apply to both `SPI0` and `SPI1`.
- SPORT and SPI data movement depends on DMA/FIFO and interrupt infrastructure defined elsewhere in the full header or surrounding codebase.

## Risks and Notes

- Boundary incompleteness: the chunk starts after earlier PWM registers and ends before the complete `SPI_SLVSEL` macro family. A merged report must reconcile both neighboring chunks.
- Macro-only API: there is no type safety. Callers can combine incompatible masks or write fields to the wrong instance unless higher-level wrappers enforce register/field pairing.
- Naming reuse can be confusing: unqualified SPORT aliases (`BITP_SPORT_CTL_*`, `BITM_SPORT_CTL_*`) coexist with `SPORT_CTL_A` and `SPORT_CTL_B` names; comments indicate shared enums rather than duplicating every enum for B-half registers.
- Some field comments have minor textual artifacts or typos visible in this chunk, such as `KeDiscard` in `ENUM_SPI_RXCTL_DISCARD` and repeated "Registers Registers" section wording. These appear to be generated-header comment issues rather than macro-value issues.
- Hardware-side semantics are not fully derivable from this header. For example, clear-on-write status behavior, reset values, required write ordering, and volatile access width are not specified here.
- EMAC has many counters and status bits with likely side effects on read/write in hardware. This chunk does not indicate whether counters saturate, roll over, clear on read, or require MMC control sequencing.
- SWU, SDU, EMAC DMA, SPORT, and SPI expose enable/start/reset bits. Incorrect sequencing by consumers can affect live hardware state, but this chunk does not provide sequencing helpers.

## Unresolved Cross-Chunk References

- Earlier chunk: PWM register addresses and earlier PWM field groups precede line 8172. This chunk only contains the tail of the PWM field definitions.
- Earlier chunk: `_ADI_MSK`, integer type setup, include guards, and any top-level compatibility aliases are outside this range.
- Later chunk: `SPI_SLVSEL` continues after line 10833 with the rest of `SSEL7`, `SSEL6` through `SSEL1`, and `SSE*` masks/enumerations.
- Later chunk: SPI status, interrupt, FIFO, word-count, and any alias definitions after `SPI_SLVSEL` are not visible here.
- Merged context should confirm whether later aliases map peripheral names to DMA channels or legacy register names for EMAC, SPORT, and SPI.


### chunk_e861e04d9955_0005 lines 10834-13732

# Chunk Research: chunk_e861e04d9955_0005

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 10834-13732

## Scope

This chunk is a generated BF608 hardware definition header segment. It contains C preprocessor constants only: register field positions (`BITP_*`), bit masks (`BITM_*`), enumerated field values (`ENUM_*`), and raw memory-mapped register addresses (`REG_*`). There are no functions, structs, storage definitions, inline helpers, or executable statements.

The range starts in the middle of the `SPI_SLVSEL` field definitions, continues through SPI interrupt/status fields, expands large register-address maps for DMA, ACM0, DMC0, SCB0-SCB11, L2CTL0, and SEC0, and ends inside the `SEC_CCTL` bitfield definition. Both file boundaries are therefore cross-chunk boundaries.

## APIs And Macro Surface

The exported API is the macro namespace consumed by C/assembly code and by `cdefBF608.h` pointer aliases.

SPI macro groups in this chunk:

- `SPI_SLVSEL` tail: `SSEL1..SSEL7` input masks/enums and `SSE1..SSE7` slave-select enable masks/enums. The `BITP_SPI_SLVSEL_*` position definitions are immediately before this chunk.
- `SPI_RWC`, `SPI_RWCR`, `SPI_TWC`, and `SPI_TWCR`: 16-bit receive/transmit word-count and reload masks at bit position 0.
- `SPI_IMSK`, `SPI_IMSK_CLR`, and `SPI_IMSK_SET`: interrupt mask, mask-clear, and mask-set bits for transmit/receive finish, transmit/receive start, mode fault, transmit collision, transmit underrun, receive overrun, and transmit/receive urgent watermark events.
- `SPI_STAT`: status bits for FIFO full/empty, flow-control stall, FIFO fill levels, transfer start/finish, error conditions, urgent watermarks, and single-word completion.
- `SPI_ILAT` and `SPI_ILAT_CLR`: interrupt latch and latch-clear bits for the same event set as `SPI_IMSK`.

Register-address macro groups:

- `REG_DMA0_*` through `REG_DMA46_*`: 47 DMA channel blocks. Each channel exposes descriptor-next, start address, configuration, X/Y count and modifier, current/previous descriptor, current address, status, current counts, bandwidth-limit count/current, and bandwidth-monitor count/current. Channel blocks are regular in layout but not contiguous in one simple base range: early channels begin near `0xFFC41000`, while later groups move into `0xFFC10000`, `0xFFC12000`, and `0xFFC14000` ranges.
- `REG_ACM0_*`: ACM0 control, timing, status, event status/mask, missed-event status/mask, 16 event-control registers, 16 event-time registers, 16 event-order registers, and two timer registers.
- `REG_DMC0_*`: DDR memory controller control/status, efficiency, priority, priority mask, configuration, timing registers, mode-register shadow/masks, DLL/PHY controls, and pad control.
- `REG_SCB0_*` through `REG_SCB11_*`: system crossbar read/write arbitration slots plus slave/master interface count registers. SCB0 has six arbitration slots, SCB10 has three, SCB11 has seven, and SCB1-SCB9 expose one read and one write slot each in this range.
- `REG_L2CTL0_*`: L2 memory controller control, core/system access control, status, priority counters, refresh address, eight ECC error-address registers, and two error type/address pairs.
- `REG_SEC0_*`: SEC core interface registers for two cores, fault-management registers, global registers, and 140 source-control plus 140 source-status registers.

Reusable bitfield layout groups after the address maps:

- `DMA_CFG`, `DMA_DSCPTR_PRV`, `DMA_STAT`, `DMA_BWLCNT`, and `DMA_BWLCNT_CUR`.
- `ACM_CTL`, `ACM_TC0`, `ACM_TC1`, `ACM_STAT`, `ACM_EVSTAT`, `ACM_EVMSK`, `ACM_MEVSTAT`, `ACM_MEVMSK`, `ACM_EVCTL`, and `ACM_EVORD`.
- `DMC_CTL`, `DMC_STAT`, `DMC_EFFCTL`, `DMC_PRIO`, `DMC_PRIOMSK`, `DMC_CFG`, `DMC_TR0`, `DMC_TR1`, `DMC_TR2`, `DMC_MSK`, `DMC_MR`, `DMC_EMR1`, `DMC_EMR2`, `DMC_DLLCTL`, `DMC_PHY_CTL1`, `DMC_PHY_CTL3`, and `DMC_PADCTL`.
- `SCB_ARBR`, `SCB_ARBW`, `SCB_SLAVES`, and `SCB_MASTERS`.
- `L2CTL_CTL`, `L2CTL_ACTL_C0`, `L2CTL_ACTL_C1`, `L2CTL_ACTL_SYS`, `L2CTL_STAT`, `L2CTL_RPCR`, `L2CTL_WPCR`, `L2CTL_RFA`, `L2CTL_ET0`, and `L2CTL_ET1`.
- `SEC_CCTL` starts at the end of the chunk and is incomplete here.

All masks are expressed through `_ADI_MSK(hex,uint32_t)`, so the macro surface depends on that helper preserving the intended unsigned 32-bit mask type.

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor substitutes constants, and downstream code supplies all reads and writes.

The implied hardware control flows are encoded as register protocols:

- SPI software configures interrupt masks through `SPI_IMSK` or the set/clear aliases, polls or handles status in `SPI_STAT`, reads latches from `SPI_ILAT`, and clears latches through `SPI_ILAT_CLR`.
- DMA software programs descriptor pointers, start addresses, X/Y loop geometry, transfer sizes, trigger/interrupt behavior, and flow mode through each channel's `REG_DMA<n>_*` registers and the common `DMA_CFG` masks. Runtime progress is then visible in current descriptor/address/count registers and `DMA_STAT`.
- ACM0 event flow is timer/trigger driven. `ACM_CTL` selects timer enables, trigger sources/polarity, order reset behavior, and clock/chip-select polarity; event status, mask, missed-event, event-control, event-time, and event-order registers expose the event sequencer state.
- DMC0 flow is initialization and power-state oriented: `DMC_CTL` requests initialization, self-refresh, powerdown, deep powerdown, precharge, postpone refresh, and DLL calibration; `DMC_STAT` acknowledges idle, memory init done, refresh pending, power states, and DLL calibration completion.
- SCB registers encode arbitration programming: `ARBR`/`ARBW` select slot and slave interface for read/write master arbitration, and `SLAVES`/`MASTERS` report interface counts.
- L2CTL control/access/status registers encode lockable ECC mapping, write-disable state per bank and requester, ECC/error status, refresh address, and error classification.
- SEC0 address definitions expose the controller's core, fault, global, and source interfaces. The partial `SEC_CCTL` layout begins defining lock, NMI enable, wait-for-idle, reset, and enable controls.

Because this chunk only defines constants, ordering, locking, read-modify-write discipline, and memory barriers are the responsibility of callers.

## State And Side Effects

The header itself stores no C state, but nearly every macro names mutable memory-mapped hardware state.

SPI state visible here includes slave-select line state/enables, receive/transmit word counters, interrupt masks, interrupt latches, FIFO status levels, transfer-start/finish indications, mode fault, transmit collision, underrun/overrun, urgent watermark, flow-control stall, and completion state.

DMA state includes descriptor chain position, starting/current buffer addresses, X/Y transfer geometry, 1D/2D mode, current counts, channel run state, trigger wait state, FIFO fill, bus widths, error cause, peripheral IRQ, work-unit completion IRQ, and bandwidth limit/monitor counters.

ACM state includes global enable, timer enable, trigger selection/polarity, order reset, ADC/control timing, busy/current-event state, timer event completion, event completion flags, event interrupt masks, missed-event flags/masks, per-event enable/parameter fields, event order, and event timestamps.

DMC state includes DDR initialization, refresh, powerdown/self-refresh/deep-powerdown request and acknowledgement, DLL calibration, timing parameters, SDRAM sizing/width, mode-register shadows, PHY read phase, ODT, drive-strength/pad settings, and priority controls.

SCB state controls and reports system interconnect arbitration. L2CTL state controls ECC mapping, write access by bank for core0/core1/system, ECC error status per bank, refresh address, priority counters, and error IDs/types.

SEC0 state includes per-core control/status, pending/active/mask/priority/source-id registers, fault status/source/delay/COP-period registers, global control/status/raise/end registers, and per-source control/status for sources `0..139`.

Many status bits are likely read-sensitive or write-one-to-clear according to hardware documentation. This chunk explicitly marks ACM event and missed-event status bits as W1C, and the SPI/DMA/SEC naming includes clear/set/control registers that imply side effects on write.

## Dependencies

Direct dependencies visible in this chunk:

- `_ADI_MSK` must be defined earlier in `defBF608.h` or included context. Every `BITM_*` and `ENUM_*` macro in the chunk uses it.
- `uint32_t` must be available from `<stdint.h>` or prior include context before `_ADI_MSK(...,uint32_t)` is expanded.
- The file-level include guard, provenance comments, and any compiler pragmas are outside this line range.
- `cdefBF608.h` and downstream low-level code depend on the `REG_*` address macros here to construct typed volatile pointer aliases such as `pREG_DMA<n>_CFG`, `pREG_DMC0_CTL`, or `pREG_SEC0_SCTL<n>`.
- Hardware reference material is required for reset values, access permissions, ordering requirements, reserved bits, and exact write side effects. This chunk supplies names, positions, masks, selected enumerated values, and raw addresses only.

Cross-family dependencies implied by register protocols:

- `SPI_IMSK_CLR`, `SPI_IMSK_SET`, and `SPI_ILAT_CLR` reuse the same event bit positions as `SPI_IMSK`/`SPI_ILAT`; comments explicitly direct readers to common `ENUM_SPI_*` definitions near `SPI_IMSK`.
- All DMA channel register addresses share the common `DMA_*` bitfield layouts later in the chunk; the address map and field-layout definitions must be kept consistent.
- `ACM_EVSTAT`/`ACM_EVMSK` and `ACM_MEVSTAT`/`ACM_MEVMSK` use parallel event bit numbering, with status bits producing interrupts when corresponding mask bits are set.
- DMC mode/timing/shadow fields interact with external memory type and PHY settings; invalid combinations are not prevented by macros.
- SEC0 source register address arrays (`SCTL0..139` and `SSTAT0..139`) depend on a consistent source-ID numbering scheme defined outside this chunk.

## Risks And Edge Cases

- The chunk starts mid-register and ends mid-register. A per-file report must merge this with adjacent chunks to avoid presenting incomplete `SPI_SLVSEL` and `SEC_CCTL` APIs.
- Generated headers are fragile to manual edits. A single wrong mask, position, address, or missing numbered macro can silently direct firmware to the wrong hardware bit/register.
- `_ADI_MSK` hides type construction. If its definition changes, every mask and enum constant in this chunk changes type/value behavior.
- Several fields reserve only selected enum values despite wider masks, for example DMA `FLOW`, DMC sizing, DMC CAS latency, and DLL latency. Callers can still construct unsupported values manually.
- DMA channel addresses are not one contiguous arithmetic series across all 47 channels. Code that derives `REG_DMA<n>_*` addresses by a single base plus channel stride would fail around the address-range transitions.
- DMA descriptor and current-address registers carry hardware pointer values. Alignment requirements are only partially visible (`DMA_DSCPTR_PRV_DESCPPREV` starts at bit 2, implying low bits are not descriptor address bits).
- Register comments contain hardware semantics that may matter for side effects, such as W1C ACM status bits, SPI clear/set aliases, DMA illegal-write errors while running, and lock bits in L2CTL/SEC. Plain masks do not enforce those protocols.
- Status and control bit names can use inverted or hardware-specific polarity. For example SPI `RFE` has enum names for empty/not-empty, and flow-control stall uses RDY pin assertion semantics.
- L2CTL and SEC control registers contain lock bits. Code that sets these without a planned unlock/reset path may block further configuration.
- DMC timing, PHY, pad, power, and refresh settings can break external memory access if programmed in the wrong order or with the wrong board-specific values.
- SEC0 expands 140 source control/status registers as individual macros. Any source index mapping error must be checked against the BF608 event table, not just this address sequence.

## Unresolved Cross-Chunk References

- `SPI_SLVSEL` begins before line 10834. This chunk lacks the initial `BITP_SPI_SLVSEL_*` definitions and the first `SSEL7` low/mask lines, so the complete slave-select register layout requires the previous chunk.
- Earlier SPI register groups such as control, clock, delay, FIFO watermarks, and data registers are outside this range. The complete SPI programming model cannot be reconstructed from this chunk alone.
- The `DMA Channel Registers` address map begins in this chunk, but any surrounding comments, generation metadata, or preceding peripheral maps are outside the chunk.
- `SEC_CCTL` continues after line 13732. This chunk includes `LOCK`, `NMIEN`, and the `BITM_SEC_CCTL_WFI` line, but the WFI enum values plus `RESET` and `EN` masks/enums are in the next chunk.
- SEC bitfield layouts after `SEC_CCTL`, including `SEC_CSTAT` and source/fault/global field definitions, are outside this chunk even though the SEC0 addresses are listed here.
- The companion typed pointer API in `cdefBF608.h` is cross-file. It should be checked to confirm every `REG_*` macro here has the expected volatile pointer width and pointer-valued register type.
- Reset values, reserved-bit handling, interrupt routing, DMA source/peripheral mapping, SEC source ID meanings, and board-specific DMC configuration are not available in this generated macro chunk.


### chunk_0c63fa9090f1_0006 lines 13733-16642

# Chunk Research: chunk_0c63fa9090f1_0006

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 13733-16642

## Scope

This chunk is a BF608 generated hardware register-definition header slice. It contains C preprocessor constants only: no functions, structs, storage, or executable statements. The public surface is a flat macro namespace for memory-mapped register addresses, bit positions, bit masks, and symbolic field values.

The slice starts mid-register in the System Event Controller `SEC_CCTL` field definitions, at the `WFI` enum values, after the `LOCK` and `NMIEN` fields from the previous chunk. It then covers the remaining SEC generic bitfield definitions, complete TRU0/RCU0/SPU0/CGU0/DPM0/EFS0 address blocks and bitfield families, and the beginning of the USB0 address and USB bitfield definitions. The range ends on the separator line immediately before the `USB_EP_TXTYPE` block, so that field family is outside this chunk except for the preceding `USB_EP0_TYPE` definitions.

Within this range there are 2,154 `#define` statements: 566 `REG_*` address macros, 504 `BITP_*` bit-position macros, 506 `BITM_*` mask macros, and 578 `ENUM_*` symbolic value macros. All masks are expressed through `_ADI_MSK(value,type)`, so consumers depend on that helper and the integer typedefs supplied elsewhere in the header environment.

## APIs And Register Groups

- SEC generic fields: completes `SEC_CCTL` values for wait-for-idle, reset, and enable. Then defines `SEC_CSTAT`, `SEC_CPND`, `SEC_CACT`, `SEC_CPMSK`, `SEC_CGMSK`, `SEC_CPLVL`, `SEC_CSID`, `SEC_FCTL`, `SEC_FSTAT`, `SEC_FSID`, `SEC_FEND`, `SEC_GCTL`, `SEC_GSTAT`, `SEC_RAISE`, `SEC_END`, `SEC_SCTL`, and `SEC_SSTAT`. These macros describe interrupt/fault/controller status, highest pending and active source IDs, priority/group masks, source configuration, source status, global error reporting, software interrupt raise, and interrupt end/acknowledge source IDs.
- TRU0 addresses and TRU fields: declares `REG_TRU0_SSR0` through `REG_TRU0_SSR86`, plus `REG_TRU0_MTR`, `REG_TRU0_ERRADDR`, `REG_TRU0_STAT`, `REG_TRU0_REVID`, and `REG_TRU0_GCTL`. Generic `TRU_*` field macros cover SSR lock/select, four packed master-trigger bytes, error address, address and lock-write status, revision major/minor IDs, global lock, MTR lock, soft reset, and non-MMIO enable.
- RCU0 addresses and RCU fields: declares reset-control registers from `REG_RCU0_CTL` through `REG_RCU0_SVECT1`. Field macros cover system reset and reset-out assert/deassert control, reset cause/status flags, boot mode, core reset control/status for cores 0 and 1, system interface disable/status, software vector locks, and boot-code storage.
- SPU0 addresses and SPU fields: declares `REG_SPU0_CTL`, `REG_SPU0_STAT`, and `REG_SPU0_WP0` through `REG_SPU0_WP85`. Generic fields expose write-protect-register lock, global lock disable/status, lock-write/address errors, and per-protected-resource write-protect enables for system masters 0/1 and core masters 0/1.
- CGU0 addresses and CGU fields: declares control, status, divisor, and clock-output select registers. Fields cover PLL multiplier and divide-frequency control, lock and wait-for-idle bits, PLL and divisor error/status flags, clock buffer status for CCLK/SCLK/DCLK/OUTCLK, clock divisor values, and `CLKOUTSEL`.
- DPM0 addresses and DPM fields: declares power-management control/status, core/system clock-buffer disable/enable/status/sticky registers, wake enable/polarity/status, hibernate disable, power-good counter, and 16 restore registers. Fields cover block enable/reset/wakeup behavior, wake source masks for RTC, USB, keypad, GPINT, CAN, MSI, CNT, LP and wake pins, core/system clock buffer state, hibernate enable/disable inputs, and retained restore values.
- EFS0 addresses and EFS fields: declares eFUSE control plus eight data registers. The visible field macro for `EFS_CTL` exposes the eFUSE-read enable bit; data-register field layout is not defined in this chunk.
- USB0 addresses: declares USB common, indexed endpoint, FIFO, device-control, FIFO sizing/addressing, endpoint/RAM/link information, multi-point hub/function, endpoint 0-11 host/peripheral CSR, DMA channel, request-packet-count, chirp/timeout, LPM, VBUS, battery charging, PHY, and PLL/oscillator addresses. Some logical host/peripheral and endpoint-zero aliases share identical addresses by design.
- USB generic fields through `USB_EP0_TYPE`: covers `USB_FADDR`, `USB_POWER`, endpoint interrupt status/enables, common interrupt status/enables, frame/index/test mode, indexed endpoint max packet and host/peripheral CSR fields, indexed endpoint counters/types/interval/config-data, `USB_DEV_CTL`, dynamic FIFO sizing/addressing/info fields, soft reset, multi-point hub/function fields, endpoint max-packet fields, endpoint 0 host/peripheral CSR fields, normal endpoint host/peripheral TX/RX CSR fields, RX counters, and endpoint 0 type speed. The later normal `USB_EP_TXTYPE` field block begins after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Optional `REG_*` macros assign fixed memory-mapped addresses to a peripheral instance.
2. A generic register block header names a register layout.
3. `BITP_*` macros give bit positions.
4. `BITM_*` macros give masks with explicit integer widths.
5. `ENUM_*` macros provide named values for Boolean or multi-bit fields.

Runtime sequencing is supplied by board support code, interrupt handlers, power/reset code, clock setup, USB drivers, and other low-level firmware that include this header and perform volatile MMIO reads/writes against these addresses.

## State And Data Effects

The macros themselves mutate no software state and allocate no data. They describe hardware state and command bits:

- SEC state includes interrupt controller enable/reset/idle state, NMI status, pending and active interrupt source IDs, priority and group masks, fault pending/active/end source IDs, source target/group/priority routing, interrupt/fault/source enables, and global/source error flags.
- TRU state includes trigger source routing for 87 slave-select registers, packed master trigger values, lock state, error address capture, and global enable/reset behavior.
- RCU state includes system reset requests, reset-out behavior, reset cause latches, boot mode, core reset state, system-interface disable state, software-vector locking, and boot-code register contents.
- SPU state includes global and per-resource write-protection policy for core and system masters, plus lock-write/address error latches.
- CGU state includes PLL multiplier/divider settings, clock divisors, clock output selection, clock buffer status, and error states around illegal divisor, DF/MSEL, PLL lock, locked writes, or bad addresses.
- DPM state includes wake source configuration, clock-buffer gating, sticky status, hibernate disable masks, power-good timing, and restore slots used across low-power transitions.
- EFS state exposes eFUSE read enable and data-register addresses for nonvolatile fuse contents.
- USB state is broad: device address, soft connect, high-speed negotiation/status, suspend/resume/reset signaling, endpoint interrupt status and masks, common USB events, selected endpoint index, test mode, endpoint FIFOs, host/peripheral endpoint CSRs, DMA channels, multi-point hub routing, dynamic FIFO sizing, OTG/device status, LPM status/control, VBUS and battery charging controls, PHY and PLL control, endpoint packet sizes, data toggles, stalls, timeouts, FIFO flushes, DMA request modes, request-packet counts, RX byte counts, and endpoint transfer type/speed values.

Because these are direct hardware definitions, incorrect consumers can cause real device side effects even though this header has no executable logic.

## Dependencies

- Depends on `_ADI_MSK` and fixed-width integer types such as `uint8_t`, `uint16_t`, and `uint32_t`, defined earlier or included before this generated register block.
- Depends on the wider `defBF608.h` include guard and generation conventions. This chunk alone is not a standalone header.
- Depends on BF608 memory-map semantics for the `0xFFCA*` and `0xFFCC*` peripheral regions. Address macros are only meaningful when used through the target's MMIO access rules and required access widths.
- Depends on neighboring chunks for full peripheral coverage: SEC0 source register addresses are mostly before this range, and later USB field definitions continue after this range.
- Depends on hardware manuals or driver code for register access type semantics that are not encoded here, such as read-only, write-only, write-one-to-clear, read-clear, self-clearing, reserved-bit preservation, and required sequencing.
- USB address aliases depend on consumers selecting the correct host/peripheral or endpoint-zero name for the current controller mode even when the numeric address is the same.

## Risks And Invariants

- Manual edits are high risk. A wrong address, mask, enum value, or integer width compiles normally but can program the wrong hardware register or field.
- The range starts inside `SEC_CCTL`; a merged report must not treat this chunk as the complete `SEC_CCTL` definition because `LOCK`, `NMIEN`, their masks, and their enums are in previous lines.
- The range ends before the `USB_EP_TXTYPE` bitfield block. The last complete USB block in this chunk is `USB_EP0_TYPE`.
- Register widths vary. USB uses many `uint8_t` and `uint16_t` masks, while SEC/TRU/RCU/SPU/CGU/DPM/EFS mostly use `uint32_t`; consumers should not assume every MMIO register is 32-bit.
- Many USB symbols intentionally alias the same address, especially endpoint 0 host/peripheral CSRs and generic endpoint CSR names. Deduplicating these names would lose mode-specific API clarity.
- Array-like register runs are generated but not always simple contiguous logical APIs. Examples include TRU SSR0-86, SPU WP0-85, USB MP0-11, USB EP0-11, DMA0-7, and DPM RESTORE0-15; consumers need the peripheral's stride and access-width rules, not only textual macro patterns.
- Lock bits in SEC, TRU, RCU, SPU, CGU, and DPM-related registers imply write-order and permission constraints. Writes after locking can raise lock-write errors or be ignored.
- Reset, clock, hibernate, and USB PHY/PLL controls are sequencing-sensitive. Incorrect ordering can reset cores, lose retained state, break clocks, or disconnect USB sessions.
- Status and clear semantics are not self-describing. Interrupt, error, FIFO, stall, timeout, and sticky-status fields require external documentation before read-modify-write or clear operations.

## Unresolved Cross-Chunk References

- Lines before 13733 contain the start of `SEC_CCTL` and the SEC0 instance address list, including the tail of `REG_SEC0_SSTAT*` and the `SEC_CCTL` `BITP_*`, `LOCK`, and `NMIEN` field definitions.
- Lines after 16642 contain `USB_EP_TXTYPE`, `USB_EP0_NAKLIMIT`, and the rest of the USB generic bitfield definitions, so this chunk cannot fully document normal endpoint transfer type and subsequent USB control fields.
- The file's include guard, `_ADI_MSK` definition, integer type includes, and any device-level comments are outside this line range.
- Actual consumers and access helpers are outside this chunk. Interrupt routing, reset sequencing, clock programming, power-management transitions, eFUSE reads, and USB endpoint/DMA operation must be resolved in board-support or driver source files.
- Register reset values, reserved-bit requirements, side-effect semantics, and legal multi-bit enum combinations are not completely represented by these macros and require BF608 hardware documentation or adjacent generated metadata.


### chunk_61788dd83c0b_0007 lines 16643-19426

# Chunk Research: chunk_61788dd83c0b_0007

Source: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 16643-19426

## Scope

This chunk is the final slice of the generated Analog Devices ADSP-BF608 raw definition header. It starts in the USB controller bitfield section, then defines core-local data/instruction memory unit registers, interrupt-controller registers, core timer/debug/trace/watchpoint/performance-monitor registers, DMA peripheral aliases, DMA error channel IDs, system interrupt IDs, hardware parameter constants, trigger master/slave IDs, and the BF608 memory map. It ends by closing the `_DEF_BF608_H` include guard.

The chunk starts mid-USB register family at `USB_EP_TXTYPE`; preceding USB register address definitions and earlier USB bitfields are outside this range. It ends at the physical end of `defBF608.h`, so unresolved references after this point are cross-file or earlier-chunk references.

## APIs and Data Surface

This file exposes no functions, structs, or runtime storage. Its public interface is C preprocessor constants used by low-level firmware, board support code, startup code, interrupt code, and companion headers such as `cdefBF608.h`.

The visible macro API uses several conventions:

- `BITP_*` constants define bit positions for fields in memory-mapped registers.
- `BITM_*` constants define masks, normally wrapped in `_ADI_MSK(mask, type)` with an intended access width such as `uint8_t`, `uint16_t`, or `uint32_t`.
- `ENUM_*` constants define named field values that are already shifted into their register field position.
- Plain register-name constants such as `DMEM_CONTROL`, `EVT0`, `TCNTL`, and `PFCTL` define core MMR addresses.
- DMA alias macros such as `SPORT0_A_DMA_CFG` and `PVP0_CPDOA_DMA_STAT` map peripheral-facing names to generic `REG_DMA<n>_*` channel register names.
- `CHID_*`, `INTR_*`, `TRGM_*`, and `TRGS_*` macros publish numeric IDs for DMA error channels, system interrupts, trigger masters, and trigger slaves.
- `PARAM_*` macros expose generated device capability parameters.
- `MEM_*` macros describe BF608 memory ranges and sizes.

Major exported groups in this slice:

- USB endpoint/type, DMA, LPM, VBUS, battery-charger, PHY, and PLL/oscillator masks: `USB_EP_TXTYPE`, `USB_EP_RXTYPE`, `USB_EP0_CFGDATA`, `USB_DMA_IRQ`, `USB_DMA_CTL`, `USB_LPM_*`, `USB_VBUS_CTL`, `USB_BAT_CHG`, `USB_PHY_CTL`, and `USB_PLL_OSC`.
- Data memory unit registers and masks: `SRAM_BASE_ADDRESS`, `DMEM_CONTROL`, `DCPLB_STATUS`, `DCPLB_FAULT_STATUS`, `DCPLB_FAULT_ADDR`, `DCPLB_ADDR0` through `DCPLB_ADDR15`, `DCPLB_DATA0` through `DCPLB_DATA15`, `DTEST_COMMAND`, `DTEST_DATA0/1`, and `L1DBNKA/B_PELOC`.
- Instruction memory unit registers and masks: `IMEM_CONTROL`, `ICPLB_STATUS`, `CODE_FAULT_STATUS`, `ICPLB_FAULT_ADDR`, `CODE_FAULT_ADDR`, `ICPLB_ADDR0` through `ICPLB_ADDR15`, `ICPLB_DATA0` through `ICPLB_DATA15`, `ITEST_COMMAND`, `ITEST_DATA0/1`, and `L1IBNKA/B/C_PELOC`.
- Core interrupt-controller MMRs: event-vector slots `EVT0` through `EVT15`, `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`.
- Core timer/debug/trace/watchpoint/performance monitor MMRs: `TCNTL`, `TPERIOD`, `TSCALE`, `TCOUNT`, `DSPID`, `TBUFCTL`, `TBUFSTAT`, `TBUF`, `WPIACTL`, `WPIA*`, `WPIACNT*`, `WPDACTL`, `WPDA*`, `WPDACNT*`, `WPSTAT`, `PFCTL`, and `PFCNTR0/1`.
- DMA aliases for SPORT, SPI, RSI, SDU, link ports, UART, MDMA, EPPI, PIXC, and PVP channels, covering generic DMA channels 0 through 46 except the reserved gap at channel 12.
- Numeric interrupt definitions `INTR_SEC0_ERR` through `INTR_SWU6_EVT`, with reserved holes preserved as comments.
- Numeric trigger definitions `TRGM_*` and `TRGS_*`, plus memory map macros for internal/external, DDR, async banks, L2, per-core L1, system MMR, and per-core core-MMR ranges.

## Control Flow

There is no executable control flow. The only compile-time behavior is preprocessor substitution.

The implied consumer flow is:

1. Include `defBF608.h` directly, or include a companion header that depends on it.
2. Use raw address constants or pointer aliases from another header to access memory-mapped registers.
3. Compose register values with `BITM_*` masks, `BITP_*` shifts, and `ENUM_*` field values.
4. Route DMA, interrupts, and triggers by using the numeric `CHID_*`, `INTR_*`, `TRGM_*`, and `TRGS_*` IDs.
5. Use `PARAM_*` and `MEM_*` macros for compile-time sizing, capability checks, linker/startup configuration, or memory-region validation.

Although the header has no branches, many macros describe hardware state transitions controlled by later code: enabling cache/CPLB, changing USB DMA state, arming watchpoints, acknowledging interrupts, starting timers, and programming DMA channels.

## State and Hardware Meaning

The macros describe BF608 hardware-visible state, not C variables.

USB state in this chunk includes endpoint target/speed/protocol selection, endpoint 0 NAK timeout, endpoint configuration capabilities, USB DMA interrupt pending bits, USB DMA channel control fields, LPM attributes/control/interrupts/function address, VBUS drive control, charger-detection status/control, PHY hibernate/restore/enable, and PLL oscillator configuration.

Data-memory state includes:

- L1 data SRAM base address masking.
- Data cache and CPLB control through `DMEM_CONTROL`, including parity control/select, DAG port preference, read parity checking, cache bypass, cache bank select, data memory configuration, and DCPLB enable.
- DCPLB fault metadata through `DCPLB_STATUS` and `DCPLB_FAULT_ADDR`.
- DCPLB descriptor address/data arrays, with page size, write-through/write-back, L1/L2 cacheability, dirty state, L1 SRAM marker, user/supervisor read/write permissions, lock, and valid bits.
- Data cache/test access controls through `DTEST_COMMAND` and parity error location masks for L1 data banks A/B.

Instruction-memory state mirrors the data-memory model with instruction-specific controls: `IMEM_CONTROL` configures LRU priority reset, read parity checking, cache bypass, way locking, instruction SRAM/cache mode, and ICPLB enable. `ICPLB_STATUS`, `ICPLB_ADDR`, and `ICPLB_DATA` describe instruction CPLB faults and entries; `ITEST_COMMAND` and L1 instruction bank parity-location masks support test/parity diagnostics.

Core interrupt state includes event-vector register addresses, interrupt mask/pending/latch bits for IVG levels and unmaskable classes, `IPRIO` priority watermark, and `CEC_SID` system interrupt ID. The `INTR_*` table maps system interrupt controller inputs to numeric IDs up to `INTR_SWU6_EVT` at 139.

Timer/debug/trace/watchpoint/performance state includes timer control flags, timer period/scale/count addresses, DSP identification fields, trace buffer enable/power/overflow/compression and count fields, instruction/data watchpoint enable/range/invert/counter/action/status fields, and two performance counters controlled by `PFCTL`.

DMA alias state is structural. Each peripheral alias family maps the same register set (`DSCPTR_NXT`, `ADDRSTART`, `CFG`, `XCNT`, `XMOD`, `YCNT`, `YMOD`, `DSCPTR_CUR`, `DSCPTR_PRV`, `ADDR_CUR`, `STAT`, current counts, and bandwidth counters) onto a specific generic DMA channel. The related `CHID_*` definitions publish the same channel numbering for DMA error reporting.

Memory map state describes the BF608 as a two-core processor, with external memory from `0x00000000` to `0xBFFFFFFF`, internal memory from `0xC0000000` to `0xFFFFFFFF`, 256 MB DDR and async regions, 32 KB L2 ROM, 256 KB L2 SRAM, per-core L1 data/instruction/scratchpad regions, and system/core MMR windows.

## Dependencies

This chunk depends on earlier definitions in the same header:

- `_ADI_MSK` is defined near the top of `defBF608.h`; every `BITM_*` and `ENUM_*` macro in this chunk relies on it.
- Standard integer typedefs such as `uint8_t`, `uint16_t`, and `uint32_t` must be available according to the earlier header setup.
- Earlier USB address macros and earlier USB bitfield groups are outside this line range but are part of the same generated hardware definition surface.
- Generic DMA channel register macros `REG_DMA0_*` through `REG_DMA46_*` are referenced by the alias section but are not defined in this chunk.

Cross-file consumers include:

- `cdefBF608.h`, which casts raw address macros from this header into typed volatile pointer aliases.
- Startup, interrupt, exception, cache/CPLB, DMA, USB, and linker support code that uses these constants directly.
- Hardware documentation or generator metadata, which is required for write side effects, reset values, reserved fields, valid programming sequences, and status-clearing semantics.

## Risks and Gotchas

- The line range starts mid-USB section. `USB_EP_TXTYPE` is complete in this slice, but the surrounding USB register address map and preceding USB control/status masks are not visible here.
- Several address macros are intentional aliases: `DCPLB_FAULT_STATUS` equals `DCPLB_STATUS`, `CODE_FAULT_STATUS` equals `ICPLB_STATUS`, and `CODE_FAULT_ADDR` equals `ICPLB_FAULT_ADDR`. Tools that assume one macro per address may report false duplicates.
- `BITM_USB_LPM_CTL_EN` is defined as mask `0x0C` while `BITP_USB_LPM_CTL_EN` is 2, implying a two-bit enable field despite a singular name. Consumers must treat it as a field, not a single bit.
- `USB_LPM_IRQ` has comments missing on the `LPMST` position/mask lines, unlike adjacent LPM interrupt fields. The mask itself is still defined.
- DMA channel 12 is reserved in both alias and `CHID_*` numbering. Code that iterates contiguous aliases by macro name cannot assume a peripheral for every channel number.
- `PARAM_L1DM0_L1_BASE_ADDRESS` is a decimal-looking constant `1111111110`, unlike the hex `MEM_*` addresses. It may be generated metadata rather than a directly usable physical address; consumers should verify intended base/radix before using it for address arithmetic.
- The core MMR ranges for `MEM_C0_BASE_MMR_CORE` and `MEM_C1_BASE_MMR_CORE` are both `0xFFE00000` to `0xFFFFFFFF`. That likely reflects per-core local address views, but naive global-memory-map tools may treat them as overlapping physical regions.
- `MEM_SIZE_ASYNC_*` macros use `0x4000000` rather than zero-padded `0x04000000`; the value is correct for 64 MB but string-format-sensitive scripts may need normalization.
- Many fields imply sticky, write-one-to-clear, or hardware-side-effect behavior (`TCNTL_INT`, `USB_DMA_CTL_EN`, `USB_DMA_CTL_ERR`, `TBUFCTL_OVF`, `WPSTAT_*`, interrupt latch bits). This header only gives encodings; safe read/modify/write policy is external.
- Because `ENUM_*` values are already shifted into position, callers must not shift them again by the matching `BITP_*` value.

## Unresolved Cross-Chunk References

- Earlier chunks define the include guard, `_ADI_MSK`, integer-type inclusion policy, and the USB register/address definitions preceding `USB_EP_TXTYPE`.
- Earlier chunks define the generic `REG_DMA<n>_*` channel register macros used by every DMA alias from `SPORT0_A_DMA_*` through `PVP0_CPDOA_DMA_*`.
- Hardware reset values, reserved-bit requirements, cache/CPLB invalidation ordering, interrupt acknowledge rules, USB DMA programming sequences, and trigger-routing side effects are not encoded in this chunk.
- Adjacent USB sections before line 16643 must be merged with this chunk for a full USB0 register model.
- Companion `cdefBF608.h` pointer aliases and any board/startup/linker code must be checked to see which raw macros from this chunk are actually dereferenced or used for memory layout.
- There is no later chunk for `defBF608.h`; line 19426 closes the header.

