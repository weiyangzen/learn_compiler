# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/mixer.cc

## Purpose
`mixer.cc` provides a small OSS `/dev/mixer` compatibility handler backed by Windows multimedia APIs. It rejects byte-stream reads and writes, validates that some audio device exists at open time, implements selected mixer ioctls, and maps OSS volume percentages to WinMM volume words.

## Important APIs/Data Structures
- `fhandler_dev_mixer::open` validates `O_RDONLY`, `O_WRONLY`, or `O_RDWR`, checks for wave input or output devices, opens a null backing handle, and initializes `rec_source`.
- `write` and `read` are unsupported data operations and fail with `EINVAL`.
- `ioctl` handles OSS mixer device masks, recording masks, stereo device masks, capabilities, recording source, master volume read/write, and default read/write behavior for unsupported mixer devices.
- `volume_oss_to_winmm` converts OSS left/right 0-100 values packed in an integer into a WinMM 16-bit-per-channel `DWORD`.
- `volume_winmm_to_oss` converts the WinMM `DWORD` representation back to OSS percentage channels.

## Control Flow
Opening `/dev/mixer` checks access mode and calls `waveInGetNumDevs` and `waveOutGetNumDevs`. If no wave devices exist, it reports `ENXIO`; invalid access modes report `EINVAL`. On success it uses `open_null` so the descriptor has normal file-handle behavior without exposing a data stream.

The handler implements mixer behavior entirely through `ioctl`. Static capability queries return masks for master volume, microphone, and line input, plus exclusive input capability. Recording source writes are a dummy state update: zero or microphone selects `SOUND_MIXER_MIC`, while line selects `SOUND_MIXER_LINE`; reads return the corresponding OSS bit.

Master volume writes retrieve the preferred wave mapper device, query output capabilities, convert OSS percentages to WinMM volume, collapse to mono if the device lacks left/right volume support, and calls `waveOutSetVolume`. Master volume reads query the current mapper volume with `waveOutGetVolume`, duplicates mono values if necessary, and converts back to OSS format. Unknown mixer read commands return zero for known OSS device slots, unknown mixer write commands are ignored, and unrelated commands fail with `EINVAL`.

## Dependencies
- OSS mixer constants from `<sys/soundcard.h>`, including `SOUND_MIXER_*`, `SOUND_MASK_*`, `MIXER_READ`, `MIXER_WRITE`, and `SOUND_CAP_EXCL_INPUT`.
- WinMM APIs and definitions: `waveInGetNumDevs`, `waveOutGetNumDevs`, `waveOutMessage`, `waveOutGetDevCaps`, `waveOutGetVolume`, `waveOutSetVolume`, `WAVE_MAPPER`, `DRVM_MAPPER_PREFERRED_GET`, `WAVECAPS_LRVOLUME`, and `WAVEOUTCAPS`.
- Cygwin fhandler base, path, dtable, cygheap, and errno helpers.

## Integration Points
- `/dev/mixer` pairs with `/dev/dsp` as OSS compatibility for applications expecting legacy audio device files.
- `open_null` supplies descriptor semantics while all meaningful control happens through `ioctl`.
- `rec_source` stores a per-handler dummy recording source state because this implementation does not configure a real Windows recording mux.
- Volume ioctls affect the preferred Windows wave output mapper, not a per-descriptor stream.

## Risks
- Recording source support is explicitly dummy behavior; applications expecting hardware input routing may observe only state echoing.
- Master volume control is global to the wave mapper and can affect other applications or be affected externally.
- Devices without independent left/right volume collapse stereo OSS values to one channel value.
- Unsupported mixer commands have mixed behavior: known OSS read slots return zero, known write slots succeed without action, and unknown commands fail.

## Test/Build Signals
- Builds need WinMM mapper and device capability definitions from the multimedia headers.
- Open tests should cover valid access modes, invalid modes, and no-device `ENXIO`.
- Ioctl tests should cover device masks, recording source read/write, volume read/write, mono-capability fallback, unsupported known mixer slots, and invalid commands.
- Read/write tests should verify both fail with `EINVAL`.
