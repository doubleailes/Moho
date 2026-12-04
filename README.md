# Moho

A renderer-agnostic scene index over [openusd](https://github.com/mxpv/openusd)
stages, in the model of Hydra 2.0. Moho sits between a composed USD stage and
the renderers that draw it: it hands out prims as lazily evaluated data
sources, reports what changed down to the data locator, and owns the time
everything is read at.

It is named after the Mohorovičić discontinuity, the boundary between the
Earth's crust and mantle. [Mantle](https://github.com/doubleailes/mantle), the
DCC, feeds it. [Crust](https://github.com/doubleailes/crust-render), the path
tracer, and Obsidian, the GPU viewport, consume it.

Status: being moved into openusd as `openusd-imaging`, then retired (below).
See `ROADMAP.md` and `docs/architecture.md`.

## Moving into openusd

Moho is moving into openusd as its `openusd-imaging` crate, following the
plan agreed in [mxpv/openusd#200](https://github.com/mxpv/openusd/issues/200)
([the plan](https://github.com/mxpv/openusd/issues/200#issuecomment-7213936329)).
Each step ports Moho's code to C++'s layout (`hd`, `hdsi`, `usd_imaging`),
at strict Hydra parity: Moho's additions (`__usdAttributes`,
`__usdRelationships`, `__usdMetersPerUnit`) stay out.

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
| The Hydra parity test | [#236](https://github.com/mxpv/openusd/pull/236) | In review |
| One test binary for `openusd-imaging` (Windows CI time) | [#241](https://github.com/mxpv/openusd/pull/241) | In review |
| Render control (`openusd_imaging::render`, from `moho-render`) | [#240](https://github.com/mxpv/openusd/pull/240) | In review, on mxpv/openusd#241 |

The parity test of #236 replaces `tools/parity/` and
`docs/hydra-parity-check.md`: it commits C++ dumps over openusd-imaging's
test scenes and `usd-wg-assets`, and checks the Rust chain against them in
CI. Porting found differences Moho has too, fixed upstream only: the
flattening's recent-prims cache, time-varying flags kept across resyncs,
mistyped attribute values read as empty, and C++'s scene index plugin
order. openusd's maintainer also reworked the stage scene index while
merging it (adapters composed over the prim data, asset paths resolved as
C++ does), and the renderer side after mxpv/openusd#239: `create_renderer` builds the
merging index the host adds its inputs to, as `UsdImagingGLEngine` does,
and a filter's phase belongs to whoever registers it.

Left:

- **Render control.** `moho-render` becomes the `render` module of
  `openusd-imaging` (mxpv/openusd#240), as agreed in
  [#200](https://github.com/mxpv/openusd/issues/200#issuecomment-7287490898).
  wgpu stays out of openusd for now: `moho-render-wgpu` moves into Rekall.
- **Follow-ups found by the port:** the scene index create args a renderer
  plugin hands its filters (`GetSceneIndexCreateArgs`), `HdDataSourceHash`
  (for instance group names), and time samples interpolated as `GfLerp`
  does ([mxpv/openusd#237](https://github.com/mxpv/openusd/issues/237)).
- **Rekall moves off Moho**, onto `openusd` and `openusd-imaging` (render
  control included) directly, as a C++ application uses OpenUSD with nothing in
  between.

Moho is then retired: it gets fixes only as Rekall needs them until then,
and new work goes to openusd.

## License

MIT
