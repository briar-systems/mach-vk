# mach-vk

Mach declarations for [Vulkan](https://registry.khronos.org/vulkan/): the raw
Vulkan C ABI expressed in pure Mach — types, handles, enums, structs, and a
dynamically loaded command table — generated from the Khronos `vk.xml` registry.
Project id is `vk`, so consumers reach everything as `vk.*`.

Same philosophy as [mach-gl](https://github.com/briar-systems/mach-gl): no
wrapped library, no C in the tree, nothing linked at the binding level. Vulkan
is declared, not vendored; every command is resolved at runtime through the
standard loader chain a consumer drives.

> **Status: core and WSI generated.** `tools/gen.py` emits the full core Vulkan
> surface (1.0–1.3) plus a curated extension allowlist — surface, swapchain, the
> xlib/wayland/win32/metal platform surfaces, debug_utils,
> cooperative_matrix, shader_bfloat16, external_memory_fd,
> external_semaphore_fd, pci_bus_info, external_memory_win32,
> external_semaphore_win32, external_memory_dma_buf, and
> queue_family_foreign — from a pinned `vk.xml`; the committed
> `src/*.mach` are its output. Video and Vulkan SC are not generated. See [`tools/README.md`](tools/README.md).

```mach
use vk.lib.vk;

# gipa is the platform's vkGetInstanceProcAddr — obtained from the Vulkan loader
# (libvulkan.so.1 / vulkan-1.dll) or a windowing layer that exposes it.
fun example(gipa: vk.GetInstanceProcAddr) {
    vk.load_global(gipa);

    var api: u32 = 0;
    vk.vkEnumerateInstanceVersion(?api);
    # ... create an instance, vk.load_instance(gipa, instance), select a device,
    #     vk.load_device(gdpa, device), then record and submit work.
}
```

Consuming projects vendor the declarations as a normal Mach dependency. There is
no system link requirement: `mach-vk` declares no `libs` and forces none on
consumers. The consumer owns the loader — dynamic-linking `libvulkan`, `dlopen`,
or a windowing library's proc-address hook are all equally valid.

Add it with `mach dep add`, which declares the dependency at a caret range over
the newest compatible release and realizes it. The dependency key is the
project id:

```sh
mach dep add . vk --git https://github.com/briar-systems/mach-vk
```

That writes this stanza to `mach.toml`:

```toml
[dep.vk]
git = "https://github.com/briar-systems/mach-vk"
version = "^0.13.0"
```

## Goals

- Coverage of the core Vulkan API surface (1.0–1.3) plus the WSI and debugging
  extensions a renderer actually needs, generated mechanically from the pinned
  Khronos registry (`tools/vk.xml`).
- Zero-cost: raw declarations over a table of loaded function pointers; no
  allocation, no registries, no hidden state beyond the pointers the loaders
  fill.
- C-faithful types and C names — any Vulkan reference maps directly. Opaque
  handles are `ptr`, transparent structs are `rec`s with identical layout.
- Loader-agnostic: anything that can produce a `vkGetInstanceProcAddr` drives
  the whole chain.

## Non-goals

- A safety layer or high-level renderer. mach-vk is raw declarations; validation,
  RAII, and an ergonomic API belong in the engine's RHI, not the binding.
- Window-surface creation beyond what pairs with a windowing library. Surface
  creation is a sibling concern owned by the windowing layer — the Vulkan-WSI
  interop point is `glfwCreateWindowSurface` in
  [mach-glfw](https://github.com/briar-systems/mach-glfw), not mach-vk.
- Shader compilation — see [Shaders](#shaders).

## Loading

Vulkan commands cannot be linked; an implementation exposes them only through
the loader chain, and mach-vk mirrors that chain directly:

1. The consumer provides the bootstrap `vkGetInstanceProcAddr` (`vk.load_global`
   passes it a nil instance to resolve the instanceless global commands —
   `vkCreateInstance`, `vkEnumerateInstance*`).
2. After `vkCreateInstance`, `vk.load_instance(gipa, instance)` resolves the
   instance-level commands.
3. After `vkCreateDevice`, `vk.load_device(gdpa, device)` narrows the
   device-level commands through `vkGetDeviceProcAddr`, skipping the instance
   dispatch trampoline for hot paths.

A command the running implementation does not export stays `nil`; calling one is
the same contract as in C. The raw table is reachable as `vk.c.vkCreateInstance`
for anyone who wants C names.

### Caller-owned dispatch

For multiple instances or devices, keep one command table per handle. These loaders overwrite only the supplied table. Their return value counts resolved commands. Check the entries your application needs before calling them.

```mach
use vk.lib.vk;

fun resolve(out: *vk.DeviceDispatch, gipa: vk.GetInstanceProcAddr, instance: vk.Instance, device: vk.Device) u1 {
    val gdpa: vk.GetDeviceProcAddr = gipa(instance, "vkGetDeviceProcAddr"):~vk.GetDeviceProcAddr;
    if (gdpa == nil) { ret 0; }

    vk.load_device_into(out, gdpa, device);
    ret out.vkQueueSubmit != nil;
}
```

Use `vk.load_global_into(?globals, gipa)` with a `vk.Global` and `vk.load_instance_into(?commands, gipa, instance)` with a `vk.InstanceDispatch` for the earlier stages. A missing command is nil even if a previous load resolved that entry. Keep the loader and corresponding handles alive while using their commands. Finish loading before sharing a table with readers.

## Architecture

Everything between the loaders and the surface is generated by `tools/gen.py`
from the vendored registry; `tools/gen.py check` regenerates and diffs, and fails
if the committed sources drift from the pinned `vk.xml`.

```
src/
  types.mach    opaque handle aliases (generated); a leaf layer, imports nothing
  enums.mach    enumerant, bitmask, and extension-name constants (generated)
  structs.mach  struct and union records with C-identical layout, plus the PFN_*
                callback aliases, called by the platform's C convention
                (generated)
  c.mach        raw command table + loaders (generated): one pub var function
                pointer per command, typed by its `#[convention("platform")]`
                PFN_vk* alias, plus load_global / load_instance / load_device
  lib/
    vk.mach     library surface and artifact entry (generated): re-exports
                every symbol under vk.*, keeping vk.c reachable for C names
tools/
  gen.py        registry generator; emits all generated sources
  vk.xml        pinned Khronos registry snapshot
demo/
  example/      the worked example, its own project: links a real Vulkan
                loader and drives the binding against a live ICD; see Tests
```

A consumer imports the surface by its source path, `use vk.lib.vk;`, which binds it
as `vk`. The example is such a consumer. The surface carries
`use std.runtime;` so a library `mach test` links a runnable binary.

See [`tools/README.md`](tools/README.md) for the generation approach and the
`vk.xml` pin.

## Shaders

Vulkan consumes [SPIR-V](https://registry.khronos.org/SPIR-V/), not source. Until
the Mach compiler grows its planned SPIR-V target, shaders are compiled offline
(e.g. `glslc` from the Vulkan SDK) as an asset-pipeline step. That is a temporary
toolchain dependency of a project's build, **not** a binding concern: mach-vk
declares the API that consumes SPIR-V modules and nothing about producing them.

## Platforms

The declarations are platform-agnostic — the Vulkan ABI is identical across
operating systems, so one generated surface serves all of them. What varies is
the loader/ICD story, which the consumer owns: the platform's Vulkan
implementation (`libvulkan.so.1` + an ICD, MoltenVK's `libMoltenVK.dylib`,
`vulkan-1.dll` + an ICD) resolves `vkGetInstanceProcAddr`, and mach-vk chains
from there.

The Mach compiler currently targets the `x86_64`, `aarch64`, and `riscv64` ISAs
across `linux`, `darwin`, and `windows`; `mach.toml` declares the
`x86_64` triples and linux `aarch64`, which are exercised today, and the bindings compile for any
target the toolchain supports.

Loader linking is verified by running the example, `mach run demo/example`,
on each declared triple: it links and runs against the system loader on linux, x86_64 and aarch64 (full session via the
lavapipe software ICD), windows (link-only; headless runners have the loader
but no ICD), and macOS (against Homebrew's MoltenVK, full session when the
runner exposes a GPU, link-only otherwise). Anything beyond those triples is
declared, not verified.

## Tests

`test` blocks are display-free and need no Vulkan loader: they resolve the
command table with stub loaders (a nil loader must leave the table nil and
report zero; a counting loader must resolve every command) and call through the
table into a Mach-implemented fake, which pins the loaded-pointer call ABI
without a Vulkan implementation present.

Paths that need a live loader and a real ICD live in the example, a separate
project under `demo/example/`. The library declares no binary and links no
loader, and the example consumes it the way any project would: `[dep.vk]` is a
path dependency on this checkout, `../..`, beside its own pin of std. Build and
run it from the repository root:

```sh
mach dep pull demo/example
mach build demo/example
mach run demo/example
```

A path dependency is a copy, so run `mach dep pull demo/example` again after
changing the bindings. Set `VK_EXAMPLE_LINK_ONLY=1` to stop after the loader
and the `vkGetInstanceProcAddr` chain on a machine with no ICD.

The example doubles as the reference bootstrap. It shows the whole chain a
consumer owns: declaring `vkGetInstanceProcAddr`, linking the platform loader
through `[link.vulkan-*]` entries in its own manifest, and driving `load_global`, `load_instance`
and `load_device` to a live device and queue.
