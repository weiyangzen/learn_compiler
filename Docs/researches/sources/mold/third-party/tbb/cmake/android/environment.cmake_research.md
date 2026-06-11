# Research: sources/mold/third-party/tbb/cmake/android/environment.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/android/environment.cmake`
Defines shared Android-device helpers: fixed device test directory, `adb` discovery, `execute_on_device(cmd)`, and `transfer_data(data_path)`. It is the base dependency for Android launch and cleanup scripts. Risk is shell/path fragility because commands are passed as single strings to `adb shell`, and configuration hard-fails if `adb` is absent.
