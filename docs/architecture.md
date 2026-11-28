# Architecture

Moho is a renderer-agnostic scene index over openusd stages, in the model of
Hydra 2.0. It sits between a stage and its renderers: whatever authors the
stage (a DCC mirroring its edits, or nothing at all for a file a batch
renderer opens) feeds it, and renderers consume it as a Hydra 2.0 render
delegate consumes Hydra's terminal scene index.

```
  stage (openusd) --> StageSceneIndex --> chain::standard --> renderer filters
                                                                     |
  renderer (plugin) <-- managing observer <-- prim type batching
```

This page records the decisions that bind Moho itself; provenance lives in
the archived OpenSpec changes.

## Principle: Hydra parity

Moho is UsdImaging's and Hydra's behaviour at the reference revision, quirks
included: the chain order, prim paths, schema and token names, data layout
under each locator, and dirty locators. Behaviour Hydra lacks is dropped.
The one addition is the generic attribute data (below). A renderer that
needs a fix over Hydra ships it as a renderer filter of its own (as
arnold-usd ships `fixInvalidationSIP` and the like); Moho does not fold it
in. When the reference revision moves and Hydra fixes a quirk, Moho follows
in a change of its own.

## Model (Hydra 2.0)

```
SceneIndex: prim(path) -> Prim { ty, data: Option<Container> }, children(path),
            observers: added(path, ty) | removed(path) | dirtied(path, LocatorSet) | renamed
Container:  names(), get(name) -> DataSource
Vector:     len(), get(i) -> DataSource
Sampled:    value(shutter_offset) -> vt::Value, sample_times(interval) -> Vec<f32>
Locator:    a path of tokens ("primvars/points/primvarValue")
schemas:    typed accessors over containers (MeshSchema, XformSchema, ...)
```

- **Lazy and thread-confined.** Data sources read the stage on demand and
  are thread-confined (`Rc`): a `usd::Stage` is `!Send`. A consumer pulls on
  the thread that owns the index. Only values (`vt::Value`, shared arrays)
  cross threads.
- **The index owns the time.** A sampled data source is read relative to it.
  `value(0.0)` is the value at the index's time, and a shutter offset reads
  around it for motion blur. Changing the time dirties exactly the locators
  whose data might vary over time. As `UsdImagingStageSceneIndex`'s, a new
  index is at time code 0 (not the stage's default time), and replacing a
  held stage resets it to `EarliestTime`.
- **Paths.** A Hydra field typed as one `SdfPath` (a resolved binding's
  `path`, `instance/instancer`, `__usdPrimInfo/niPrototypePath`,
  `sceneGlobals/activeRenderSettingsPrim`, a dependency's
  `dependedOnPrimPath`) is a `Value::Path`, absent where Hydra's path would
  be empty (the scene globals filter holds a set empty path, which hides
  the input's). A field Hydra types as a path array is a `Value::PathVec`
  of any length.
- **Locators are token arrays.** A field Hydra types as a data source
  locator (`__dependencies`' locators) is a `Value::TokenVec` of its
  elements (`schema::locator_value`).
- **The renderer decides.** Dirty locators say what changed. Whether to
  update in place is the consumer's call, and it refuses what it cannot
  prove.

## Chain

A Hydra 2.0 renderer consumes Hydra in three steps; Moho offers each.

1. **The standard chain.** `moho::chain::standard(stage_index)` builds
   exactly the filters `UsdImagingCreateSceneIndices` builds with
   `addDrawModeSceneIndex = false`, `displayUnloadedPrimsWithBounds = false`,
   no overrides callback and no UsdImaging scene index plugins, in its order
   (`chain::standard_with` turns either option on; "Draw mode" below):

   ```
   StageSceneIndex --> ExtentResolving --> PointInstancing (propagation)
     --> NativeInstancing (propagation, flattening inside)
     --> InstanceProxyPathTranslation (usdMaterialBindings)
     --> MaterialBindingResolving --> RenderSettingsFlattening
   ```

   It leaves out what changes nothing it exposes or notifies: the locator
   caching scene index on `material` (a cache), the notice batching scene
   index (a pass-through until a client enables batching) and the selection
   scene index (nothing until something is selected). Several chains may be
   merged (`MergingSceneIndex`), as a render index merges its inputs.

   A host that sets display style fallbacks, as `UsdImagingGLEngine` does,
   puts `LegacyDisplayStyleOverrideSceneIndex`
   (`HdsiLegacyDisplayStyleOverrideSceneIndex`, Moho issue #54) right after
   the chain, before the renderer filters. It underlays
   `displayStyle/refineLevel` and `displayStyle/cullStyle` beneath every
   prim with data (a prim's own opinion wins; an unset fallback answers
   nothing), and a new fallback dirties every prim of its input, the root
   first: at `displayStyle/refineLevel` for the refine level, at
   `displayStyle` for the cull style (Hydra's wider locator). The engine
   sets the refine level before each render from its complexity:
   `legacy_display_style_override::refine_level_for_complexity` is its
   `_GetRefineLevel` (1.0 is 0, each tenth a level, 8 from 1.8; `usdrecord
   --complexity medium` is 1). It is not a `StandardOptions` switch:
   `UsdImagingCreateSceneIndicesInfo` has none, the engine adds it.
2. **Renderer filters.** `moho::chain::renderer_filters(index, &filters)`
   applies a consumer's `RendererFilter { phase, order, build }` list in
   `HdSceneIndexPluginRegistry`'s order: phase, then `AtStart` before
   `AtEnd`, then list position (Hydra's plugin id). There is no global
   registry: the consumer knows its renderer's filters. Moho ships three,
   not applied by default: the scene globals a host sets
   (`RendererFilter::scene_globals`, phase 0 `AtStart`, as usdview's
   `UsdImagingGLEngine` registers it for every renderer), light linking
   (`RendererFilter::light_linking`, phase 4 `AtStart`, as hdPrman and
   arnold-usd register it) and dependency forwarding
   (`RendererFilter::dependency_forwarding`, phase 1000 `AtEnd`, as
   arnold-usd does). Without the scene globals filter the root has no
   `sceneGlobals/currentFrame`; without light linking no prim has
   `categories`; without dependency forwarding nothing is dirtied through
   `__dependencies` (render settings, instance categories).
3. **The renderer.** A `moho::renderer::RendererPlugin` (`HdRendererPlugin`'s
   Hydra 2.0 API) answers whether it is supported for the host's create
   args (`RendererCreateArgsSchema`, `HdRendererCreateArgsSchema`'s
   `gpuEnabled`; its `drivers` are left out, as openusd has no Hgi), gives
   its renderer filters, and creates its `Renderer` (`HdRenderer`) over the
   terminal index. A renderer has one method, `update`, the Hydra 2.0 hook
   `HdRenderDelegate::Update`: `HdRenderer` itself is a stub at the
   reference revision. `moho::chain::create_renderer` is
   `UsdImagingGLEngine::_CreateSceneIndexChainAndRenderer`: it checks
   support before building any filter, applies the host's filters and the
   plugin's in one renderer filter order (the host's first at an equal phase
   and order), and returns the terminal index with the renderer.
   `moho::renderer::PrimManagingRenderer` is hdPrman's: it wraps the
   terminal index in `PrimTypeNoticeBatchingSceneIndex`
   (`HdsiPrimTypeNoticeBatchingSceneIndex`: notices held until `flush`,
   consolidated, removals first, then added and dirtied entries by the
   priority a `PrimTypePriority` gives their prim types) and observes it
   with `moho::prim_managing::PrimManagingObserver`
   (`HdsiPrimManagingSceneIndexObserver`: a `PrimFactory` makes a managed
   prim per added prim, dirtied entries reach it with their locators,
   removals release it). Its `update` is `flush`. The chain module's docs
   run the three steps.

   A plugin names its renderer's concrete type (an associated type), where
   Hydra returns an `HdRenderer` pointer: Hydra loads plugins at run time
   and reaches render control through `GetLegacyRenderControl`, while a
   Moho consumer names its plugin and calls its renderer's own API
   (rendering, outputs, settings) directly. Hydra's render control API is
   not ported until Hydra settles the one replacing
   `HdLegacyRenderControlInterface`; `crates/moho-render` drafts one ahead
   of it, outside the parity core ("Render control" below). There is no
   plugin registry.

Update latency ranks above first-load time: an edit dirties exactly what
Hydra dirties (a camera edit its camera at `camera/<field>` or `xform`, a
light with trivial collections nothing but its own addition), and
`crates/moho-spike`'s `update` benchmark times edits up to the managing
observer (`docs/update-latency.md`), and its `walk` benchmark the cost of
`prim()` and `children()` per layer of the chain (`docs/walk.md`).

- **`StageSceneIndex`** has `UsdImagingStageSceneIndex`'s shape: built
  empty (`new`), then `set_stage`, `set_time` and `apply_pending_updates`.
  - It traverses with UsdImaging's predicate: active, not abstract, and
    loaded unless unloaded prims are included. A prim need not be defined,
    so `over`s and their descendants are prims of the index; the point
    instancing filter makes what lies under them unrenderable.
  - It observes its stage through openusd's `StageSink`, so any author of
    the stage (a DCC mirror replaying `usd::Diff`s, or nothing at all for a
    file opened by a batch renderer) produces the same notices.
  - Notices are queued and become added, removed and dirtied entries only in
    `apply_pending_updates`. A resynced subtree is notified added, and only
    the prims that are not re-added are notified removed. Properties are
    invalidated in two passes, as UsdImaging's: those whose spec came or
    went, then those whose value changed, one dirtied entry per prim per
    pass. A prim-level
    info-only change (`kind`, stage metadata) notifies nothing, as
    UsdImaging ignores built-in fields (openusd does not report the changed
    fields, so the resync UsdImaging does for a plugin field is missed).
  - Per-type adapters build each prim's data and map a changed property to
    the locators it dirties, as UsdImaging's data sources and `Invalidate`.
  - Open stages with `moho::stage::stage_builder()`, which installs
    openusd-schemas' registry, so schema fallbacks and typed views work.
  - A material represents its descendants, as UsdImaging's material adapter
    (`RepresentsSelfAndDescendents`): population and `children` do not
    reach its shaders and node graphs (`prim` answers them, typeless, as
    UsdImaging's `GetPrim`), and an edit to one dirties the material (see
    "Materials and lights"). A prim of another type resynced under a
    material is populated, as UsdImaging does.
- **`ExtentResolving`** gives a prim with no `extent` of its own one from
  its `extentsHint` (purposes `geometry`, `render`, `proxy`).
- **`PointInstancing`** is `UsdImagingPiPrototypePropagatingSceneIndex`.
  - A whole-stage pass makes every prim strictly under an instancer or an
    `over` unrenderable: an empty type unless it is a material,
    `__usdPrimInfo/niPrototypePath` blocked and `geomModel/applyDrawMode`
    false.
  - Each prototype `P` an instancer targets is copied to
    `P/ForInstancer<hash>`, `<hash>` being `TfHash::Combine` of the
    instancer's path in the prototype's input namespace and the enclosing
    copy root (`/` at the top level), printed `%zx` (openusd's
    `tf::HashState::combine` gives Hydra's digits). The instancer's `instancerTopology/prototypes`
    names the copies, and the original prototype records them in
    `__usdPrimInfo/piPropagatedPrototypes/ForInstancer<hash>`.
  - A copy's root resets the transform stack (an overlay) and is visible
    unless it says otherwise (an underlay); every prim of the copy is
    `instancedBy` the instancer and the copy root (an underlay); its path
    values are re-rooted to the copy.
  - Each copy searches for instancers of its own, so a nested instancer is
    re-instanced in every copy, its own copies made at its prototype's
    input path and named from the enclosing copy root.
  - A target inside a native instance (an instance proxy) copies as an
    empty prim, as in UsdImaging 2.0.
- **`NativeInstancing`** is `UsdImagingNiPrototypePropagatingSceneIndex`, run
  after point instancing.
  - The stage without its USD prototypes, instances' renderable types
    blanked, is flattened (`HdFlatteningSceneIndex` with UsdImaging's
    providers); the instance aggregation reads the flattened data.
  - Instances sharing their enclosing prototype root (a point instancer
    copy, a native prototype, or `/`), USD prototype, constant primvar names
    and roles, and flattened `usdMaterialBindings`, `purpose`, `geomModel`,
    `model` and `__usdUpAxis` (re-rooted to `/<prototype name>`) share an
    instancer at
    `<root>/UsdNiPropagatedPrototypes/<bindingHash>/__Prototype_N/UsdNiInstancer`.
    `<bindingHash>` is `NoPrimvars` or `Primvars<TfHash>`, then
    `_<name><hash>` per instance data source (those digits are Moho's
    own); its prim carries a static copy of the group's instance data.
  - The instancer has `instancerTopology` (`prototypes`, `instanceIndices`,
    `instanceLocations` in path order, `mask` from each instance's
    flattened visibility), `primvars` (`hydra:instanceTransforms` and every
    constant primvar of the instances, instance-rate) and `instancedBy`
    when nested; each instance has `instance`.
  - The USD prototype is propagated under the instancer at
    `.../UsdNiInstancer/UsdNiPrototype`, its root given the group's
    instance data, an identity transform resetting the stack and
    `instancedBy`, its other prims `instancedBy` as an underlay, then
    flattened and aggregated in turn, so nested instances work at any
    depth. An optional append callback runs on each flattened prototype
    (UsdImaging adds its draw mode scene index there).
- **`InstanceProxyPathTranslation`** translates a path in
  `usdMaterialBindings` that names a prim inside a native instance to the
  same prim in the instance's propagated prototype.
- **Draw mode is an option** (`chain::standard_with`, Moho issue #52).
  `StandardOptions` carries `UsdImagingCreateSceneIndicesInfo`'s two
  options, both off in `chain::standard` (UsdImaging's own default adds the
  draw mode index, as Storm and usdview do).
  - `add_draw_mode_scene_index`: `DrawModeSceneIndex`
    (`UsdImagingDrawModeSceneIndex`) is native propagation's append
    callback, so it filters the flattened scene of the stage and of every
    prototype before instance aggregation. A prim whose `geomModel`
    applies (`applyDrawMode`, true for a component in a valid model
    hierarchy) an `origin`, `bounds` or `cards` draw mode (`drawMode`,
    inherited through the flattening) is replaced, with its subtree, by
    UsdImaging's standin: the prim itself with no type or data, and
    `originCurves` or `boundsCurves` (`basisCurves`), or `cardsMesh` (a
    `mesh` of up to six quads) with, when a face is textured, a
    `geomSubset` per quad bound to a generated `UsdPreviewSurface`
    material per textured face. Standin prims take the replaced prim's
    `xform`, `purpose`, `visibility`, `instancedBy`, `primOrigin` and
    `extent`, and `displayColor` from `drawModeColor`. A mode change
    removes and re-adds the prim; an `extent` or colour edit dirties the
    standin's points or colour; a card attribute edit rebuilds the cards.
    `fromTexture` cards draw no face: openusd reads no image metadata.
  - `display_unloaded_prims_with_bounds`: the stage index includes
    unloaded prims, and `UnloadedDrawModeSceneIndex` after it gives an
    unloaded prim the `bounds` draw mode (drawn when the draw mode index is
    on too). Build the chain before setting the stage. As in UsdImaging
    26.08, loading such a payload leaves its bounds: the stage index
    re-adds the prim without removing it, and the draw mode index forwards
    a re-added prim that no longer resolves to a standin without dropping
    its old one, so its loaded children stay hidden (an upstream candidate
    in `ROADMAP.md`). The same holds for any model resynced out of a draw
    mode.
- **`Flattening`** (`FlatteningSceneIndex`) resolves inherited data: the
  world transform, visibility, purpose, constant primvars, binding
  opinions, `model`, `geomModel`, `__usdUpAxis` and `coordSysBinding`. It runs inside native
  instancing, and stays a public filter. A dirtied prim dirties only the
  descendants whose flattened data was read since it was last dirtied, as
  `HdFlatteningSceneIndex` (flattened primvars tracked per primvar); a prim
  added again dirties its read descendants for every flattened name.
- **The resolving filters** turn binding opinions and the stage's
  `__usdRender*` data into `materialBindings` and `renderSettings`.
  - Material binding resolving is `UsdImagingMaterialBindingsResolvingSceneIndex`.
    Per purpose, walking the flattened opinions from the root down, at each
    level: a matching stronger-than-descendants collection binding wins and
    stops; else a stronger-than-descendants direct binding wins and stops
    (even over a weaker matching collection binding); else a matching
    collection binding, else the direct binding, wins for now. A collection
    matches when the collection prim's
    `collections/<name>/membershipExpression`, read from the filter's input
    and judged over it with Hydra's predicates (`moho::collection`), matches
    the prim's path. Only a prim with `usdMaterialBindings` is given
    `materialBindings` (every prim names it), and a dirtied
    `usdMaterialBindings` is forwarded as `materialBindings`.
  - Nothing re-resolves a binding when a collection elsewhere changes:
    Hydra tracks no such dependency. A `collection:*` edit on a prim
    applying `MaterialBindingAPI` dirties its opinions, which flattening
    carries to its descendants.
- **`MergingSceneIndex`** is `HdMergingSceneIndex`: several inputs over one
  namespace (`add_input_scene(index, root)`, `remove_input_scene`), earlier
  inputs stronger. Adding an input notifies its root and every descendant it
  lists, defined or not (not the root's strict ancestors: Hydra's test is
  inverted); removing one walks its prims, re-adding what another input
  holds. Inputs' notices are forwarded without filtering by root, an added
  entry with its merged type. A single input answers every path. Children
  come in no promised order.
- **Every prim carries `primOrigin/scenePath`**, Hydra's prim origin: the
  USD prim's path, relative to its prototype root inside a USD prototype.
  The instancing propagations keep it on the prims they re-root. Render
  prims, shaders and node graphs are the exception: UsdImaging gives them
  neither it nor `__usdPrimInfo`.
- **Blocks.** `DataSource::Block` is Hydra's `HdBlockDataSource`: in an
  `Overlay` (`HdOverlayContainerDataSource`) it hides what weaker containers
  give at its name.

### Renderer filters

- **`SceneGlobalsSceneIndex`** is `HdsiSceneGlobalsSceneIndex`, the scene
  globals a host sets. Its root's `sceneGlobals` is overlaid over the
  input root's data, stronger than it, and names `activeRenderPassPrim`,
  `activeRenderSettingsPrim`, `primaryCameraPrim`, `currentFrame`,
  `timeCodesPerSecond` and `sceneStateId` whether set or not. A set field
  reads its value live; an unset one reads the input's (the stage's
  `timeCodesPerSecond` and `activeRenderSettingsPrim`) or nothing
  (`currentFrame`). `startTimeCode` and `endTimeCode` stay the stage's: the
  filter never sets them. An empty path reads as an empty path array, which
  still hides the input's. Each setter notifies `/` dirtied at its own
  field only when the value changes (the current frame compared as a time
  code, NaN equal to NaN). It is in no chain of UsdImaging's: the host adds
  it, usdview at phase 0 so the filters after it can read and observe it.
- **`LightLinkingSceneIndex`** is `HdsiLightLinkingSceneIndex` and its
  cache. It reads lights' `lightLink` and `shadowLink` and light filters'
  `filterLink` and `shadowLink` from `collections/<name>/membershipExpression`
  and judges them over its input with Hydra's predicates
  (`moho::collection`). Equal non-trivial expressions share a category id
  `group_<n>`; a trivial one (everything, or everything but properties) has
  the empty id and is not tracked. A light or filter that transports the
  collection gives the id at `light/lightLink`, `light/shadowLink` or
  `light/lightFilterLink`. Geometry no instancer instances gets
  `categories` (absent when empty); a native instancer gets
  `instanceCategories` per instance location and `__dependencies` on the
  instances' `categories`; a point instancer gets `categories` judged at its
  own path. A changed collection dirties the matches of its old and new
  expressions at `categories` and its light at `light/<collection name>`.
  Built over a populated input, it reads its lights first, as a first
  population would.
- **`DependencyForwardingSceneIndex`** is `HdDependencyForwardingSceneIndex`.
  A prim's `__dependencies` (`HdDependenciesSchema`: `dependedOnPrimPath`,
  `dependedOnDataSourceLocator`, `affectedDataSourceLocator`) count once the
  prim has been read through it. A dirtied prim dirties its dependents at
  their affected locators, transitively, each (prim, locator) once per
  notice; a depended-on prim removed or added again dirties its dependents.
  Tracked dependencies are answered as a block.

### The absolute root

The absolute root carries what `UsdImagingDataSourceStage` gives:
`sceneGlobals` (`startTimeCode`, `endTimeCode`, `timeCodesPerSecond`, and
`activeRenderSettingsPrim` when the stage authors a non-empty
`renderSettingsPrimPath`) and `__usdUpAxis/upAxis`, and one Moho extension
UsdImaging does not give: `__usdMetersPerUnit/metersPerUnit`, the stage's
unit, present only when its session or root layer authors one (Hydra
carries no unit, and a renderer converting lens millimetres needs it
without a stage). It is read at the root only: not flattened, not an
instance data source. As for the root's other data, a stage metadata edit
notifies nothing, and the next read gives the new value. The scene globals a
host sets (`currentFrame`, the primary camera, the active render pass, and
overrides of the stage's) are the scene globals filter's (above), not the
stage index's, as in Hydra. UsdImaging's
`system/assetResolution` is left out: openusd has no resolver context to
give. A consumer that needs other stage metadata (or whether a field other
than `metersPerUnit` is authored) reads it from the stage it opened,
through `moho::openusd`.

### Particle fields

`ParticleField` and every type derived from it
(`ParticleField3DGaussianSplat`) are UsdImaging's particle field adapter
(`usdVolImaging`): a gprim of type `particleField`, whose `primvars`
overlay, under the gprim's, the custom primvars
`radiance:sphericalHarmonicsDegree` (constant), `positions`,
`orientations`, `scales`, `opacities` and
`radiance:sphericalHarmonicsCoefficients` (vertex).
- Each of the five pairs reads its float attribute when that holds
  elements at the earliest time, else its `half` twin (`positionsh`, ...),
  named without the suffix either way (C++ `UsesFloat*`, openusd's
  `attribute_in_use`).
- As every custom primvar, a value is given only when authored (the
  degree's fallback is not), `role` is the attribute's Hydra role or empty,
  `colorSpace` is given for a colour role only and `elementSize` never. The
  coefficients' authored `elementSize` and `colorSpace` are in the generic
  attribute data; the element size is `(degree + 1)²`.
- An edit to either twin dirties that one primvar, a degree edit the
  degree's. UsdImaging's `particleField` schema (kernel, projection and
  sorting hints) is an `XXX` there, and not here.

An adapter registered with its derived types
(`AdapterRegistry::set_type_and_derived`, UsdImaging's
`includeDerivedPrimTypes`) serves every type that `is_a` it and has no
adapter of its own: `LightFilter` and `ParticleField`.

### Materials and lights

A material's `material` is `UsdImagingDataSourceMaterial`'s: one network per
namespace of its authored outputs (`""` for `outputs:surface`, `mtlx` for
`outputs:mtlx:surface`), and always `__all`.
- A named context holds the nodes the shader-output walk reaches from its
  terminals (node graphs' outputs and interface inputs followed, a
  connection the stage cannot follow dropped), its terminals named without
  the context. `__all` holds every `Shader` under the material, connected
  or not, its terminals keeping their namespaced names.
- Each network has `nodes` (named by path relative to the material),
  `terminals`, `interface` (each material input's `displayName`,
  `displayGroup` and `mappings`, the node inputs it feeds; and
  `parameterOrder`) and `config` (the `config:*` attributes).
- Each node names `parameters`, `inputConnections`, `nodeIdentifier`,
  `renderContextNodeIdentifiers` (lights only) and `nodeTypeInfo` (outside
  `id` mode: `sdrMetadata` and the other `info:*` attributes). openusd has
  no shader registry, so a node outside `id` mode has an empty
  `nodeIdentifier`, as UsdImaging gives it when Sdr finds none.
- Dirtying is the material adapter's: a shader edit dirties the terminals
  whose connections reach it and the shader's node (by its name) in that
  context and `__all`, else the whole `material`; an input or output edit on
  the material dirties `material`, a `config:*` edit nothing; a removed
  shader notifies nothing.

Light filters (`LightFilter` and the types derived from it) are UsdImaging's
light filter adapter: type `lightFilter`, and `material`, the filter as the
one node, by its absolute path, feeding the terminal `lightFilter`,
identified by `<context>:lightFilter:shaderId`. Like a material, a filter
represents its descendants. It has no `light` of its own (light linking gives
it one); its collections come from the collection adapter.

Lights are UsdImaging's light API adapter. `light` names `filters`,
`isLight` and `materialSyncMode` and answers any other name as
`LookupLightParamAttribute` (Hydra's tokens read their `inputs:` attribute,
other names the attribute itself); dome lights add `portals`, and
`DomeLight_1` `domeOffset`. Every light has `material`: the light prim as
the one node, by its absolute path, feeding the terminal `light`, in the
contexts `""`, `__all` and each `<context>:light:shaderId` names. An
`inputs:*` edit dirties `light` and `material`, a `light:*` edit `light`.

### Coordinate systems

A prim applying `CoordSysAPI:<name>` is UsdImaging's `CoordSysAPI` adapter:
each instance whose `coordSys:<name>:binding` targets something gives
`coordSysBinding/<name>`, the target's path; a prim none of whose instances
binds has no `coordSysBinding`. Only the applied form is read, as in
UsdImaging 2.0: a bare `coordSys:<name>` relationship gives nothing. A
change to a property whose name starts with `coordSys` dirties the whole
`coordSysBinding`. The flattening overlays a prim's bindings on its
ancestors' (`HdFlattenedOverlayDataSourceProvider`), so a prim binds what it
inherits and a nearer binding of a name wins. It is not an instance data
source of native instancing. Hydra 26.08 answers a binding's old value
after an edit until the prim is added again (a snapshot its flattening
keeps); Moho answers the new one (`docs/hydra-parity-check.md`).

The `coordSys` prims are not the chain's: `CoordSysPrimSceneIndex`
(`HdsiCoordSysPrimSceneIndex`) adds, for each binding of `FOO` to a prim
`Q`, a prim `Q/__coordSys_FOO` of type `coordSys` (`coordSys/name`, `Q`'s
`xform`, and `__dependencies` of that `xform` on `Q`'s) and rewrites the
binding to name it. A binding to a non-prim path is left alone. No
renderer plugin OpenUSD ships registers it, so Moho ships it as a filter,
not a `RendererFilter`; a renderer that needs `coordSys` prims adds it with
the phase it chooses. Its notices are Hydra's, quirk included: a prim
holding the only binding of a `coordSys` prim, added again or dirtied at
`coordSysBinding` with that binding unchanged, has the `coordSys` prim
notified added then removed, while the filter still answers it.

### Render prims

Render settings, products and vars expose UsdImaging's `__usdRenderSettings`,
`__usdRenderProduct` and `__usdRenderVar`; a pass exposes `renderPass`. The
render settings flattening filter gives a settings prim `renderSettings`
with `HdRenderSettingsSchema`'s fields, its products and their vars
flattened into `renderProducts`, and declares `__dependencies` as UsdImaging
does (each flattened field on its `__usdRenderSettings` field,
`renderSettings/renderProducts` on each product and var, `__dependencies`
on `__usdRenderSettings/products`). It dirties nothing itself: the settings
are dirtied through dependency forwarding.

Hydra keeps the camera on the settings and the image settings (resolution,
pixel aspect ratio, conform policy, data window) on each product, the
product's own opinion or else the settings'. Settings with no product carry
them only in `__usdRenderSettings`. `moho::schema` reads all three layers:
`RenderSettingsSchema` (`renderSettings`, its `render_products()`),
`RenderProductSchema` and `UsdRenderSettingsSchema` (`__usdRenderSettings`).
Unauthored attributes read UsdRender's schema fallbacks (a pixel aspect ratio
of 1, a data window of `(0, 0, 1, 1)`); an unauthored relationship reads
nothing.

### Generic attribute data, Moho's one addition to Hydra

Every prim also exposes `__usdAttributes` and `__usdRelationships`. They
carry three things Hydra's schemas do not:
- each value, and whether a layer authors it or it is a schema fallback;
- the metadata a renderer reads (`colorSpace`, `interpolation`,
  `elementSize`);
- every renderer attribute (`myRenderer:*`) without a schema of its own.

This is the only data Moho adds to UsdImaging's. The leading underscores
follow Hydra's convention for private containers (`__usdPrimInfo`).

### The host pattern: time and current frame

The stage index owns the time its data sources read; `sceneGlobals/currentFrame`
tells the renderer and the filters downstream which frame that is. Hydra
keeps them apart, and so does Moho: a host sets both together, as
`UsdImagingGLEngine::Render` calls `SetTime` on its stage scene index then
`SetCurrentFrame` on its scene globals scene index:

```rust
stage_index.set_time(time);
scene_globals.set_current_frame(time.value());
stage_index.apply_pending_updates(); // when edits are pending, as before
```

A delegate then reads its index's frame from the terminal index's root
(`sceneGlobals/currentFrame`), exactly as under Hydra, and learns of a new
frame by the root dirtied at that locator.

## Render control (`crates/moho-render`)

Hydra has not settled how a host controls a renderer: `HdRenderer` only
returns `HdLegacyRenderControlInterface`. Moho drops what Hydra lacks, so
`moho::renderer::Renderer` stays at `update`. `crates/moho-render` drafts
the control side ahead of the reference, in its own crate depending on
`moho` alone, so `moho` keeps its parity rule and its path upstream. When
Hydra ships its own API, the crate is reconciled with it in a change of its
own. Its requirements are the `render-control` capability.

- **The renderer.** `ControlledRenderer` extends `moho`'s `Renderer`, so its
  plugin goes through `chain::create_renderer` unchanged. It adds
  `capabilities` (pause, stop, progressive, continue on edit, product
  writing, material contexts, AOV, setting and command descriptors),
  `invalidation`, `render(RenderRequest)`, `output`, `control`, `poll` and
  `invoke`. `InvalidationTracker` composes notice batching and prim
  managing as `PrimManagingRenderer` does, and classifies each notice a
  flush sends into an `Invalidation` (`None < Continue < Restart <
  Recreate`), keeping the strongest until the next render.
- **What to render is scene data.** `RenderTargets::resolve` reads the
  active render settings prim's flattened products and vars, a product's
  camera before the settings' before the primary camera, and, without
  active settings, a synthetic product at `/__moho_render__/product` holding
  the default AOV (framed by the settings' own resolution, pixel aspect
  ratio and conform policy when they author no product). A `RenderRequest` carries only per-call overrides:
  products, a crop, a stop condition (`Convergence`) and who writes
  products (`ProductWriter`).
- **Settings overrides are a filter.** `SettingsOverrideSceneIndex`, a
  renderer filter at phase 0 `AtEnd`, overlays host values on the target
  settings prim's `renderSettings/namespacedSettings` and dirties only the
  keys it changes, in place of Hydra's settings map. What the renderer reads
  is what the terminal index says.
- **The output is a scene index.** `OutputSceneIndex` holds the renderer's
  state, samples, progress, stats and capabilities at the root (`renderer`),
  a `renderProductOutput` prim per product and a `renderBuffer` prim per
  var, at their stage paths. It holds no pixels (`vt::Value` cannot carry
  them): a var's `renderBuffer/generation` is dirtied once per poll that
  finds a new snapshot, and the host reads the frame through the control
  handle.
- **Threads.** Scene indices stay `Rc` on the owning thread. Render threads
  write to `Shared` (a mutex and a condition variable): the run state,
  each var's latest `Arc<Frame>`, with generations that only grow, and what
  changed. `ControlHandle` (`Send + Sync`) stops, pauses, waits and reads
  frames from any thread; a stop wins over a render thread's later work,
  because each render is an epoch. The owning thread takes the changes and
  notifies observers in `poll` and `update`, never under the lock.
- **A frame says what it shows** (change `render-control-for-hosts`). It
  names its render (the epoch, so a later render's frames have a greater
  id) and carries the `RenderView` its render read when it started: the
  camera prim, its flattened transform and `HdCameraSchema` lens, the
  product's resolution, pixel aspect and conform policy, the index's
  current frame and the settings' rendering colour space, `None` where the
  index gives nothing. `RenderTargets::resolve` reads it, so every renderer
  reads it the same way, and a product's frames share one `Arc`. A host
  draws, picks and colour-manages from the frame, never from an index that
  may have moved on.
- **Identifier frames name their prims.** A `primId` or `instanceId`
  var is `int32` whatever its authored `dataType` (Hydra's `HdFormatInt32`),
  in the targets and so in the output index. A `primId` frame carries an
  `IdTable`, identifier to prim path, shared by the render's frames of the
  var; the background is not in it. Picking is the
  host's, from frames, as Hydra's pick task reads id buffers: a renderer
  has no pick API.
- **Every var refines.** A progressive renderer publishes every var at each
  pass, with the pass's sample count, not only the beauty.
- **Settings and memory for a host.** A `SettingDescriptor` carries a
  label, help and group beside its key, type (bool, int, float, string,
  token, a choice of tokens, a prim path or a list of them), default and
  range; a setting with no default holds the empty value. The stats
  `hostBytes` and `deviceBytes` exist from creation (zero until reported,
  `Shared::set_held`), and `ControlHandle::stats` reads every stat from any
  thread. A renderer may name what its last update did as `updateClass`:
  its own token, but `full` (rebuilt from scratch) and `unchanged` mean the
  same from every renderer, so a host reports them without knowing it. `Frame` and `SettingDescriptor` are `#[non_exhaustive]`, made with
  constructors, so later fields break no renderer.
- **The test renderer** (feature `testing`) samples a digest of the
  terminal index on a thread of its own and writes products in a raw
  format. Its `primId` vars show the meshes as vertical bands after the
  background; it models no instances, so `instanceId` is -1 everywhere,
  with no table. Frames are one per var path, so it refuses products that
  share a var through different views. It reports its held bytes. Its module documentation runs
  the host loop.

- **Frames on a device** (change `render-control-device-frames`). A
  frame's pixels (`FramePixels`) are host bytes or a `DeviceImage`: an
  immutable image on a graphics device naming its backend, format and size,
  as `HdRenderBuffer::GetResource` gives an Hgi texture. A reader asks the
  frame for bytes wherever they are: `read_pixels` (a device frame reads
  back once and keeps the bytes) or `read_rect` (a rectangle in display
  coordinates, one pixel for a pick, checked against the data window). A
  host knowing the backend downcasts the image (`as_any`) to reach the
  texture.
- **Drivers.** A host hands a renderer plugin its graphics device at
  construction, as `Drivers` (`HdDriverVector`): named values, the device
  under `renderDriver` (`HgiTokens->renderDriver`). `moho`'s create args
  cannot carry one (a data source holds no device), so a plugin takes them
  in its constructor and answers not supported from `is_supported` without
  the driver it needs, before any filter is built.
- **The wgpu backend** (`crates/moho-render-wgpu`), as HgiWgpu backs Hgi:
  `WgpuDriver` (the host's adapter, device and queue), `WgpuImage` (a
  texture of that device; readback copies the asked region to a mapped
  buffer and strips the row padding), the pixel format mapping (three floats
  have no texture format; identifiers are signed or unsigned 32-bit
  textures), and `pub use wgpu`, the stack's one wgpu. A renderer submits
  its writes before publishing, and one queue orders submissions, so the
  host's later commands see them; a published texture is never written
  again. The driver carries one submission gate shared by its clones
  (change `wgpu-driver-submission-gate`): `submit`, `present`,
  `configure_surface` and readbacks exclude each other, so a host
  reconfiguring its viewport's surface never races a renderer drawing on
  the same device. It is the only crate naming wgpu; its tests run on the software
  adapter and skip, saying so, without one.

Left out: render pass collections, several devices or sharing a texture
across devices, backends other than wgpu, a renderer's own framing when it
differs from the scene's view, and a bridge to C++ Hydra delegates (a
consumer's own).

## What the Hydra parity changes moved

A consumer written against the layout before the four `hydra-parity-*`
changes reads nothing, without an error, where data moved. What moved, and
where it is now:

| data | before | now |
|---|---|---|
| up axis | `sceneGlobals/upAxis` | `__usdUpAxis/upAxis` on the absolute root |
| `metersPerUnit` | `sceneGlobals/metersPerUnit` | `__usdMetersPerUnit/metersPerUnit` on the absolute root, only when authored (`stage-meters-per-unit`) |
| other stage metadata | `__usdStageMetadata` | the stage, through `moho::openusd` |
| render image settings | `renderSettings/{resolution, pixelAspectRatio, aspectRatioConformPolicy, dataWindowNDC}` | each `renderSettings/renderProducts` entry; `__usdRenderSettings` without a product (`RenderSettingsSchema`) |
| `instantaneousShutter` | `renderSettings` | `__usdRenderSettings` only |
| light parameters | only authored inputs | any name answers (`LookupLightParamAttribute`), unauthored ones with the schema fallback: test an asset path for emptiness, not presence |
| geom subsets | no adapter | type `geomSubset`, `geomSubset/type` `typeFaceSet` or `typePointSet`, every family and no family name; an edit dirties `indices` or `type` at the subset, never its mesh |
| native instancing | `MohoNiPropagatedPrototypes/...`, bindings naming `/__Prototype_N` | `UsdNiPropagatedPrototypes/<bindingHash>/__Prototype_N/UsdNiInstancer/UsdNiPrototype`; instances typeless; `instancerTopology/mask`; bindings resolved inside the prototype |
| light linking | in `chain::standard` | `RendererFilter::light_linking()`, added by the consumer |
| notices through `__dependencies` (render settings, instance categories) | dirtied by the filters | `RendererFilter::dependency_forwarding()`, added by the consumer |
| the index's time | the stage's default time | time code 0 until `set_time` |
| `over` prims | not traversed | prims of the index, made unrenderable by point instancing |


- Moho depends on **openusd only**. It holds no consumer's type. Adapters
  (a DCC's changes to a mirror stage, a renderer's import) live in the
  consumers.
- **One openusd for the stack.** Consumers take openusd only through
  `moho::openusd` and `moho::openusd_schemas`, and turn openusd features on
  through Moho's (`mmap`, `serde`, and the schema families Moho does not
  read). One pin guarantees one openusd in every build. This is a downstream
  policy that changes no Hydra behaviour: if Moho moves into openusd's
  workspace (as an `openusd-imaging` crate), the re-exports move to a thin
  downstream crate, or consumers depend on openusd at the same rev.
- Moho is shaped to be offered upstream as that crate once its API has
  settled.

## Moho does not stream

Moho reads one stage, as UsdImaging does: it has no chunked inputs, no
merged chain and no resolution of material nodes across inputs. Those
(`streaming`, `chain::input`, `chain::merged`,
`MaterialNodeResolvingSceneIndex`) were removed for Hydra parity: Hydra has
no counterpart for population-masked chunk stages merged after the fact,
and native instancing names prototypes by their name on one stage.
Chunking a scene, and finding and loading what a chunk depends on, is the
consumer's business; `MergingSceneIndex` stays as a general filter.

The S0 spike measured streaming strategies (masked stages per chunk against
payload `load_and_unload` on one stage); its numbers and reasoning are in
`streaming-spike.md`. Its strategy (D) now reads one standard chain over a
`LoadAll` stage, whole: the benchmark of Moho's per-prim cost against direct
reading.
