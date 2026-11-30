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
| Camera, material, light, render and instancer adapters | [#234](https://github.com/mxpv/openusd/pull/234) | In review |
| UsdImaging's filters, instancing, `chain::standard` | [#235](https://github.com/mxpv/openusd/pull/235) | In review |
| The Hydra parity test | [#236](https://github.com/mxpv/openusd/pull/236) | In review |
| Renderers, plugins and their filters | [#239](https://github.com/mxpv/openusd/pull/239) | In review |

The parity test of #236 replaces `tools/parity/` and
`docs/hydra-parity-check.md`: it commits C++ dumps over openusd-imaging's
test scenes and `usd-wg-assets`, and checks the Rust chain against them in
CI. Porting found differences Moho has too, fixed upstream only: the
flattening's recent-prims cache, time-varying flags kept across resyncs,
mistyped attribute values read as empty, and C++'s scene index plugin
order. openusd's maintainer also reworked the stage scene index while
merging it (adapters composed over the prim data, asset paths resolved as
C++ does).

Left:

- **Render control.** `moho-render` and `moho-render-wgpu`, ahead of
  Hydra, are proposed as `openusd-render` and `openusd-render-wgpu`
  ([comment](https://github.com/mxpv/openusd/issues/200#issuecomment-7271440954)),
  awaiting the maintainer's answer.
- **Follow-ups found by the port:** the scene index create args a renderer
  plugin hands its filters (`GetSceneIndexCreateArgs`), `HdDataSourceHash`
  (for instance group names), and time samples interpolated as `GfLerp`
  does ([mxpv/openusd#237](https://github.com/mxpv/openusd/issues/237)).
- **Rekall moves off Moho**, onto `openusd` and `openusd-imaging` (and the
  render crates) directly, as a C++ application uses OpenUSD with nothing in
  between.

Moho is then retired: it gets fixes only as Rekall needs them until then,
and new work goes to openusd.

## License

MIT
