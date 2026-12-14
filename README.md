# Moho

> [!WARNING]
> **Moho is archived.** This repository is read-only and no longer
> maintained. Moho now lives in openusd as the
> [`openusd-imaging`](https://github.com/mxpv/openusd/tree/main/crates/openusd-imaging)
> crate: use it instead, and send issues and pull requests to
> [mxpv/openusd](https://github.com/mxpv/openusd).

A renderer-agnostic scene index over [openusd](https://github.com/mxpv/openusd)
stages, in the model of Hydra 2.0. Moho sits between a composed USD stage and
the renderers that draw it: it hands out prims as lazily evaluated data
sources, reports what changed down to the data locator, and owns the time
everything is read at.

It is named after the Mohorovičić discontinuity, the boundary between the
Earth's crust and mantle. [Mantle](https://github.com/doubleailes/mantle), the
DCC, feeds it. [Crust](https://github.com/doubleailes/crust-render), the path
tracer, and Obsidian, the GPU viewport, consume it.

Status: **retired.** Moho now lives in openusd as the
[`openusd-imaging`](https://github.com/mxpv/openusd/tree/main/crates/openusd-imaging)
crate. Use it instead: new work and fixes go there, and this repository is
archived.

## Moved into openusd

Moho moved into openusd as its `openusd-imaging` crate, following the plan
agreed in [mxpv/openusd#200](https://github.com/mxpv/openusd/issues/200)
([the plan](https://github.com/mxpv/openusd/issues/200#issuecomment-7213936329)).
Each step ported Moho's code to C++'s layout (`hd`, `hdsi`, `usd_imaging`),
at strict Hydra parity: Moho's additions (`__usdAttributes`,
`__usdRelationships`, `__usdMetersPerUnit`) stayed out.

| Step | Pull request | State |
|---|---|---|
| `tf::HashState::combine` | [#225](https://github.com/mxpv/openusd/pull/225) | Merged |
| Hydra's core (`hd`) | [#230](https://github.com/mxpv/openusd/pull/230) | Merged |
| Merging, flattening, dependency forwarding | [#231](https://github.com/mxpv/openusd/pull/231) | Merged |
| The `hdsi` filters, collection expressions | [#232](https://github.com/mxpv/openusd/pull/232) | Merged |
| The stage scene index, geometry adapters | [#233](https://github.com/mxpv/openusd/pull/233) | Merged |
| Camera, material, light, render and instancer adapters | [#234](https://github.com/mxpv/openusd/pull/234) | Merged |
| UsdImaging's filters, instancing, `chain::standard` | [#235](https://github.com/mxpv/openusd/pull/235) | Merged |
| Renderers, plugins and their filters | [#239](https://github.com/mxpv/openusd/pull/239) | Merged |
| Render control (`openusd_imaging::render`, from `moho-render`), with one test binary for `openusd-imaging` (from #241) | [#240](https://github.com/mxpv/openusd/pull/240) | Merged |
| Time samples interpolated as `GfLerp` does | [#237](https://github.com/mxpv/openusd/issues/237) | Done |
| The Hydra parity test | [#236](https://github.com/mxpv/openusd/pull/236) | In review |
| UsdImaging's render settings schema | [#244](https://github.com/mxpv/openusd/pull/244) | Merged |

The parity test of #236 replaces `tools/parity/` and
`docs/hydra-parity-check.md`: it commits C++ dumps over openusd-imaging's
test scenes and `usd-wg-assets`, and checks the Rust chain against them in
CI. Porting found differences Moho has too, fixed upstream only: the
flattening's recent-prims cache, time-varying flags kept across resyncs,
mistyped attribute values read as empty, and C++'s scene index plugin
order. openusd's maintainer also reworked the stage scene index while
merging it (adapters composed over the prim data, asset paths resolved as
C++ does), and the renderer side after mxpv/openusd#239: `create_renderer`
builds the merging index the host adds its inputs to, as
`UsdImagingGLEngine` does, and a filter's phase belongs to whoever
registers it.

## Where Moho's pieces went

| Moho | Now |
|---|---|
| `moho` (the scene index, `chain::standard`) | `openusd-imaging`'s `hd`, `hdsi` and `usd_imaging` modules |
| `moho-render` (render control) | `openusd_imaging::render` |
| `moho-render-wgpu` | Rekall's `render-wgpu` crate (wgpu stays out of openusd) |
| `__usdMetersPerUnit` | Rekall's `stage-unit` renderer filter |
| `__usdAttributes`, `__usdRelationships` | Dropped (Hydra has no equivalent) |
| `moho::openusd` re-exports, one pin for the stack | Dropped: consumers pin openusd themselves |
| `tools/parity/`, `crates/moho-parity` | openusd-imaging's parity test (#236) |

Rekall, Moho's consumer, moves onto `openusd` and `openusd-imaging`
directly, with nothing in between, in
[doubleailes/Rekall#279](https://github.com/doubleailes/Rekall/pull/279).

## License

MIT
