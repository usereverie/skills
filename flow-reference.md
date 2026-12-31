# Flows Reference (merged MCP connection)

The `flow_*` tools operate the user's Flows canvas through the same MCP
connection as the reverie tools. The graph you build is **visible and editable**
in the Flows UI inside ProjectReverie — the user can tweak any node by hand, so
always re-read the graph (`flow_get_graph`) before you re-run, or you will
clobber their manual edits. `flow://guide/*` resources ARE available on this
connection — read `flow://guide/patterns` for canonical graph shapes and the
multi-clip storyboard workflow (pattern 7); this file covers call mechanics.

Build left → right by stage: **sources → processors → generators → sinks**.

## The loop
1. `flow_describe_nodes` — node types, valid params, connection guidance.
2. `flow_list_models(kind=image|video|text|audio)` — valid `modelId` aliases with
   their sizes / ratios / resolutions / durations. Never invent an id.
3. `flow_create_workspace` (or pick one from `flow_list_workspaces`). For a
   ready-made flow instead of an empty canvas, see *Start from a preset* below.
   To try a variation of a flow the user already has, copy it first with
   `flow_duplicate_workspace` and work on the copy: see *Copy a flow* below.
4. Build the **whole graph in one `flow_apply_batch`** (add + connect ops
   together — fewer round-trips than `flow_add_node` / `flow_connect`
   one at a time), **omitting positions**. Fix mistakes with
   `flow_update_node`, `flow_disconnect`, `flow_delete_node`.
5. `flow_auto_layout(workspace_id)` — tidy the canvas after building or
   editing, before you run. In a large flow, name its parts with
   `flow_group_nodes`: see *Groups* under *Layout* below.
6. `flow_estimate_run(workspace_id)`, with the arguments the run will have, and
   tell the user the credits: see *Credits before a run* below. Then
   `flow_run_and_wait(workspace_id, timeout_s=300)` — use 600+ for video.
   Or `flow_run` + poll `flow_run_status`; fetch assets with
   `flow_get_results`. Both run the whole graph unless you pass `from_node_id`
   or a `scope_mode`: see *Run part of a graph* below.
7. Report result URLs. **Iterate, never rebuild:** `flow_update_node`, then
   re-run with `from_node_id` — which runs **that node only, never its
   downstream**, so re-run each downstream generator individually, in order.
   A plain run re-runs and **re-bills every generator in the workspace**,
   finished ones included. To redo one output together with what feeds it, use
   a scoped run (`scope_mode="section"` or `"refresh"`) instead. Before every
   re-run, `flow_get_graph` to pick up the user's manual canvas edits.

## Run part of a graph

`flow_run` and `flow_run_and_wait` take the same three optional arguments. They
pick what runs, the way the canvas's Steps view does:

| Param | Type | Default | Description |
|---|---|---|---|
| `scope_mode` | string | `"canvas"` | `"canvas"`, `"all"`, `"section"` or `"refresh"` |
| `section_source_node_id` | string | none | For `"section"` and `"refresh"`: the node whose output you want. It must be wired into a `previewNode`. A full id or an unambiguous id prefix (8+ characters) |
| `section_source_handle` | string | none | For `"section"` and `"refresh"`: the `sourceHandle` of that node's wire into the Preview, as `flow_get_graph` shows it. Leave it out when the wire has none |

A node that runs is charged again at its usual price, and a node that doesn't
run costs nothing. So the mode decides the bill:

| `scope_mode` | What runs |
|---|---|
| `"canvas"` (default) | The whole graph, finished nodes included. With `from_node_id`: that node only |
| `"all"` | Every node wired into a Preview, and everything upstream of those. A node that feeds no Preview is left out. Nothing is reused |
| `"section"` | The one output you name and what is upstream of it. An upstream node that is wired into a Preview of its own and already has a result is **reused**: it doesn't run, and neither does anything above it |
| `"refresh"` | The one output you name and everything upstream of it, all generated again |

The nodes that run are the ones that do work: generators, the LLM nodes, the
Text Iterator, `lastFrameNode`, `stitchNode`, `finalizeNode`, `layersNode` and
the audio nodes. Source nodes (`textNode`, `imageNode`, `videoNode`,
`audioNode`) and Previews never run.

### Rules
- **Pick the smallest run that does the job.** One node changed and its inputs
  are fine: `from_node_id`. One output and what feeds it: `"section"`.
  `"refresh"` only when the upstream results have to be made again, because it
  re-bills every one of them.
- **`"section"` reuses a result as it stands.** A reused node is one with a
  result and no error. Nothing checks whether that node was edited since. If
  you changed an upstream node that has a Preview of its own, run that node
  first (`from_node_id`) or use `"refresh"`.
- **`"section"` reuses only nodes wired into a Preview.** An upstream node with
  no Preview of its own (say a Prompt Enhancer between the text and the
  generator) runs again every time, and is billed. The output you name always
  runs.
- **The target is one Preview wire.** `section_source_node_id` and
  `section_source_handle` have to match a wire into a Preview in the saved
  graph, and the node has to be one that runs. Read them from `flow_get_graph`.
  A target that matches nothing is refused; it is never widened to the whole
  graph.
- **`from_node_id` has to be a node that runs.** Name the generator or LLM node,
  not the text or image node that feeds it and not its Preview. A source node
  or a Preview is refused with `invalid_params` (`field: "from_node_id"`), in
  every `scope_mode`; the reason names the node to run instead, and for a
  Preview the `section_source_node_id` of its scoped run. A node in a circular
  connection is refused the same way. A server from before that check answers
  `taskIds: []`, or `status: "done"` with no nodes: nothing ran, so don't
  report the old result as new.
- **Don't pass `from_node_id` with a scope.** Both apply, so the run is that one
  node, and only when the scope includes it. A node outside the scope is
  refused with `invalid_scope`; the reason lists the nodes the scope runs. A
  server from before that check answers `taskIds: []`, or `status: "done"` with
  no nodes. Either way nothing ran, so don't report the old result as new.
- **What a scoped run returns.** `flow_run` adds `scopeNodeIds` (the nodes this
  run covers, in running order) and `reusedSectionNodeIds` (the upstream nodes
  whose results were reused; empty for `"all"` and `"refresh"`) next to
  `taskIds`. `flow_run_and_wait` returns what it always does: `status`, `nodes`
  and `credits_used`.

### Errors
Both come back before anything starts, so nothing is billed:

```json
{"error": "invalid_scope", "reason": "Section target is not present in the current graph"}
```

| `reason` | What to fix |
|---|---|
| `scope_mode must be one of: canvas, all, section, refresh` | The mode's spelling |
| `Section target is not present in the current graph` | No wire from that node and handle into a Preview, or no `section_source_node_id` at all. Read the graph again |
| `Section output is not produced by a runnable node` | The target is a source node (e.g. a `textNode` on a Preview). Name the node that makes the output |
| `Circular dependency—fix in canvas` | The graph has a loop around the target |

```json
{"error": "scope_busy", "reason": "A run already includes work required by this section."}
```

A run that is still working covers one of this scope's nodes. Wait for it
(`flow_run_status`), then call again.

A `section_source_node_id` that matches no node is answered as any unknown node
id is: `not_found`, with `"field": "section_source_node_id"`.

### Example

```
flow_get_graph(workspace_id="{workspace_id}")
# → edges[]: {source: "{generator_id}", sourceHandle: null, target: "{preview_id}", …}

flow_run_and_wait(workspace_id="{workspace_id}", scope_mode="section",
                  section_source_node_id="{generator_id}", timeout_s=600)
# runs that generator and what feeds it; other Preview-wired results upstream are reused
```

## Credits before a run (`flow_estimate_run`)

`flow_estimate_run` says what a `flow_run` / `flow_run_and_wait` with the same
arguments would cost. It starts nothing and spends nothing. The canvas shows the
same figures on its Run buttons. Call it before a run and tell the user the
credits first.

It takes the run's own arguments, `workspace_id`, `from_node_id`, `scope_mode`,
`section_source_node_id` and `section_source_handle`, with the same defaults and
rules (*Run part of a graph* above). Pass exactly what the run will get: another
scope is another price.

| Field | Meaning |
|---|---|
| `estimated_credits` | The credits for the nodes in `node_ids` |
| `node_ids` | The nodes the run would execute. With `from_node_id`, that one node |

- **The balance has to cover this figure for the run to start.** If it doesn't,
  nothing starts and the run answers `insufficient_credits` (see *Errors*
  below). `get_credit_balance` gives the balance.
- **It prices the settings as saved.** After a `flow_update_node`, ask again.
- **The real output is what's billed**, so the charge can differ. A layer split
  is priced as 6 images, and audio generation as 1 minute (separated tracks: see
  *Billing* under *Audio nodes*).
- Errors are the run's own `not_found`, `invalid_params` and `invalid_scope`. It
  never answers `scope_busy`: you get the figure while the nodes are running too.

```
flow_estimate_run(workspace_id="{workspace_id}", scope_mode="section",
                  section_source_node_id="{generator_id}")
# → {estimated_credits: {C}, node_ids: ["{generator_id}", …]}
# Tell the user: "This run costs about {C} credits. Go ahead?"  Then run it with the same arguments.
```

## Copy a flow

`flow_duplicate_workspace(workspace_id, name=None)` copies one of the user's
flows into a new workspace, like **Duplicate** on the Flows page. Call it before
you try a variation, then edit and run the copy, so the original stays as the
user left it.

| Param | Type | Required | Description |
|---|---|---|---|
| `workspace_id` | string | yes | The flow to copy |
| `name` | string | no | Name of the copy. Default: `<name> (copy)`, or `<name> (copy 2)`, `(copy 3)`, … when that name is taken |

- **What is copied:** the same nodes, wires and results, into the same folder
  (project) as the source. Locks on a Split into Layers node come along. Run
  state does not (`isRunning`, `error`, `progress`, uploads).
- **Node ids stay the same; the workspace id is new.** Pass the copy's `id` as
  `workspace_id` on every call after this one, or you are editing the original.
- **Copying generates nothing.** Credits are spent when the copy runs. A plain
  run re-bills every generator, the ones with a copied result included (see
  *The loop*, step 7), so re-run only what you changed.
- **Returns** the new workspace, in the shape `flow_create_workspace` returns:
  `id`, `name`, `folder_id`, `thumbnail_url`, `node_count`, `created_at`,
  `updated_at`. The graph is not in the result: read it with `flow_get_graph`.
- A `workspace_id` that isn't one of the user's flows makes no copy:

```json
{"error": "not_found", "reason": "workspace {workspace_id} not found", "field": "workspace_id"}
```

**A copy or a preset?** `flow_duplicate_workspace` copies a flow the user
already has: results included, same node ids, same folder. A preset (*Start
from a preset* below) is a ready-made flow from the preset list: its copy has
new ids, sits in no folder, and the llao llao campaign starts blank.

## Start from a preset

A preset is a ready-made flow: the list the start screen and an empty Flows
canvas offer. Start from one when the user asks for a ready-made flow, a starter
or a template, or for the **llao llao campaign**. Don't rebuild a preset's graph
by hand.

### Order of calls
1. `flow_list_presets()` — what this account can start from.
2. `flow_create_workspace_from_preset(preset_id, name=None)` — a new flow that
   holds a copy of the preset.
3. `flow_get_graph(workspace_id)` — read the copy. Its ids are new.
4. `flow_update_node` — fill in the inputs.
5. Run it: steps 6–7 of *The loop*.

Starting a flow generates nothing. Credits are spent when it runs.

### Rules
- **Who sees a preset.** `required_permission` is `null` for a preset open to
  everyone. A tool's preset carries its permission (the llao llao campaign:
  `"tool.llaollao"`) and is listed only for accounts that hold it. For every
  other account its id answers `not_found`, the same as an id that doesn't
  exist. If the user asks for the llao llao campaign and no row carries
  `"tool.llaollao"`, their account doesn't have that tool: tell them so.
- **Read the graph before you edit it.** The copy's nodes and wires have new
  ids on every copy, so an id from the preset or from an earlier copy matches
  nothing. `flow_get_graph` first, then `flow_update_node`.
- **The preset itself never changes.** Every edit goes to the copy.
- **The llao llao campaign starts blank**, as its tool page (`/tools/llaollao`)
  starts it: no brief and no step results. The master cup is kept.
- **Other presets arrive as saved**, with their example text and any example
  results still in the nodes. Replace the inputs with the user's. A plain run
  re-runs and re-bills every generator, the ones with an example result
  included (see *The loop*, step 7).
- **Each call makes another flow.** To reopen the user's latest llao llao
  campaign instead of starting a new one, look for the preset's `name` in
  `flow_list_workspaces` (most recently updated first) and read that flow with
  `flow_get_graph`. `/tools/llaollao` finds the campaign by that name too, so
  leave `name` out when you start one.
- **The copy keeps the preset's layout.** `flow_auto_layout` is only needed
  after you add nodes.

### `flow_list_presets()`
No arguments. Returns a list, one row per preset this account can start from:

| Field | Meaning |
|---|---|
| `id` | The preset's id: pass it as `preset_id` |
| `name` | The preset's name. A flow started from it gets this name unless you pass `name` |
| `summary` | What the preset is for |
| `deliverables` | What the flow makes (a list) |
| `thumbs` | Example images (a list of URLs) |
| `required_permission` | `null` = open to everyone. Otherwise the tool permission the account holds, e.g. `"tool.llaollao"` |

### `flow_create_workspace_from_preset(preset_id, name=None)`

| Param | Type | Required | Description |
|---|---|---|---|
| `preset_id` | string | yes | An `id` from `flow_list_presets` |
| `name` | string | no | Name of the new flow. Default: the preset's name |

Returns the new workspace, in the shape `flow_create_workspace` returns: `id`,
`name`, `folder_id` (`null`: a flow started from a preset isn't filed in a
project), `thumbnail_url`, `node_count`, `created_at`, `updated_at`. The graph
is not in the result: read it with `flow_get_graph`.

An unknown id, or a preset this account can't see, makes no flow:

```json
{"error": "not_found", "reason": "preset {preset_id} not found", "field": "preset_id"}
```

Don't retry the same id: call `flow_list_presets` again and use an id from it.

### Example

```
flow_list_presets()
# → [{id: "{preset_id}", name: "…", summary: "…", deliverables: […],
#     thumbs: […], required_permission: null}, …]

flow_create_workspace_from_preset(preset_id="{preset_id}")
# → {id: "{workspace_id}", name: "…", folder_id: null, node_count: …, …}

flow_get_graph(workspace_id="{workspace_id}")
# → nodes[] and edges[] under their new ids: find the input nodes

flow_update_node(workspace_id="{workspace_id}", node_id="{node_id}",
                 params={"text": "the user's brief"})

flow_run_and_wait(workspace_id="{workspace_id}", timeout_s=600)
```

## `apply_batch` payload shapes

`flow_apply_batch` ops take **camelCase** keys; the standalone tools take
**snake_case** for the same concepts. Mixing them is the most common failed call.

| Concept | Standalone tool | `apply_batch` op |
|---|---|---|
| Node type | `flow_add_node(node_type=…)` | `"nodeType": …` |
| Position | top-level `x` / `y` | nested `"position": {"x": …, "y": …}` |
| Target handle | `flow_connect(target_handle=…)` | `"targetHandle": …` |

**The error for this mistake points at the wrong thing.** Passing `node_type` inside a
batch op does not report a missing field — it reports:

```json
{"ok": false, "error": "invalid_params", "field": "nodeType", "given": "",
 "reason": "unknown node type ''", "valid_options": [...]}
```

`"given": ""` reads as "you passed an empty string", which sends you inspecting your
*value*. If you see `given: ""` on a field you know you set, check the **casing of the
key** first.

Worked example — one shot row (prompt + first frame → video generator → preview):

```json
{"ops": [
  {"kind": "add_node", "id": "t1", "nodeType": "textNode",
   "params": {"text": "she types, then pauses"}},
  {"kind": "add_node", "id": "i1", "nodeType": "imageNode",
   "params": {"imageUrl": "https://…"}},
  {"kind": "add_node", "id": "g1", "nodeType": "generatorNode",
   "params": {"type": "video", "modelId": "2.0 Pro-Fast", "ratio": "9:16",
              "resolution": "720p", "duration": 4, "generateAudio": false}},
  {"kind": "add_node", "id": "p1", "nodeType": "previewNode", "params": {}},

  {"kind": "connect", "source": "t1", "target": "g1"},
  {"kind": "connect", "source": "i1", "target": "g1", "targetHandle": "first_frame"},
  {"kind": "connect", "source": "g1", "target": "p1"}
]}
```

The `id` on an add op is a **batch-local alias** — connect ops in the same batch refer
to it directly, so you never need a round-trip to learn real node ids.

## Node types
16 types (from `flow_describe_nodes`). Flow: `— → asset` reads left-to-right.

| type | role | key params | in → out |
|---|---|---|---|
| `textNode` | Prompt source | `text` | — → text |
| `imageNode` | Image source (account-hosted URL) | `imageUrl` | — → image |
| `videoNode` | Video source (account-hosted mp4/mov) | `videoUrl` | — → video |
| `audioNode` | Audio source (account-hosted wav/mp3) | `audioUrl` | — → audio |
| `generatorNode` | Generate image / video / edit | see below | text + images → asset |
| `previewNode` | Show a result | none | asset → — |
| `seedNode` | Prompt Enhancer — 1 prompt → 1 stronger prompt | `modelId`, `mode`, `temperature`, `maxTokens`, `thinking` | text → text |
| `promptGeneratorNode` | Text Iterator — deterministic split, **no model** | `separatorMode` (`lines` \| `dot` \| `custom`), `customSeparator` | text → N texts |
| `anyLlmNode` | Any LLM call (instruction + context) | `modelId`, `prompt`, `temperature`, `maxTokens`, `topP`, `stop`, `thinking`, `responseFormat`, `jsonSchema`, `videoUrl`, `videoFps` | text(s) → text |
| `visualAnalysisNode` | Image Describer — image(s) → structured text | `modelId`, `forwardImages`, `temperature`, `maxTokens`, `thinking` | image(s) → text |
| `lastFrameNode` | Extract an upstream video's last frame as an image (shot chaining) | **none** | video generator → image |
| `stitchNode` | Join 2+ videos in `in-0..in-7` order, hard cuts | **none** | 2+ video generators → asset |
| `finalizeNode` | Finalize Draft — promote a draft video to its final resolution | **none** | 1 video generator (`draft=true`) → video |
| `layersNode` | Split into Layers (Seedream layer decomposition) | `modelId` (layer-capable image model) | 1 image → base + layers (whole stack, or one image on `output-0` / `output-N`) |
| `audioGenNode` | Generate audio (Seed Audio 1.5) — speech, music, sound | see *Audio nodes* below | text (+ audio / 1 video / 1 image) → audio |
| `audioSplitNode` | Separate tracks (Seed Audio 1.5) | `modelId`, `prompt`, `pass` | 1 audio → up to 6 tracks |

There is **no export/save node**: every result already lands in the user's Outputs
library, and the workspace thumbnail comes from the run's newest still. "Save it" /
"export it" needs no node and no tool call.

**`generatorNode` params** (image and video sets are mutually exclusive — set
the ones matching `type`):
- `type` — `image` \| `video` \| `edit`
- `modelId` — short alias from `flow_list_models` (e.g. `4.5`, `2.0 Pro`)
- **image:** `size` (e.g. `2048x2048`), `aestheticMode`
  (`balanced` \| `high_aesthetic` \| `photorealism` \| `cinematic`),
  `guidanceScale` (supported models only), `outputFormat` (`jpeg` \| `png`),
  `batchSize` (1..model max, sequential)
- **edit:** `size` — a size **level** (e.g. `3K`), not a preset; unset is 2K.
  `ratio` only where the level needs one (`5.5` at `3K` / `4K`). See *An `edit`
  generator's size* below
- **video:** `ratio` (e.g. `9:16`), `resolution` (e.g. `720p`), `duration` (s,
  within model min/max), `generateAudio`, `serviceTier` (`default` \| `flex`),
  `frames` (`25+4n`, overrides duration; supported models only), `draft`
  (1.5 Pro only), `returnLastFrame`, `referenceVideoUrls`, `referenceAudioUrls`
- **both:** `seed`

`lastFrameNode` / `stitchNode` accept **only a video `generatorNode`** source —
gated server-side at connect time. A `lastFrameNode` takes exactly one incoming
edge; each of a `stitchNode`'s `in-0..in-7` handles must be free and every input
must match the others' ratio + resolution.

**Model quick-reference** (always confirm with `flow_list_models` — this is a
convenience map, not the source of truth):
- Image `modelId`: `5.0-Pro` (max 1 sequential image), `5.0` / `4.5` / `4.0`
  (up to 10 sequential images), `5.0-Lite` (supports `guidanceScale`,
  `outputFormat`). "Sequential images" is `batchSize`/output count, not a
  reference-image cap — image models don't expose `maxRefImages`; for an image
  model's reference-image support, read its capabilities from `list_models`.
- Video `modelId`: `1.5 Pro` (480p–1080p, 4–12s, audio, `draft`),
  `1.0 Pro` / `1.0 Pro-Fast` (1–12s, **no audio**; `Pro-Fast` has **no last
  frame**; `maxRefImages` = 0), `2.0 Pro` (up to 4K, 4–15s, audio,
  `maxRefImages` = 9), `2.0 Pro-Fast` (480/720p, audio), `2.0 Mini`
  (480/720p, no audio). `maxRefImages` is a **video-model-only** field.
- Newer video `modelId`s: `2.6` (720p / 1080p / 4K, **no 480p**, no `draft`,
  4–30s, audio, `taskType`, `maxRefImages` = 30), `2.6 Flash` (the cheaper 2.6:
  480p / 720p / 1080p, no 4K, no `draft`, 4–30s, audio, `taskType`,
  `maxRefImages` = 10), `2.5` (480p–4K, 4–30s, audio,
  `draft`, `taskType`, `maxRefImages` = 30), `2.5 Flash` (480/720p, 4–30s,
  audio, `taskType`, no `draft`, `maxRefImages` = 10). A new `2.6` node starts
  at 720p. 1080p and 4K cost more — ask the user first; only one 4K video per
  model renders at a time. Which to pick: see *Newer models* in
  `mcp-reference.md`.
- For `first_frame` chaining, pick a video model with first/last-frame support
  (all except `1.0 Pro-Fast`, which cannot emit a last frame).

**Seedream `5.5` in Flows.** `5.5` is an image `modelId` too, newer than the ones
in the list above (`flow_list_models(kind="image")` lists it):
- **One image per node.** `batchSize` is 1; 2 or more is rejected.
- **`size`** is one of its exact presets. The 1.5K, 2K and 1K ones come first
  (e.g. `1536x1536`, `2048x2048`, `1024x1024`); an unset `size` runs `1536x1536`.
  After them come nine 3K and nine 4K presets, one per ratio, each with an `id`
  such as `16:9 (4K)` in `capabilities.resolutions`: e.g. `2560x2560` and
  `3328x1872` at 3K, `2880x2880` and `3840x2160` at 4K (the largest, 8,294,400 px).
- **Ask the user before choosing a 3K or 4K preset. They cost more** than every
  smaller size, and 3K costs the same as 4K. The prices and the full rule are in
  *Seedream `"5.5"`* in `mcp-reference.md`. Stay at 2K or below unless the user
  asks for a larger image.
- The presets are for `type=image`. On an `edit` generator, `5.5` takes a size
  level instead, and `3K` / `4K` need a `ratio`: see *An `edit` generator's size*
  below.
- **`layersNode`** takes `5.5` (set its `modelId`): base + up to 29 layers. Every
  output image is billed, and a split is at most 2K, so it never reaches the
  3K / 4K price. Its outputs and locks: *Split into Layers* below.

**An `edit` generator's size.** A generator with `type=edit` (the canvas's Image
Editor) is sized the way `edit_image` is, by level:
- **`size`** is one of the model's `constraints.edit_sizes` in
  `flow_list_models(kind="image")`: `2K` / `3K` / `4K` on `4.5`, `5.0` and
  `5.0-Lite`; `1K` / `2K` / `3K` / `4K` on `4.0`; `1K` / `1.5K` / `2K` on `5.0-Pro`
  and `5.0-Flash`; `1K` / `1.5K` / `2K` / `3K` / `4K` on `5.5`. **Unset is 2K.**
- The output keeps the source image's shape, fitted inside that level, and
  `ratio` is refused.
- **`5.5` at `3K` / `4K` is the exception: `ratio` is required**
  (`constraints.edit_ratios`: `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3`,
  `21:9` or `4:5`) and the output takes that shape, so pick the one closest to
  the source image. **Ask the user first: it bills `5.5`'s top price**, as a 3K /
  4K image does, and the estimate shows it. The other models' edits cost the
  same at every level.
- A `"WxH"` preset as an edit's `size`, a level the model doesn't have, or a
  `ratio` the size doesn't need is refused with `invalid_params`, naming the
  field and the valid options. Nothing is saved, so set the level and try again.
- A flow saved before sizes existed may hold a preset on an edit node. It was
  never sent and still isn't: that node runs at 2K.

### Split into Layers (`layersNode`)
One image in; the base and its layers out. Every output image is billed, and a
split can take minutes.

**Outputs.** A wire from a `layersNode` sends the whole stack or one image of it:

| Source handle | Sends |
|---|---|
| none (the unnamed output) | The whole stack: the base, then each layer by z-index, as images the next node can use as references |
| `output-0` | The base only |
| `output-N` | The image in stack slot N only |

Name the handle with `flow_connect(source_handle="output-2")`, or with
`"sourceHandle": "output-2"` on a `flow_apply_batch` connect op.

- **A wire follows the slot, not one run's image.** After a new split,
  `output-2` sends whatever is in slot 2 then, unless that slot is locked.
- **Before the split has run, any `output-N` is accepted.** If the run doesn't
  bring that slot back, the step reading it fails. It never falls back to the
  whole stack.
- **After it has run, a slot it doesn't have is refused** with `invalid_params`
  on `sourceHandle`, and the reason lists the outputs the split does have.
  Any other handle name is refused the same way.
- **Into another `layersNode`, connect one `output-N`.** A split takes one
  image, so the whole stack of a split with more than one image is refused.

**Locks.** `flow_lock_layer(workspace_id, node_id, slot, locked=True)` locks or
unlocks one output, like the node's Lock button on the canvas:

| Param | Type | Required | Description |
|---|---|---|---|
| `workspace_id` | string | yes | The flow |
| `node_id` | string | yes | The `layersNode`. A full id or an unambiguous id prefix (8+ characters) |
| `slot` | integer | yes | The number in the handle: `0` is the base, `N` is `output-N` |
| `locked` | boolean | no | `true` (default) locks the slot, `false` unlocks it |

- **A locked slot keeps its current image when the split runs again**, and
  `output-<slot>` keeps sending that image. In the whole stack it keeps its
  place too. If the new split comes back shorter, a locked slot past its end
  is still there under its own number.
- **Lock before you re-run a split the user wants part of kept.** A new split
  replaces every slot that isn't locked.
- **A lock doesn't change what a split costs.** Every output image of the new
  split is billed.
- **The slot needs an image**, so run the split first. A slot with none is
  refused with `invalid_params` on `slot` (`this split has no output-N to lock;
  run it first or pick a current slot`), and a node that isn't a `layersNode`
  with `invalid_params` on `node_id`.
- **Returns** the updated node. Its `data.lockedLayers` holds the locked slots,
  each as `"<slot>": {url, title}`.

### Audio nodes
Both take **named target handles only** — a connect op without `targetHandle` is
rejected. An audio source is `audioNode`, `audioGenNode` or `audioSplitNode`.

**`audioGenNode`** handles: `prompt` (text sources, or set the `prompt` param),
`reference_audio` (up to 6 audio sources; preset `voices` count toward the 6; each
clip wav/mp3, 2–30 s, 180 s total), `reference_video` (1 video: `videoNode` or a video
generator's `video` output; mp4/mov, 4–360 s), `reference_image` (1 image, **never**
with audio or video). Params:
- `modelId` — from `flow_list_models(kind='audio')`
- `prompt` — the exact lines to speak, or the music / sound to make; ≤ 10,000 characters
- `voices` — `["speaker://<SPEAKER_ID>"]` preset voices (IDs and a starter list:
  *Preset voices* in `mcp-reference.md`); `asset://` / `file://` are refused
- `outputFormat` (`mp3` \| `wav`), `speechRate` (−50..100), `loudnessRate` (−50..100),
  `pitchRate` (−12..12), all default 0
- `includeSubtitles` — adds `subtitleUrl` (.srt)
- `includeVideo` — needs a `reference_video`; the re-voiced video comes out of the
  node's `video` output (`resultVideoUrl`)

Outputs `resultUrl` (audio) and `durationMs` on its default output.

**`audioSplitNode`** handles: `prompt` and `separate_audio` (exactly 1 audio, wav/mp3,
2–360 s, ≤ 90 MB). `pass` = `all` \| `speaker` \| `bgm` \| `sfx` picks which tracks
flow downstream; outputs `tracks` (`{url, type, description}`), `resultUrls`, `resultUrl`.

**Into Seedance:** wire an audio source into a video `generatorNode` with
`"targetHandle": "reference_audio"` to voice the clip; Seedance's own audio limits
still apply.

**Billing:** per **output** minute after the run — $0.15/min, $0.90/min with a
reference video, $0.05/min summed across separated tracks. The pre-run estimate
assumes 1 minute (separation: 2 tracks as long as the input). At most 6 minutes per
node, and a call can take several minutes, so use `flow_run_and_wait(timeout_s=600)`.
`flow_run_llm_node` can't run audio nodes; a graph run does.

## Layout
**Omit positions.** The server auto-places every node in its category column, so
add ops need no `x` / `y` at all. After building or editing a graph, call
`flow_auto_layout(workspace_id)` once to tidy the whole canvas into a clean
left-to-right layout.

`flow://guide/layout` is the source of truth for the column grid and row
spacing — read it there rather than here; this file covers call mechanics.

If you do place a node by hand (only when the user asks for a specific
arrangement), note the two shapes: inside a `flow_apply_batch` add op use nested
`position: {x, y}`; the standalone `flow_add_node` tool takes top-level `x` / `y`.
In a chained sequence the `lastFrameNode → next generator's first_frame` edge
often runs leftward — that's fine; positions are cosmetic, not enforced.

Keep a graph to **8–12 nodes**; beyond that, use a second workspace.

### Groups
A group is a named frame around two or more nodes that moves as one, like
**Group** on the canvas. Use groups to name the parts of a large flow ("Shot 1",
"Voice-over"). They only organise the canvas: runs, wires, results and credits
don't change, and a collapsed group's nodes still run.

| Tool | What it does |
|---|---|
| `flow_group_nodes(workspace_id, node_ids, label=None)` | Puts two or more nodes into a new group. `label` defaults to `"Group"` |
| `flow_update_group(workspace_id, group_id, label=None, collapsed=None)` | Renames a group, and / or shows it as one card (`collapsed=true`) or as its nodes in a frame (`collapsed=false`). What you leave out stays as it is; a blank `label` becomes `"Group"`. Pass at least one of the two |
| `flow_ungroup(workspace_id, group_id, node_ids=None)` | Removes the group, or takes only `node_ids` out of it. The nodes stay on the canvas either way; `flow_delete_node` deletes one |

- **Returns.** The first two return the group: `id`, `label`, `collapsed`,
  `nodeIds`. `flow_ungroup` returns `{"ok": true, "group": …}` with what is left
  of the group, or `null`.
- **`group_id` is the full id**, from `flow_group_nodes` or from a node's `group`
  in `flow_get_graph` (`{id, label, collapsed?}`; nodes with the same group id are
  one group). A short prefix is not accepted. `node_ids` take full ids or
  unambiguous id prefixes (8+ characters).
- **A node is in one group at a time.** Grouping a node that is already in a group
  moves it to the new one. There is no "add to group": to add a node, call
  `flow_group_nodes` again with the group's nodes plus the new one. That makes a
  new group with a new id, so pass the `label` again.
- **Refused, and nothing changes:** fewer than two different nodes, an empty
  `node_ids` on `flow_ungroup` (leave it out to remove the whole group), or a node
  that isn't in that group, all `invalid_params` on `node_ids`. An unknown
  `group_id` is `not_found`, and `candidates` lists the flow's group ids.

```
flow_group_nodes(workspace_id="{workspace_id}",
                 node_ids=["{text_id}", "{generator_id}", "{preview_id}"], label="Shot 1")
# → {id: "{group_id}", label: "Shot 1", collapsed: false, nodeIds: […]}

flow_update_group(workspace_id="{workspace_id}", group_id="{group_id}", collapsed=true)
flow_ungroup(workspace_id="{workspace_id}", group_id="{group_id}", node_ids=["{preview_id}"])
```

## Graph shapes
Distilled canonical shapes (all left → right):

1. **Simple image** — `textNode → generatorNode(type=image) → previewNode`.
2. **Enhanced pipeline** (default for a brief) —
   `textNode → seedNode → generatorNode(image) → previewNode`.
3. **Variation fan-out** —
   `textNode → anyLlmNode("write N variations, one per line") → promptGeneratorNode(separatorMode=lines) → N × generatorNode → previewNodes`.
   The Text Iterator only **splits** text; an LLM node has to write the variations first.
4. **Reference-driven** —
   `imageNode → visualAnalysisNode → anyLlmNode → generatorNode(image) → previewNode`.
   Also wire `imageNode` straight into the generator when the image model
   accepts reference images — check that model's reference-image support via
   `list_models` (image models don't expose a `maxRefImages` field).
5. **Video from stills** —
   `textNode(motion) + imageNode(first frame) → generatorNode(type=video) → previewNode`.
   ⚠️ If the still shows a **human face**, this shape is filter-gated — a photorealistic
   face on the `first_frame` handle is rejected even when fully AI-generated. Settle the
   character source before building the graph (see *Human subjects in video* in
   `mcp-reference.md`).
6. **Free-form LLM step** — `anyLlmNode`: instruction in `prompt`, context from
   connected text (briefs → shot lists, style transfer, rewriting).
7. **Voice line → Seedance clip** —
   `textNode(lines to speak) →(prompt) audioGenNode(voices=["speaker://…"]) →(reference_audio) generatorNode(video, Seedance) → previewNode`.
   Add a `previewNode` on the `audioGenNode` so the user hears the line before paying for video.
8. **Separate tracks** —
   `audioNode →(separate_audio) audioSplitNode(prompt="split the voice from the background music", pass=speaker) → previewNode`
   (or on into an `audioGenNode`'s `reference_audio`).

### Shot chaining + stitching
Multi-shot vertical video (e.g. TikTok) is why `lastFrameNode` and `stitchNode`
exist. One **row per shot**:

- **Shot:** `textNode(shot prompt) → generatorNode(video, ratio 9:16)`.
- **Continuity:** `generatorNode → lastFrameNode → next generator's` **`first_frame`**
  handle — the next shot opens on the previous shot's closing frame.
- **Assembly:** every shot generator → `stitchNode` (`in-0`, `in-1`, … = cut
  order) → `previewNode`. Max **8 shots per stitch** (handles `in-0..in-7`).
- **All `stitchNode` inputs must share ratio + resolution.** Hard cuts only —
  for a cut-only sequence, skip `lastFrameNode` and wire generators straight to
  `stitchNode`.

Edge rules are enforced at connect time: an invalid source or handle (e.g. a
non-video into `lastFrameNode`, an occupied `in-N`, mismatched dimensions) is
rejected with `invalid_params` naming the field — fix and retry, don't re-guess.

## Media inputs
- **Local file** → `create_media_upload` + `finalize_media_upload` (reverie tools); pass the returned URL as an `imageNode` `imageUrl`, a `videoNode` `videoUrl` (mp4/mov ≤ 50 MB), an `audioNode` `audioUrl` (wav/mp3 ≤ 15 MB), or a generator reference.
- **Web image** → `import_image_url` (reverie tool; clones to the user's account).
  Never wire a raw external URL into an `imageNode` — its `imageUrl` must be
  account-hosted.
- **Past generations** → `flow_search_gallery(query=...)` (reverie tool; returns account-hosted URLs safe for `imageNode` or generator reference).
- **Canvas drops** by the user are already account-hosted — read them from
  `flow_get_graph`.

## Errors
- **`invalid_params`** — the response names the field, the bad value, and
  `valid_options`. Fix using those options and retry; do not re-guess blindly.
  If it names a field you believe you set and reports `given: ""`, check the key's
  casing — see `apply_batch` payload shapes above.
- **`insufficient_credits`** — the balance doesn't cover the whole run's
  estimate, so nothing started. It comes with `credits` (what this run needs) and
  `available_credits` (what the user has): tell the user both and ask them to top
  up; do not retry. A run that has started is never stopped for credits.
  `flow_estimate_run` gives the figure beforehand.
- **`partial`** from `flow_run_and_wait` — some tasks are still running.
  Keep polling `flow_run_status` with the returned `task_ids`.
- **`InputImageSensitiveContentDetected.PrivacyInformation`** on a node — a human
  likeness was rejected on video input. **Stop the whole run, don't retry the node.**
  Content-policy rejections escalate against the account; see *Safety gating &
  blocking errors* in `mcp-reference.md`. Fix the character source before re-running.
- **`Account is suspended. Generation is not permitted.`** on a node — an account-wide
  compliance gate, not a canvas problem. Every other node in the run will fail the same
  way and re-running fixes nothing. Report it and stop.

### Probe one node before running a batch

`flow_run_and_wait` runs every node in the workspace — so when a run trips a gate
that escalates per attempt, one call can spend several rungs of the ladder before you
see the first error.

For any run whose inputs could be filter-sensitive — **human faces above all** — build
the full graph, then run **the one generator first** with `from_node_id` (it runs that
single node, nothing downstream), confirm it succeeds, and only then run the rest. The extra round-trip costs seconds; discovering the problem
three nodes deep can cost the account.

> `flow_estimate_run`, the node group tools (`flow_group_nodes`, `flow_update_group`, `flow_ungroup`, and a node's `group` in `flow_get_graph`) and what `insufficient_credits` carries synced against backend 74e05f5 (`app/mcp/flow/server.py`, `app/services/flow_workspace_service.py`, `app/services/flow_section_scope.py`, `app/services/credit_gate.py`; they land with projectreverie-backend#194) on 2026-12-24.
>
> Scoped runs (`scope_mode`, `section_source_node_id`, `section_source_handle` on `flow_run` / `flow_run_and_wait`), `flow_duplicate_workspace`, `flow_lock_layer` and the `layersNode` output handles (`output-0`, `output-N`) synced against backend 95db239 (`app/mcp/flow/server.py`, `app/mcp/flow/validation.py`, `app/mcp/flow/manifest.py`, `app/services/flow_section_scope.py`, `app/services/flow_workspace_service.py`, `app/services/flow_runner/inputs.py`, `app/services/flow_runner/runner.py`; all four are on backend `main` since 484f35c and live in production) on 2026-12-20.
>
> Flow presets (`flow_list_presets`, `flow_create_workspace_from_preset`: arguments, results, the `not_found` answer and the rules) synced against backend 32e9cd6 (`app/mcp/flow/server.py`, `app/services/flow_preset_service.py`, `app/services/flow_workspace_service.py`; the tools land with projectreverie-backend#193) on 2026-12-20.
>
> An `edit` generator's size (`size` as a level, `ratio` for `5.5` at 3K / 4K, what is refused, the 2K default) synced against backend `batch/loop-current` (`app/mcp/flow/validation.py`, `app/mcp/flow/manifest.py`, `app/services/model_registry.py`, `app/services/flow_runner/executors/generator.py`, `app/services/flow_section_scope.py`; it lands with projectreverie-backend#193, and until then an edit runs at 2K and a level is refused) on 2026-12-20.
>
> Seedream 5.5 in Flows (one image per node, the `size` presets with 3K / 4K, `layersNode` with up to 29 layers) synced against backend 95db239 (`app/services/model_registry.py`, `app/utils/model_registry.py`, `app/mcp/flow/server.py`, `app/mcp/flow/manifest.py`, `app/mcp/flow/validation.py`, `app/services/flow_runner/executors/generator.py`, `app/services/flow_runner/executors/layers.py`, `app/services/seededit_service.py`) on 2026-12-20.
>
> Synced against backend 6819202 on 2026-08-13. (The flow tool surface was first
> synced from the standalone `nodeflow-mcp` repo at cf82821 on 2026-07-18 — that
> was the repo's name then; it is Flows now, but the provenance stands.)
