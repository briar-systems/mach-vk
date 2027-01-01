# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.15.0] - 2026-12-31

### Added
- `VK_KHR_external_memory_fd`: POSIX opaque-FD external memory export and property query bindings (`#84`).
- `VK_KHR_external_semaphore_fd`: POSIX opaque-FD external semaphore export and import bindings (`#84`).
- `VK_EXT_pci_bus_info`: `PhysicalDevicePCIBusInfoPropertiesEXT` and related constants for PCI device matching (`#84`).
- `VK_KHR_external_memory_win32`: Win32 handle external memory export, import, and property query bindings (`#85`).
- `VK_KHR_external_semaphore_win32`: Win32 handle external semaphore export and import bindings (`#85`).
- `VK_EXT_external_memory_dma_buf`: `EXTERNAL_MEMORY_HANDLE_TYPE_DMA_BUF_BIT_EXT` and extension constants (`#85`).
- `VK_EXT_queue_family_foreign`: `QUEUE_FAMILY_FOREIGN_EXT` and extension constants (`#85`).

## [0.14.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.13.0] - 2026-12-22

### Added
- `VK_KHR_shader_bfloat16`: its features, `PhysicalDeviceShaderBfloat16FeaturesKHR`, and `COMPONENT_TYPE_BFLOAT16_KHR`, by which a device lists the matrix sizes it multiplies in bfloat16 (#80).

## [0.12.0] - 2026-12-22

### Added
- `VK_KHR_cooperative_matrix`: its features and properties, and `vkGetPhysicalDeviceCooperativeMatrixPropertiesKHR`, which lists the matrix sizes and types a device multiplies (#77).

## [0.11.0] - 2026-12-20

### Added
- Caller-owned global, instance and device command tables let applications keep independent dispatch for multiple Vulkan devices. The existing process-wide loaders remain available.

## [0.10.0] - 2026-12-11

### Changed
- **Breaking: requires mach 8 and builds against std 10.9.0** (briar-systems/mach#5311). `[project].mach` moves from `^7` to `^8` in the library and the demo, and the std pin lives in `mach.toml` as `pin`, where it was a `dep/std` gitlink. `.gitmodules` is gone and `dep/` is ignored, so `mach dep pull .` realizes it.
- **Breaking: every function type Vulkan implements or calls is called by the platform's C convention.** mach 8 calls a function type with no `#[convention]` by mach's own convention. Each `vk.c` pointer is now typed by a generated `#[convention("platform")]` alias carrying its Khronos name (`vkCreateInstance: PFN_vkCreateInstance`). `GetInstanceProcAddr`, `GetDeviceProcAddr` and the PFN callback aliases (`AllocationFunction`, `DebugUtilsMessengerCallbackEXT` and the rest) are marked platform. A mach function named where one is expected is converted to it. An address cast to one of them must come from C, and a pointer stored in a `fun(...)` of the consumer's own must use the alias.

## [0.9.0] - 2026-12-03

### Changed
- vk builds with mach 7. Its manifests take mach 7 keys and the library's output names its suffix. The example states its link axes as lists, picks each entry's key per system, names the gnu environment on linux and names the macOS loader by install name.
- The bindings are imported by source path (#66).
- CI and CD are the template CI and CD, which never package the test-only `tests` artifact.
- std is selected by release, `^10.5.0`, and pinned at std 10.5.0, so the release reproduces from its tag.
- CI and CD run on mach 7.7.0, the oldest compiler std 10.5.0 accepts.

### Fixed
- Library archives are no longer all named `-target`, each overwriting the last.

## [0.8.0] - 2026-09-30

### Added
- The `linux-aarch64` target (`isa = "aarch64"`, `os = "linux"`, `abi = "aapcs64"`) in the library and the example, built and tested natively on an `ubuntu-24.04-arm` CI leg (#62). The loader link is already ISA-agnostic, so no binding or link entry changed.

## [0.7.0] - 2026-09-26

### Changed
- **Breaking: builds against std 9.0.0 and requires mach 6** (#58). `[dep.std]` moves from `^8.0` to `^9.0`, realized to v9.0.0 by the committed `dep/std` gitlink, and `[project].mach` rises from `^5.12` to `^6`, which std 9 requires. Resolution is flat, so a consumer of mach-vk must move to std 9 and mach 6 with it. No binding changed. The example in `demo/example/` states `mach = "^6"` and pins std at `tag/v9.0.0`.
- test: the tests `tools/gen.py` emits are named with identifiers (`test subject__case`), as mach 6 requires, and pruned to the mach 6 test policy, from 7 to 3 (#58). The handle-size test (a `ptr` alias) and the loaded-pointer call test (the compiler's indirect call) are dropped, the two enum tests fold into `enums__registry_values` with one value per derivation, and the nil and stub loader tests fold into `load__counts_resolved`, with the loader fixtures `#[testing]`. `src/` is regenerated.
- ci: the generate job and the lib legs seed mach v6.0.0 until the family pin moves (briar-systems/.github#103) (#58).
- docs: the README's dependency stanza names `version = "^0.7.0"`.

## [0.6.1] - 2026-09-25

### Changed
- The library surface moves from `src/vk.mach` to `src/lib/vk.mach`, following the family layout for artifact entries (#53). A bare `use vk;` is unaffected, since it binds the default artifact's entry wherever that lives, and every other module path (`vk.c`, `vk.types`, `vk.enums`, `vk.structs`) is unchanged. The entry module's own full path becomes `vk.lib.vk` in place of `vk.vk`. `src/lib/` is the artifact that builds a compiled library to ship, not the surface a direct dependency names, so a dependency imports the bare `use vk;`. `tools/gen.py` writes the surface to `src/lib/vk.mach`, and `mach test . --list` collects the same 7 tests as before.
- The worked example leaves the library for `demo/example/`, its own project with its own std pin and a path dependency on the repository root, so the library declares no binary and no loader link (#53). `[artifact.example]` and the `[link.vulkan-*]` entries move to the example's manifest, and it imports the bare `use vk;` like any consumer. A consumer that relied on the library's manifest to link the Vulkan loader now declares that link itself, or passes a proc-address hook such as GLFW's instead. CI builds it as a subproject on every leg and runs it against each leg's loader, and the library's release build for every target is back in the standard all-targets phase.

### Fixed
- The README's dependency stanza selects releases with `version = "^0.6.0"`, as `mach dep add` writes it, in place of following `branch/main`. It shows the `mach dep add` command first, so the stanza stays what a consumer actually gets (#47).

## [0.6.0] - 2026-09-25

### Changed
- Breaking: std is declared as `^8.1` with the `dep/std` gitlink at v8.1.0 (64ebcff), and `[project].mach` rises to `^5.12`, which std 8 requires. Resolution is flat, so a consumer of vk must move to mach-std 8 and mach 5.12 with it. CI seeds mach v5.12.0 on every job until the family pin moves. No source changed: the bindings and the example use none of the `io.runtime`, allocator, `data.toml` or `buffers.SecretSource` surface std 7 and 8 reshaped. std 8.1 is the floor because 7.5.0 through 8.0.0 overwrite the thread pointer glibc set, so the example, which links the system Vulkan loader, segfaults on linux under those versions (mach-std#915). Under mach 5.12 `mach test .` collects the same 7 tests as before, since the library reaches every module that declares one (#48).

## [0.5.0] - 2026-09-19

### Changed
- Moved std to 6.0.0, declared as the range `^6.0` with the `dep/std` gitlink (980386e) as the pin. std 6 is a major, and a root project's std override replaces every dependency's std, so a consumer on std 6 could not use this library while it declared std 5. No source change was needed: the bindings and the example use only `std.runtime`, `std.print`, `std.process.env` and `std.types`, none of the sort, heap, map, set, constant-time or buffers surface std 6 reshaped. `[project].mach` rises to `^5.9`, the family seed, and the code was verified on mach 5.9.0.

## [0.4.0] - 2026-09-19

### Changed
- Moved std to 5.7.1, declared as the range `^5.7.1` with the `dep/std` gitlink as the pin. An exact tag below a root's range conflicts on every std minor, and a range resolves alongside a root written by `mach init`. A root project's std override replaces every dependency's std, so a consumer on std 5 could not use this library while it pinned std 4. No source change was needed: the bindings and the example touch none of the clock, cancellation, timer or `buffers.Source` surface std 5 reshaped. `[project].mach` rises to `^5.5.2`, the floor std 5.7.1 itself requires, and the code was verified on exactly mach 5.5.2.
- Release runs are serialized per tag, as the shared release workflow now requires. A duplicate tag-push delivery waits and then ends with nothing to do.
- The manifest declares a compiler range, so mach 5.3 and later build it without a warning. It is `^5.5.2` in this release.
- The copyright belongs to Briar Systems LLC.
- Releases publish through the family's shared release workflow. A pushed `v*` tag runs the version and changelog checks, the full CI tier, and then publishes the GitHub release with the version's changelog section as notes.

## [0.3.1] - 2026-09-16

### Changed
- Moved std to 4.0.0. No source change was needed, since the bindings and the example use none of the names std 4 removed or moved. Building with std 4.0.0 needs mach 5.2.0 or later.

### Fixed
- The README states the bare `use vk;` rule as mach defines it, the entry shared by the default library artifacts, and links mach's description.

## [0.3.0] - 2026-09-16

### Changed
- Migrated to Mach 5.0 and std 2.1.0. The manifest states complete profiles and default markers, std is pinned by its `dep/std` gitlink in place of `mach.lock`, and CI pulls with `mach dep pull .`. Consumers declare the dependency as `[dep.vk]`.
- The generator reserves the Mach 5 keywords (`sel`, `tag`, `each`, `error`, `in`). No generated identifier changed.
- The example reads `VK_EXAMPLE_LINK_ONLY` through the std 2.1 `res[opt[usize], EnvError]` surface.
- Moved std to 3.2.0. No source change was needed, since the bindings and the example use none of the io runtime surface std 3 reshaped. Building with std 3.2.0 needs mach 5.1.0 or later.
- CI follows the family contract (briar-systems/mach#3447). One `ci.yml` calls the shared tiered library workflow and ends in a `gate` job. Pull requests into dev run the linux leg and the generation drift check, and pull requests into main also run the Windows and Darwin loader legs. `mach fmt --check` now runs.
- `tools/gen.py` pipes its output through `mach fmt -`, so the committed sources are exactly what the formatter writes. The sources were reformatted once to match.

## [0.2.0] - 2026-08-08

### Added
- The worked example moved from a `test/smoke` sub-project to a root `example` artifact, so the library no longer path-depends on its own parent. That shape was unusable on a Windows host and blocked the Windows loader leg.

### Changed
- CI builds and runs the example natively on Linux, Windows, and Darwin, and cross-builds the library for all three targets.

Released so consumers can reach the surface and swapchain declarations from `main`. boom needs them for its Vulkan renderer (briar-systems/boom#27).

### Changed
- manifest: Re-touched to RFC-exact totality per mach#1964/mach#1979.

## [0.1.0] - 2026-07-07

### Changed
- manifest: Migrated manifest format to V2 and configured Vulkan static library artifact.
