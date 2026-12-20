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
4. Build the **whole graph in one `flow_apply_batch`** (add + connect ops
   together — fewer round-trips than `flow_add_node` / `flow_connect`
   one at a time), **omitting positions**. Fix mistakes with
   `flow_update_node`, `flow_disconnect`, `flow_delete_node`.
5. `flow_auto_layout(workspace_id)` — tidy the canvas after building or
   editing, before you run.
6. `flow_run_and_wait(workspace_id, timeout_s=300)` — use 600+ for video.
   Or `flow_run` + poll `flow_run_status`; fetch assets with
   `flow_get_results`.
7. Report result URLs. **Iterate, never rebuild:** `flow_update_node`, then
   re-run with `from_node_id` — which runs **that node only, never its
   downstream**, so re-run each downstream generator individually, in order.
   A plain run re-runs and **re-bills every generator in the workspace**,
   finished ones included. Before every re-run, `flow_get_graph` to pick up
   the user's manual canvas edits.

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
| `layersNode` | Split into Layers (Seedream layer decomposition) | `modelId` (layer-capable image model) | 1 image → base + layers |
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
  4–30s, audio, `taskType`, `maxRefImages` = 30), `2.5` (480p–4K, 4–30s, audio,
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
  3K / 4K price.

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
- **`insufficient_credits`** — stop and tell the user; do not retry.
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

> Flow presets (`flow_list_presets`, `flow_create_workspace_from_preset`: arguments, results, the `not_found` answer and the rules) synced against backend 32e9cd6 (`app/mcp/flow/server.py`, `app/services/flow_preset_service.py`, `app/services/flow_workspace_service.py`; the tools land with projectreverie-backend#193) on 2026-12-20.
>
> An `edit` generator's size (`size` as a level, `ratio` for `5.5` at 3K / 4K, what is refused, the 2K default) synced against backend `batch/loop-current` (`app/mcp/flow/validation.py`, `app/mcp/flow/manifest.py`, `app/services/model_registry.py`, `app/services/flow_runner/executors/generator.py`, `app/services/flow_section_scope.py`; it lands with projectreverie-backend#193, and until then an edit runs at 2K and a level is refused) on 2026-12-20.
>
> Seedream 5.5 in Flows (one image per node, the `size` presets with 3K / 4K, `layersNode` with up to 29 layers) synced against backend 95db239 (`app/services/model_registry.py`, `app/utils/model_registry.py`, `app/mcp/flow/server.py`, `app/mcp/flow/manifest.py`, `app/mcp/flow/validation.py`, `app/services/flow_runner/executors/generator.py`, `app/services/flow_runner/executors/layers.py`, `app/services/seededit_service.py`) on 2026-12-20.
>
> Synced against backend 6819202 on 2026-08-13. (The flow tool surface was first
> synced from the standalone `nodeflow-mcp` repo at cf82821 on 2026-07-18 — that
> was the repo's name then; it is Flows now, but the provenance stands.)
