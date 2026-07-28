# vulkan-1 import library (Windows), for mcpp-index

`lib/vulkan-1.lib` is an **import library only** — symbol stubs, no code. It is
generated from `vulkan-1.def`, which is Khronos' own export list shipped in
Vulkan-Loader at `loader/vulkan-1.def` (tag `vulkan-sdk-1.4.357.0`), with:

    llvm-dlltool -d vulkan-1.def -l lib/vulkan-1.lib -m i386:x86-64

Anyone can reproduce it from the upstream tarball with one command.

## Why this instead of building the loader

On Windows the loader's initialization primitives are created in `DllMain`
(`loader_windows.c`), which a static library never gets — the first API call
then takes an uninitialized CRITICAL_SECTION and faults. Upstream's only static
option, `APPLE_STATIC_LOADER`, is gated to macOS for this reason.

The supported Windows arrangement is the ordinary one: link the import library
and let the system `vulkan-1.dll`, installed by any GPU driver, do the ICD
loading. That is what this artifact provides.
