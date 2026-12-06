# gpui-ce 0.3.0 on wgpu 31 (temporary backport)

This branch is **not** gpui-ce. It is a temporary backport that lets
[aulos](https://github.com/M0Rf30/aulos) use the published gpui-ce 0.3.0 crates
and [lactea](https://github.com/M0Rf30/lactea) (wgpu 31) on **one** wgpu: gpui's
`wgpu::Device`/`Queue`/`Texture` are then lactea's own types, so the visualizer
renders straight into a texture gpui composites, with no raw Vulkan/Metal handles
and no copy.

It holds the published `gpui_ce_wgpu` 0.3.0 sources (from crates.io, published from
a commit that is not in gpui-ce's git history) with the wgpu 29 → 31 port applied.
The same port for gpui-ce's `main` is on the `wgpu-31` branch.

Only `gpui_ce_wgpu` needed changes: the other 0.3.0 crates use wgpu through its
`gpui_ce_wgpu::wgpu` re-export and compile unchanged. Use it with the same name and
version (0.3.0) through a patch, pinned by revision:

```toml
[patch.crates-io]
gpui_ce_wgpu = { git = "https://github.com/M0Rf30/gpui-ce", rev = "<commit of this branch>" }
```

The wgpu port, in short: new descriptor fields set to their old behaviour,
`Queue::present`, fallible `get_mapped_range`, `has_srgb_suffix`, split shader-stage
flags, `Queue::submit` returning no index on WebGPU (handled in
`frame::render_to_view`), the extra arguments of the CoreVideo/D3D12 imports, and
`PreMultiplied` for Metal surfaces.

Remove this branch once gpui-ce releases on wgpu 31.
