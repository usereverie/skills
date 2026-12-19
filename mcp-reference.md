# Reverie MCP Reference

Parameter tables, model capabilities, constraints, and tool documentation for the `reverie` MCP server.

Load this file when actually calling MCP tools — see `SKILL.md` in the same directory for the workflow router (direct vs plan mode), product naming, and folder terminology.

**Pre-flight:** before generating, you can call `list_models` to see what's available, `get_credit_balance` to check credits, and `get_generation_capacity` to check how many generations can run concurrently right now (plan `limit`, current `in_flight`, and free `available` slots — not a credit quota).

---

## Image Generation (`generate_image`)

Generate images from text prompts using Seedream models.

### Parameters

| Parameter | Type | Default | Options | Required |
|-----------|------|---------|---------|----------|
| `prompt` | string | — | Free text | Yes |
| `model` | string | `"4.0"` | `"5.0-Pro"`, `"5.0"`, `"5.0-Lite"`, `"4.5"`, `"4.0"` | No |
| `resolution` | string | `"1K"` | `"1K"`, `"2K"`, `"3K"`, `"4K"` (per-model — see Model Capabilities) | No |
| `batch_size` | int | `1` | 1–10 | No |
| `aspect_ratio` | string | `"1:1"` | `"1:1"`, `"16:9"`, `"4:3"`, `"3:4"`, `"9:16"`, `"21:9"`, `"adaptive"` | No |
| `watermark` | bool | `false` | — | No |
| `optimize_prompt` | string | `"auto"` | `"auto"`, `"fast"`, `"off"` | No |
| `aesthetic_mode` | string | `"balanced"` | `"balanced"`, `"high_aesthetic"`, `"photorealism"`, `"cinematic"` | No |
| `reference_image_urls` | list[str] | `null` | Image URLs (third-party auto-cloned into account storage) | No |

> **Defaults are cost-optimised** (`4.0` @ `1K`, single image) — always pass `model` and `resolution` explicitly rather than relying on the default when the user wants higher quality. `guidance_scale` and `output_format` are **not** `generate_image` parameters — see Model Capabilities below.

### Model Capabilities

| Model | Best For | Resolution | Max sequential (batch) images | Guidance Scale (canvas only) | Output Format (canvas only) |
|-------|----------|-----------|--------------------------------|-------------------------------|-------------------------------|
| **5.0-Pro** | Single highest-fidelity hero shot | 1K, 2K | 1 — don't pass batch params | No | default |
| **5.0** | Top quality, up to 10 sequential | 2K, 3K, 4K | 10 | No | default |
| **4.5** (recommended) | High quality, up to 10 sequential | 2K, 3K, 4K | 10 | No | default |
| **4.0** | Legacy, widest resolution range | 1K, 2K, 3K, 4K | 10 | No | default |
| **5.0-Lite** | Fast; tunable via canvas (guidance + format) | 2K, 3K, 4K | 10 | Yes (1–10) | jpeg, png |

> "Max sequential (batch) images" is the `batch_size` cap (output count per call). "Guidance Scale" / "Output Format" are `5.0-Lite` **model capabilities reachable only via the Flows canvas `generatorNode`** (`guidanceScale` / `outputFormat` params) — they are **not** parameters of the `generate_image` MCP tool, and no other model supports them at all. Reference-image (`reference_image_urls`) support is a separate axis from batch size — see Constraints below.

### Constraints
- Resolution is per-model: `5.0-Pro` = 1K/2K; `5.0` / `4.5` / `5.0-Lite` = 2K/3K/4K; `4.0` = 1K/2K/3K/4K.
- `batch_size` > 1 is disabled at `1K` resolution.
- `batch_size` (sequential output images per call) max: **1 for `5.0-Pro`, up to 10 for `5.0` / `4.5` / `4.0` / `5.0-Lite`** — see Model Capabilities above.
- `reference_image_urls` (input references) count limits are model-specific and not captured in this static table — check `list_models` for each model's reference-image support before relying on a specific cap.
- `guidance_scale` (1–10) and `output_format` (`jpeg` / `png`) are `5.0-Lite` capabilities reachable **only via the Flows canvas `generatorNode`** (`guidanceScale` / `outputFormat`) — they are not `generate_image` parameters, and the other models don't support them at all.
- `adaptive` aspect ratio fits the input reference image dimensions.

### Resolution Pixel Mapping (pixel-resolution image models)

These pixel dimensions apply to the pixel-resolution image models — `5.0-Pro`, `5.0`, `5.0-Lite`, `4.5`, and `4.0`. **Which resolutions are valid per model comes from the Model Capabilities table above** (e.g. `1K` only on `5.0-Pro` / `4.0`; `5.0` / `4.5` / `5.0-Lite` are 2K / 3K / 4K). Pick a resolution the chosen model supports, then read its pixel size below.

**1K:**
| Aspect Ratio | Pixels |
|-------------|--------|
| 1:1 | 1024x1024 |
| 16:9 | 1280x720 |
| 9:16 | 720x1280 |
| 4:3 | 1152x864 |
| 3:4 | 864x1152 |
| 21:9 | 1536x658 |

**2K (default):**
| Aspect Ratio | Pixels |
|-------------|--------|
| 1:1 | 2048x2048 |
| 16:9 | 2688x1512 |
| 9:16 | 1512x2688 |
| 4:3 | 2400x1800 |
| 3:4 | 1800x2400 |
| 21:9 | 3456x1480 |

**3K:**
| Aspect Ratio | Pixels |
|-------------|--------|
| 1:1 | 3072x3072 |
| 16:9 | 3200x1800 |
| 9:16 | 1800x3200 |
| 4:3 | 3072x2304 |
| 3:4 | 2304x3072 |
| 21:9 | 3584x1536 |

**4K:**
| Aspect Ratio | Pixels |
|-------------|--------|
| 1:1 | 3200x3200 |
| 16:9 | 4096x2304 |
| 9:16 | 2304x4096 |
| 4:3 | 3584x2688 |
| 3:4 | 2688x3584 |
| 21:9 | 4096x1792 |

---

## Image Variant (`create_variant`)

Regenerate an existing image visual with a new prompt, **replacing it in place**. Use this whenever the user is iterating on a visual they already generated — "try the same shot at sunset", "make it more dramatic", "regenerate, keep the style". The visual's row is updated; the previous prompt + asset are archived into the visual's variations history. Nothing is deleted, and no duplicate visual is created.

> **Use this instead of `generate_image` for any iterate / regenerate / "try again" request on an existing visual.** Calling `generate_image` for iteration creates a duplicate the user has to clean up manually — `create_variant` does not.

### Parameters

| Parameter | Type | Default | Notes | Required |
|-----------|------|---------|-------|----------|
| `visual_id` | string | — | ID of the existing image visual to regenerate in place | Yes |
| `prompt` | string | — | New prompt | Yes |
| `model` | string | parent's | Override with any image model (`"5.0-Pro"`, `"5.0"`, `"4.5"`, `"4.0"`, `"5.0-Lite"`); defaults to parent's | No |
| `resolution` | string | parent's | Valid values depend on the chosen model (see `generate_image` → Model Capabilities); defaults to parent's | No |
| `aspect_ratio` | string | parent's | Override `"1:1"`, `"16:9"`, etc. | No |
| `aesthetic_mode` | string | parent's | Override `"balanced"` / `"high_aesthetic"` / `"photorealism"` / `"cinematic"` | No |
| `optimize_prompt` | string | parent's | Override `"auto"` / `"fast"` / `"off"` | No |
| `watermark` | bool | parent's | Override watermark flag | No |
| `reference_image_urls` | list[str] | parent's | Override reference images | No |

Anything omitted is inherited from the parent visual. The variant stays in the same project (folder) as the parent.

### Constraints
- **Image visuals only.** Calling `create_variant` on a video visual returns an error. For video iteration, regenerate via `generate_video`.
- **batch_size is fixed at 1.** Each variant updates the single visual in place. To get multiple alternatives, call `create_variant` repeatedly — each call archives the previous state into the visual's variations history.

### When to use which image tool

| Tool | Use when |
|------|----------|
| `generate_image` | Brand-new visual from scratch (no existing visual to iterate on). |
| `edit_image` | Targeted instruction-based edit on an existing image (Seedream i2i) — e.g. "remove the person on the left", "change background to a beach". Produces a *new* visual; the original is preserved separately. |
| `create_variant` | The user is iterating the *prompt* of an existing visual ("same scene at sunset", "try it more cinematic"). Updates in place; no duplicate. |

### Example
```
generate_image(prompt="a quiet harbor at noon", model="4.5", resolution="2K", aspect_ratio="16:9", aesthetic_mode="cinematic")
# → returns visual id "v_abc123"

create_variant(visual_id="v_abc123", prompt="a quiet harbor at sunset")
# Same id "v_abc123", new asset. Old prompt + asset archived under metadata.variations[].

create_variant(visual_id="v_abc123", prompt="stormy harbor", aesthetic_mode="photorealism")
# Same id again. Override aesthetic_mode; everything else still inherited from the original (model 4.5, 2K, 16:9).
```

---

## Image Edit (`edit_image`)

Apply a targeted, instruction-based edit to an existing image (Seedream i2i mode) — e.g. "make the bubbles heart-shaped", "change the background to a beach", "remove the person on the left". Produces a **new** visual; the original is preserved separately. Synchronous — the edited asset URL is returned in the same call.

> When to reach for which image tool: see the comparison table in the `create_variant` section above. Rule of thumb — `generate_image` for new images from scratch, `edit_image` for targeted edits to a specific image, `create_variant` for re-prompting an existing visual in place.

### Parameters

| Parameter | Type | Default | Options | Required |
|-----------|------|---------|---------|----------|
| `prompt` | string | — | Description of the edit to apply | Yes |
| `image_url` | string | — | Public URL of the image to edit | Yes |
| `model` | string | `"4.5"` | `"4.5"`, `"5.0"`, `"5.0-Lite"`, `"4.0"` (no `5.0-Pro` — not supported for i2i edits) | No |
| `seed` | int | `null` | `-1` to `2147483647` for reproducibility | No |
| `watermark` | bool | `false` | — | No |
| `size` | string | `null` (the edit comes out at `"2K"`) | Output size level: `"2K"`, `"3K"`, `"4K"` on `4.5` / `5.0` / `5.0-Lite`; `"1K"`, `"2K"`, `"3K"`, `"4K"` on `4.0`; `"1K"`, `"1.5K"`, `"2K"` on `5.0-Pro` / `5.0-Flash` / `"5.5"`. The output keeps the source image's aspect ratio, fitted inside that size. `"5.5"` also takes `"3K"` and `"4K"`, which need `aspect_ratio` and cost more: see *Seedream `"5.5"`* below | No |
| `aspect_ratio` | string | `null` | Only for `"5.5"` at `size="3K"` / `"4K"`, where it is required: `"1:1"`, `"16:9"`, `"9:16"`, `"4:3"`, `"3:4"`, `"3:2"`, `"2:3"`, `"21:9"` or `"4:5"`. Ignored at every other size | No |
| `project_name` | string | `null` | Case-insensitive Studio project name (defaults to "General") | No |
| `name` | string | `null` | Friendly name for the output visual | No |

### Constraints
- Input image must be JPEG or PNG, ≤ 10 MB, aspect ratio between 1:3 and 3:1, and ≤ 36,000,000 total pixels.
- `edit_image` always produces a *new* visual row — it does not modify the source. To iterate on the *prompt* of a visual in place, use `create_variant` instead.

---

## Video Generation (`generate_video` + `check_generation_status`)

Generate videos from text prompts using Seedance models. Video generation is **async** — you get a `task_id` back and must poll `check_generation_status` (the unified status tool — works for video task IDs and image visual IDs). Note the parameter name: `check_generation_status` takes `generation_id`, not `task_id` — pass the `task_id` value there.

> **Audio default:** Videos should be generated **with audio** by default. Pass `audio_sync=true` and use an audio-capable model (`1.5 Pro`, `2.0 Pro`, `2.0 Pro-Fast`) unless the user explicitly asks for a silent / no-audio video. This is especially important when the prompt contains speech cues like "make it say", "says", "speaks", "narrates", "sings", "voiceover", or references music, dialogue, or sound effects. Audio doubles generation cost (2x) — mention this once when the user's prompt is expensive or ambiguous, but don't ask permission for every clip.

### Parameters

| Parameter | Type | Default | Options | Required |
|-----------|------|---------|---------|----------|
| `prompt` | string | — | Free text | Yes |
| `model` | string | `"1.5 Pro"` | `"1.5 Pro"`, `"1.0 Pro"`, `"1.0 Pro-Fast"`, `"2.0 Pro"`, `"2.0 Pro-Fast"`, `"2.0 Mini"` | No |
| `duration` | int | `5` | Seconds — 1.0 family: 1–12; `1.5 Pro`: 4–12; 2.0 family: 4–15 | No |
| `aspect_ratio` | string | `"16:9"` | `"16:9"`, `"4:3"`, `"1:1"`, `"3:4"`, `"9:16"`, `"21:9"`, `"adaptive"` (Smart ratio — `1.5 Pro` + 2.0 family only) | No |
| `resolution` | string | `"480p"` | `"480p"`, `"720p"`, `"1080p"`, `"4K"` — `4K` is `2.0 Pro` only; `2.0 Pro-Fast` / `2.0 Mini` cap at `720p` | No |
| `first_frame_url` | string | `null` | Public image URL — literal opening frame | No |
| `last_frame_url` | string | `null` | Public image URL — literal closing frame | No |
| `reference_image_urls` | list[str] | `null` | Public image URLs — style/character refs (NOT literal frames) | No |
| `audio_sync` | bool | `false` (MCP) / **pass `true` by default** (skill) | — | No |
| `project_name` | string | `null` | Case-insensitive Studio project name (defaults to "General") | No |
| `name` | string | `null` | Friendly name for the output visual | No |

> The MCP `generate_video` schema is **free-form** (parameters are accepted as plain strings/ints without a hard per-model enum). The authoritative per-model constraints — valid resolutions, duration range, `adaptive` ratio, audio support, and reference-image limits — come from `list_models`. Validate model-specific choices against it before generating.

### Frame mode vs Reference mode

Two mutually-exclusive ways to give the model an image:

- **Frame mode** (`first_frame_url` / `last_frame_url`): the image becomes the literal first/last frame of the video. Use when the user wants the generated clip to start/end on an exact picture they provided.
- **Reference mode** (`reference_image_urls`): the image is treated as a style/character reference. The model is guided by it but the image is *not* inserted as a frame. Use when the user says "use this as a character reference", "in the style of", "match this look", etc.

**Per request, never combine the two** — the backend rejects mixed payloads. Pick one mode based on the user's intent.

| Mode | Models that support it | Max images |
|------|------------------------|-----------|
| Frame (first only) | All Seedance models | 1 |
| Frame (first + last) | 1.5 Pro, 1.0 Pro, 2.0 Pro, 2.0 Pro-Fast, 2.0 Mini (NOT 1.0 Pro-Fast) | 2 |
| Reference | 2.0 Pro, 2.0 Pro-Fast, 2.0 Mini | 9 images (2.0 Pro / 2.0 Pro-Fast also accept +3 videos +3 audio — canvas `generatorNode` only, `generate_video` does not expose video/audio reference params; 2.0 Mini is images-only) |

### Human subjects in video — ModelArk digital-asset gating

ModelArk gates recognisable human likeness on **video input**. A photorealistic human
face reaching a video model as `first_frame_url` is rejected upstream with:

```
InputImageSensitiveContentDetected.PrivacyInformation
"The request failed because the input image may contain real person."
```

**This fires on fully synthetic faces.** A Seedream character sheet generated with
`aesthetic_mode="photorealism"` trips it. The filter tests likeness, not provenance — it
has no way to know the face was never real, and the better your character-consistency
chain works, the more reliably it trips. Image generation is not gated this way; only
video ingestion is. So a chain can pass Phase A cleanly and fail 100% of Phase B.

`aesthetic_mode` is an **image** parameter and has no effect on this **video** filter.
Dropping to `cinematic` or `balanced` is not a fix.

ModelArk accepts two compliant sources for a human character in video:

| Path | How | Notes |
|---|---|---|
| **Preset digital-character library** | Pass `asset://asset-…` as a reference image | ~5,900 pre-cleared portraits. No extra subscription. |
| **Actors / authorized real person** | Requires the authorized-real-person subscription on the account | For a specific real person with consent on file. |

`asset://` URIs reach ModelArk **verbatim** and are resolved server-side — never rewrite
one to `https://`. Because they are *reference* images, they cannot be combined with
`first_frame_url` in the same call (see Frame vs Reference above).

### Browsing the preset portraits — `list_digital_characters`

`list_digital_characters` returns 3 candidates at a time: a numbered text index
followed by one image each, in the same order. Show them to the user and let them
pick a number.

```
list_digital_characters(country="Malaysia", gender="female", age_min=28, age_max=42)
# → text index + 3 images; ask for offset=3 to see the next 3
generate_video(prompt="...", reference_image_urls=["asset://asset-…"], model="2.0 Pro")
```

Parameters: `q`, `gender`, `country`, `occupation`, `age_min`, `age_max`, `offset`.
There is no `limit` — the page size is fixed at 3 to keep image cost predictable.

**Use `q` for role-ish concepts.** `occupation` (93 terms) and `country` (95) are
closed vocabularies — invent a value like `"Bakery Owner"` and you get zero rows,
which reads as an empty catalog. `q="bakery"` searches free text including each
persona's bio and finds them anyway. On a zero-result structured query the tool
returns the valid values, so recover by retrying rather than telling the user the
catalog has nobody suitable.

**Do not rank the faces yourself.** The catalog stores no physical description, so
there is nothing to rank on — present the candidates and let the user choose.

**Plan the character source at spec time, before spending stills credits.** For a
human-subject video job, pick one:

- **Faceless framing** — hands, over-the-shoulder, from behind, or face out of frame.
  The still → `first_frame_url` chain works normally. Cheapest fix; often no creative loss.
- **Preset portrait** — build on an `asset://` portrait in reference mode from the start.
  Trades literal frame control for a character that clears the filter.
- **A face you generated** — fine for **stills**, but do not plan video off it.

### Private real-human assets — verified people (quota-gated)

For users granted a private-asset quota, five tools cover a user's own verified
people (each group = one liveness-verified real person; assets are face-matched
against that person and yield `asset://` URIs that pass the likeness filter):

| Tool | Purpose |
|---|---|
| `start_person_verification(person_name)` | Start identity verification. Returns an H5 link — **hand it to the human**: the person opens it on their phone and completes the face liveness scan (single-use, 30-min expiry). The group is created under `person_name`. |
| `check_verification_status(session_id)` | Poll ~every 30 s until `completed` (returns the new `group_id`), or `failed`/`expired` (start a new session). |
| `upload_private_asset(group_id, url, name?)` | Add an asset by public https URL (image ≤30MB / video ≤50MB / audio ≤15MB). Ingestion is async and face-matched — starts as `Processing`. |
| `check_private_asset_status(asset_id)` | Re-sync from ARK. `Active` → use `asset://<id>` as a generation reference; `Failed` → error code/message (face mismatch is the common cause). |
| `list_private_assets(group_id?, asset_type?, offset?)` | Browse Active assets, 3 per page with thumbnails. |

The liveness step is the one thing an agent cannot do — always relay the H5
link and wait. Renaming/deleting people or assets is **not** available via
MCP: direct the user to **Sources → Private people** in the Studio UI (click a
group's name to rename it; trash icon "Delete group" removes it and all its
assets; per-asset pencil/trash icons rename/delete one asset).

Quota errors (403/409) mean the account has no private-asset quota (admin-set)
or all person slots are used.

### Audio / speech behaviour

- **Default to `audio_sync=true`** for every video request, unless the user says "no audio", "silent", "mute", "no sound", or similar. Use any audio-capable model: `1.5 Pro` (cheaper), `2.0 Pro`, or `2.0 Pro-Fast`.
- If the user's prompt asks the subject to say, sing, narrate, or speak specific words, **include the exact target line inside the `prompt`** (e.g. `...the presenter says: "Assalamualaikum, hari ini Re:source Friday saya ke 10"`). Keep the quoted line verbatim — do not translate or paraphrase.
- If the user picks (or you must pick) a model that does **not** support audio (`1.0 Pro`, `1.0 Pro-Fast`, `2.0 Mini`), warn them that the resulting video will be silent and offer `1.5 Pro`, `2.0 Pro`, or `2.0 Pro-Fast` as the audio-capable alternative before generating.
- Never silently drop the audio parameter. If you override the default (e.g. to save cost), say so in your response.

### Model Capabilities

| Model | Quality | Resolution | First / Last Frame | Reference Images | Audio Sync | Smart Ratio | Duration | Notes |
|-------|---------|-----------|--------------------|------------------|------------|-------------|----------|-------|
| **1.5 Pro** | Best (1.x) | 480p / 720p / 1080p | Yes / Yes | No | Yes (2x cost) | Yes | 4–12s | Recommended for audio + frame mode; Smart duration |
| **1.0 Pro** | High | 480p / 720p / 1080p | Yes / Yes | No | No | No | 1–12s | Frame-only |
| **1.0 Pro-Fast** | Good | 480p / 720p / 1080p | Yes / **No** | No | No | No | 1–12s | Fastest, first-frame only |
| **2.0 Pro** | Premium | 480p / 720p / 1080p / **4K** | Yes / Yes | **Yes (9 img + 3 vid + 3 aud)** | Yes (2x cost) | Yes | 4–15s | Only model with **4K**; multimodal refs; Smart duration |
| **2.0 Pro-Fast** | Premium-fast | 480p / 720p | Yes / Yes | **Yes (9 img + 3 vid + 3 aud)** | Yes (2x cost) | Yes | 4–15s | Faster 2.0; caps at 720p; Smart duration |
| **2.0 Mini** | Premium-lite | 480p / 720p | Yes / Yes | **Yes (9 images only)** | **No** | Yes | 4–15s | Cheapest 2.0; **no audio**; **no Smart duration** (explicit `duration` required); caps at 720p |

### Constraints
- `4K` resolution is available on **`2.0 Pro` only**. `2.0 Pro-Fast` and `2.0 Mini` cap at `720p`; the 1.0 family and `1.5 Pro` top out at `1080p`.
- Image inputs (frame OR reference) do **not** restrict resolution — valid resolutions are per-model only. Check `list_models` before picking a combination.
- `last_frame_url` is NOT supported by `1.0 Pro-Fast` (first-frame only).
- `audio_sync` is supported by `1.5 Pro`, `2.0 Pro`, and `2.0 Pro-Fast` only; doubles the generation cost. `1.0 Pro`, `1.0 Pro-Fast`, and `2.0 Mini` are silent.
- **Duration:** 1.0 family (`1.0 Pro` / `1.0 Pro-Fast`) = 1–12s; `1.5 Pro` = 4–12s; 2.0 family (`2.0 Pro` / `2.0 Pro-Fast` / `2.0 Mini`) = 4–15s.
- **Smart ratio** (`adaptive` aspect ratio) is available on `1.5 Pro` and the whole 2.0 family; the 1.0 family is fixed-ratio only.
- **Smart duration** (automatic duration) is available on `1.5 Pro`, `2.0 Pro`, and `2.0 Pro-Fast`; `2.0 Mini` and the 1.0 family require an explicit `duration`.
- **Reference images:** `2.0 Pro` / `2.0 Pro-Fast` accept up to **9 images + 3 videos + 3 audio** (video/audio refs are canvas `generatorNode` only — `generate_video` does not expose video/audio reference params); `2.0 Mini` accepts up to **9 images only** (no video/audio refs).

### Workflow Pattern

```
1. Call generate_video(prompt="...", ...) → get task_id
2. Wait ~30-60 seconds
3. Call check_generation_status(generation_id=task_id) → check status
4. If status is "pending" or "processing", wait and poll again
5. If status is "succeeded", the response includes video_url
6. If status is "failed", the response includes error details
```

---

## Newer models: Seedream `"5.5"`, Seedance `"2.6"` and Seedance `"2.5 Flash"`

These models take the same tools and parameters as the models above. This section lists only what is different about them. Some notes elsewhere in this file say a feature is "`5.0-Pro` / `5.0-Flash` only" or "`"2.5"` only", or that 4K video is "`2.0 Pro` only". Those notes were written before these models. The tables below say which of those features each newer model has, and they are the ones to follow: `task_type`, audio-only references and `"mov"` output work on `"2.6"`, `"2.5"` and `"2.5 Flash"`; 4K works on `"2.6"` and `"2.5"` as well as `2.0 Pro`; Draft is the one feature that is still `"2.5"` only. `list_models` is the live source for every flag and price.

### Seedream `"5.5"` — `generate_image`, `edit_image`

The newest Seedream. Like `5.0-Pro`, it makes one image per call. It differs from `5.0-Pro` in four ways: it goes above 2K (`"3K"` and `"4K"`, up to 8,294,400 px), it makes transparent images from a text prompt alone, it splits an image into up to 29 layers, and it doesn't support interactive editing.

| | `"5.5"` |
|---|---|
| Model id | `dola-seedream-5-5-261028` |
| `resolution` (`generate_image`) | `"1K"`, `"1.5K"`, `"2K"`, `"3K"`, `"4K"`. `"1K"`–`"2K"` are capped at 4,624,220 px. `"3K"` is about 6.2–6.6 million px and `"4K"` 8.1–8.3 million px, up to the model's cap of 8,294,400 px (exact sizes below). ModelArk refuses anything under 921,600 px |
| `aspect_ratio` at `"3K"` / `"4K"` | A fixed ratio is required: `"1:1"`, `"16:9"`, `"9:16"`, `"4:3"`, `"3:4"`, `"3:2"`, `"2:3"`, `"21:9"` or `"4:5"`. `"adaptive"` is refused at these two sizes (it works up to `"2K"`). Use `"3:2"` and `"2:3"` only at these two sizes |
| `size` (`edit_image`) | `"2K"` when left out. At `"1K"`, `"1.5K"` and `"2K"` the output keeps the source image's aspect ratio and `aspect_ratio` is ignored. At `"3K"` and `"4K"`, pass `aspect_ratio` too (the same nine ratios); without it the call is refused. The output takes that ratio, so pick the one closest to the source image |
| `batch_size` | **1 only**. Single-image model; don't pass batch params |
| `reference_image_urls` | Up to 9 (the platform cap) |
| `output_format` | `"png"` (the default on `5.5`) or `"jpeg"` |
| `optimize_prompt` | Standard only. `"fast"` quietly runs as standard |
| `background` | `"transparent"` returns a PNG with an alpha channel, from **text alone or with any number of references**. Unlike `5.0-Pro` / `5.0-Flash`, no input needs an alpha channel. `output_format` must be omitted or `"png"`. Left out or set to `"opaque"`, the image is opaque: the backend sends `opaque` for you, because ModelArk's own default (`auto`) can return alpha unasked. `"auto"` is not accepted |
| `edit_image(mode="layers")` | Base image + up to **29** layers (16 on `5.0-Pro` / `5.0-Flash`). Same return shape and restacking rules as *Decompose into layers*. A split is **at most `"2K"`**: with `size` left out it is sized from the source image, and `size="3K"` / `"4K"` is refused. Not combinable with `background` |
| Interactive editing (`<point>` / `<bbox>` tags) | **Not supported**. Use `5.0-Pro` or `5.0-Flash` |
| `seed` / `guidance_scale` | Rejected, as on every current Seedream |
| List price (USD) | Three tiers per output image, by its pixel count: $0.020 up to 2,601,123 px (every `"1K"` and `"1.5K"` size), $0.035 up to 4,624,220 px (`"2K"`), **$0.079 above that (every `"3K"` and `"4K"` size)**. **Plus $0.008 per input image** (references and the `edit_image` source; none are free). In a layer split, every output image (base + each layer) bills at its own size tier, and a split never reaches the $0.079 tier. `list_models` shows the tiers as `pricePerUnit` plus `priceTiers`: each entry is the price of an output of more than `abovePixels` |
| Rate limit | 50 images per minute per account by default (since 2026-12-01). A layer split reserves 30 of those up front and returns what it doesn't use, so two splits in one minute can hit the limit. Space them out |

Exact output sizes at `"3K"` and `"4K"` (width×height in px):

| `aspect_ratio` | `"3K"` | `"4K"` |
|---|---|---|
| `"1:1"` | 2560×2560 | 2880×2880 |
| `"16:9"` | 3328×1872 | 3840×2160 |
| `"9:16"` | 1872×3328 | 2160×3840 |
| `"4:3"` | 2944×2208 | 3296×2472 |
| `"3:4"` | 2208×2944 | 2472×3296 |
| `"3:2"` | 3120×2080 | 3504×2336 |
| `"2:3"` | 2080×3120 | 2336×3504 |
| `"21:9"` | 3864×1656 | 4368×1872 |
| `"4:5"` | 2272×2840 | 2560×3200 |

**Ask before choosing `"3K"` or `"4K"`. They cost more.** Both bill at $0.079 per image at list price: about 2.3× a `"2K"` image ($0.035) and about 4× a `"1K"` one ($0.020). `"3K"` and `"4K"` cost the same, so the choice between those two is about pixel size, not price. Stay at `"2K"` or below unless the user asks for a larger image; when they do, tell them the difference and let them choose.

Pick `"5.5"` for transparent assets made from a prompt (stickers, logos, cut-out product shots) and for layer splits with many elements. For a cheaper single image, pick `5.0-Flash`. To point at a region with `<point>` / `<bbox>`, pick `5.0-Pro`.

```
generate_image(prompt="Flat vector sticker of a red fox, thick white outline", model="5.5", resolution="1K", background="transparent")
edit_image(prompt="Split the title text and each product from the background", image_url="{url}", model="5.5", mode="layers")
# Above 2K, after the user has agreed to the higher price:
generate_image(prompt="Wide product hero shot on a marble counter, soft window light", model="5.5", resolution="4K", aspect_ratio="16:9")
edit_image(prompt="Change the background to a beach at sunset", image_url="{url}", model="5.5", size="4K", aspect_ratio="16:9")
```

### Seedance `"2.6"` and `"2.5 Flash"` — `generate_video`

`"2.6"` is the newest Seedance. It follows the 2.5-series rules (clips up to 30 s, `task_type`, audio-only references, `"mov"` output) and differs from `"2.5"` in two ways: it has **no 480p** and **no Draft**. `"2.5 Flash"` is the cheaper member of the 2.5 series. The table has `"2.5"` in the middle for comparison. Rows marked **differs** are where a model departs from `"2.5"`.

| | `"2.6"` | `"2.5"` | `"2.5 Flash"` |
|---|---|---|---|
| Model id | `dreamina-seedance-2-6-261215` | `dreamina-seedance-2-5-260628` | `dreamina-seedance-2-5-flash-261115` |
| `resolution` | **differs:** 720p / 1080p / 4K. **No 480p**: `resolution="480p"` is refused | 480p / 720p / 1080p / 4K | **differs:** 480p / 720p only |
| `resolution` left out | **differs:** 720p | 480p | 480p |
| 4K | Yes. One 4K job at a time per model: while one renders, a second is refused with a "try again" error (429). Wait a few minutes, or offer 1080p | same | **differs:** no 4K |
| 1080p and 4K encoding | 10-bit H.265/HEVC (720p is 8-bit). Some playback environments can't play it; VLC, mpv and QuickTime Player can. Say so when the user picks 1080p or 4K | same (480p and 720p are 8-bit) | n/a |
| References (`reference_image_urls` / `reference_video_urls` / `reference_audio_urls`) | 30 images + 10 videos + 10 audio | 30 images + 10 videos + 10 audio | **differs:** 10 images + 5 videos + 5 audio |
| `draft` + `finalize_draft_video` | **differs:** no. `draft=true` is refused. For a Draft preview, use `"2.5"` | Yes (480p preview → 1080p final by default, or 4K) | **differs:** no. `draft=true` is refused; check the preview at 480p instead |
| List price (USD per 1M tokens; with a video input in brackets) | **differs:** 720p 11.70 (7.00); 1080p 12.80 (7.70); 4K 5.20 (3.20) | 480p / 720p 10.70 (6.40); 1080p 11.70 (7.00); 4K 4.70 (2.90) | **differs:** 480p / 720p 7.0 (4.3) |
| `duration` | 4–30 s; `-1` = Smart duration | same | same |
| `aspect_ratio="adaptive"` (Smart ratio) | Yes | same | same |
| `first_frame_url` / `last_frame_url` | Yes / Yes | same | same |
| `generate_audio` | Yes. Pass `true` by default, as with every audio-capable model | same | same |
| Audio-only references | Yes | same | same |
| `task_type` | All five intents, with the locks in the `task_type` table | same | same |
| `output_format` | `"mp4"` / `"mov"` | same | same |
| `seed`, `watermark`, `return_last_frame` | Yes | same | same |
| `frames`, `camera_fixed`, `service_tier="flex"` | Rejected | same | same |

Any note in this file that says `task_type`, audio-only references or `"mov"` output is "`"2.5"` only" covers `"2.6"` and `"2.5 Flash"` too. Video and audio reference URLs follow the same hosting rule on all three models: account-hosted or `asset://`. A digital character (`asset://asset-…` in `reference_image_urls`) works on all three.

**Which one to pick**

| The user wants… | Pick |
|---|---|
| The newest model, at 720p or higher | `"2.6"` |
| 480p, a Draft preview before the full render, or about 9% lower cost at the same resolution | `"2.5"` |
| The cheapest 2.5-series clip, at 720p or below, with 10 / 5 / 5 references or fewer | `"2.5 Flash"` |

- **Suggest 720p unless the user asks for more.** On `"2.6"` it is also what you get when `resolution` is left out.
- **Ask before choosing 1080p or 4K. They cost more.** Cost follows pixels × seconds, so at the same length a 1080p clip costs about 2.5× the 720p one and a 4K clip about 4×. The 4K rate per token is lower, but a 4K clip has 9× the pixels of a 720p one. At list price a 5 s `"2.6"` clip with no video input is about $1.27 at 720p, $3.14 at 1080p and $5.10 at 4K. Tell the user the difference and let them choose.
- **Length costs too.** A 30 s clip costs about six times a 5 s one. Confirm long clips the same way.
- The user pays in credits. The prices above are list prices in USD; `list_models` has the live rates and `usdPerCredit` to convert them.
- `"2.0 Mini"` is still the tool's default model. Reach for `"2.6"`, `"2.5"` or `"2.5 Flash"` when the user names one of them, or needs what only they have: clips longer than 15 s, video edit / extend, or audio-only references.

```
generate_video(prompt="...", model="2.6", resolution="720p", duration=8, generate_audio=True)
generate_video(prompt="Extend the video: the drone keeps rising over the city at dusk", model="2.6", task_type="extend", reference_video_urls=["{account-hosted mp4}"], generate_audio=True)
generate_video(prompt="...", model="2.5", draft=True)   # 480p preview; promote it with finalize_draft_video
generate_video(prompt="...", model="2.5 Flash", resolution="720p", duration=12, generate_audio=True)
```

For prompt writing on these three models, see `prompts-guide/seedance-2.5-prompt-guide.md` and `prompts-guide/seedance-2.5-2.6-tutorial.md` (load them only when the user asks for prompt help).

---

## 3D Generation (`generate_3d` + `check_3d_status`)

Generate 3D models from text and/or images using ModelArk's Hyper3D Gen2 or Hitem3d 2.0. **Async** — `generate_3d` returns a `task_id`; poll `check_3d_status` until `status` is `"succeeded"` or `"failed"`. Typical wall-clock is 2–8 minutes per model. ModelArk retains `file_url` for **7 days only** — download promptly.

### Model picker

| Model | Inputs | Outputs | Param surface | Cost |
|-------|--------|---------|---------------|------|
| **`hyper3d`** (Hyper3D Gen2, default) | Text + 1–5 images (jpg/jpeg/png, ≤ 30 MB, ≤ 4096×4096) | glb (default) / obj / usdz / fbx / stl | Rich — material, mesh mode, polycount, HD texture, T/A-pose, etc. | Fixed $0.399 / model |
| **`hitem3d`** (Hitem3d 2.0) | 1–4 images only (jpg/jpeg/png/webp, ≤ 10 MB) — no text semantics | obj / glb / stl / fbx / usdz (passed as integer 1–5) | Narrower — resolution, face count, request type, view bitmap | $0.80 – $1.80 / model |

### `generate_3d` parameters

Shared:

| Parameter | Type | Default | Notes | Required |
|-----------|------|---------|-------|----------|
| `model` | string | `"hyper3d"` | `"hyper3d"` or `"hitem3d"` | No |
| `prompt` | string | `null` | Hyper3D: English, ≤ 400 chars. Hitem3d ignores prompt semantics. | No |
| `image_urls` | list[str] | `null` | Public HTTPS URLs (Hyper3D also accepts base64 `data:` URIs). Order matters for Hitem3d when `multi_images_bit` is set — `[front, back, left, right]`. | No |
| `fileformat` | string | model-default | Hyper3D: `"glb"`/`"obj"`/`"usdz"`/`"fbx"`/`"stl"`. Hitem3d: integer 1–5 as string (`"1"`=obj, `"2"`=glb, `"3"`=stl, `"4"`=fbx, `"5"`=usdz). | No |
| `seed` | int | `null` | 0–65535 (same seed ≠ identical output). | No |
| `project_name` | string | `null` | Case-insensitive Studio project (defaults to "General"). | No |
| `name` | string | `null` | Friendly name for the task. | No |

Hyper3D-only:

| Parameter | Type | Default | Notes |
|-----------|------|---------|-------|
| `material` | string | `"PBR"` | `"PBR"` / `"Shaded"` / `"All"` / `"None"` |
| `mesh_mode` | string | `"Quad"` | `"Raw"` (triangle) or `"Quad"` |
| `quality_override` | int | Raw 500k / Quad 18k | Raw: 500–1,000,000. Quad: 1,000–200,000. Recommended ≥ 150,000. |
| `hd_texture` | bool | `false` | Enables 4K textures (forces HighPack). |
| `use_original_alpha` | bool | `false` | Preserves input transparency. |
| `addons` | string | `null` | `"HighPack"` for 4K texture maps (otherwise 2K). |
| `bbox_condition` | list[int] | `null` | `[x, y, z]` bounding-box override. Usually omit. |
| `ta_pose` | bool | `false` | Forces T/A-pose for humanoid models. |
| `subdivisionlevel` | string | `null` | `"high"` / `"medium"` / `"low"`. Ignored if `quality_override` is set. |

Hitem3d-only:

| Parameter | Type | Default | Notes |
|-----------|------|---------|-------|
| `resolution` | string | `"1536"` | `"1536"` or `"1536pro"` |
| `face` | int | `null` | Polygon count, 100,000 – 2,000,000 |
| `request_type` | int | `3` | `1` = geometry only, `3` = geometry + textures |
| `multi_images_bit` | string | `null` | 4-char bitmap for the views provided in `image_urls`, order `[front, back, left, right]`. Example: `"1010"` = front + left views. |

### `check_3d_status` parameters

| Parameter | Type | Notes | Required |
|-----------|------|-------|----------|
| `task_id` | string | The `task_id` returned by `generate_3d` | Yes |

Polling pattern: every ~15 seconds until `status` is `"succeeded"` or `"failed"`. On success the response contains `file_url`, `file_format`, and `completion_tokens`. On failure it contains `error_code` + `error_message`.

### Workflow

```
1. generate_3d(model="hyper3d", prompt="a stylized low-poly fox", fileformat="glb")
   # → { task_id: "...", model_id: "...", status: "queued" }
2. Wait ~30s, then poll check_3d_status(task_id) every ~15s.
3. When status == "succeeded": download file_url within 7 days.
```

> **3D models are not pollable via `check_generation_status`** — use `check_3d_status`. Conversely, video task IDs / image visual IDs are not pollable via `check_3d_status`. Different backing tables.

---

## Audio Generation (`generate_audio` + `separate_audio_tracks`)

Seed Audio 1.5 makes speech, music and sound effects, and splits a recording into separate tracks. Both tools are **async**: they return `{"visual_id": ..., "status": "pending"}` at once. Poll `check_generation_status(generation_id=visual_id)` every ~10–20 s until `status` is `succeeded` or `failed`. A long job can take several minutes, and a video dub about 10 minutes.

**Don't confuse the tool with the flag.** The `generate_audio` *tool* makes a standalone audio file. `generate_video`'s `generate_audio` / `audio_sync` *parameter* only turns on a video clip's own soundtrack. To give a Seedance clip a specific voice line, make the line with the tool, then wire it into a Flows video `generatorNode`'s `reference_audio` (see *Audio nodes* in `flow-reference.md`).

A succeeded audio result carries `asset_url` (the audio, or the first track), `duration_ms`, and when present `subtitle_url`, `video_url` and `tracks`. Audio results don't show on the image/video Visuals pages; find them with `list_visuals(type="audio")`.

### `generate_audio` parameters

Text-to-audio when no reference is given. Reference-to-audio otherwise: clone a voice from a clip, use a preset voice, dub or score a video, or voice an image.

| Parameter | Type | Default | Notes | Required |
|-----------|------|---------|-------|----------|
| `prompt` | string | — | What to say or make. For speech, write out the exact lines to be spoken. At most 10,000 characters; longer is refused, not truncated. | **Yes** |
| `model` | string | `"Seed Audio 1.5"` | Audio model name; see `list_models` → `audioModels`. | No |
| `reference_audio_urls` | string[] | — | Account-hosted wav/mp3 clips (a voice to clone, a style to match). Each clip 2–30 s and at most 15 MB; at most 180 s in total. | No |
| `voices` | string[] | — | Preset voices, each `speaker://<SPEAKER_ID>` (see *Preset voices* below). `reference_audio_urls` and `voices` together count toward **at most 6** audio references. | No |
| `reference_video_url` | string | — | One account-hosted mp4/mov to dub or score, 4–360 s, at most 200 MB. Billed at the video rate. | No |
| `reference_image_url` | string | — | One account-hosted image to voice. **Can't be combined** with audio or video references. | No |
| `output_format` | string | `"mp3"` | `"mp3"` or `"wav"`. | No |
| `speech_rate` | int | `0` | Speaking speed, −50 to 100. | No |
| `loudness_rate` | int | `0` | Loudness, −50 to 100. | No |
| `pitch_rate` | int | `0` | Pitch in semitones, −12 to 12. | No |
| `include_subtitles` | bool | `false` | Also return an SRT file (`subtitle_url`). | No |
| `include_video` | bool | `false` | Also return the reference video with the new audio (`video_url`). Needs `reference_video_url`. | No |
| `name` | string | — | Friendly name for the result. | No |

### `separate_audio_tracks` parameters

Splits one recording into up to 6 tracks. Each entry in `tracks` is `{url, type, description}`, where `type` is `speaker`, `sfx`, `bgm` or `composite`.

| Parameter | Type | Default | Notes | Required |
|-----------|------|---------|-------|----------|
| `audio_url` | string | — | Exactly one account-hosted wav/mp3, 2–360 s, at most 90 MB. The `asset_url` of an earlier `generate_audio` result works. | **Yes** |
| `prompt` | string | — | What to separate, e.g. `"Split the voice from the background music"`. | **Yes** |
| `model` | string | `"Seed Audio 1.5"` | Audio model name. | No |
| `name` | string | — | Friendly name for the result. | No |

### Constraints
- **Every input URL must be account-hosted.** Bring a local file in with `create_media_upload` + `finalize_media_upload`; audio uploads are capped at 15 MB and video at 50 MB, below the model's own limits. You can also reuse an `asset_url` from an earlier result.
- **`asset://` is refused** by both tools: Seed Audio can't read it. For an avatar-library voice, pass the voice's audio file instead. `file://` voices are refused too.
- Output is at most **6 minutes** per request. A request outside any limit is refused before it runs, and nothing is charged.
- ModelArk allows only 5 audio calls at once per account. When it's busy, a job waits for a slot for up to 10 minutes, then fails with "Audio generation is busy" and is not charged.

### Pricing
Billed per minute of the **actual output**, after the job finishes. A failed, refused or blocked job is not charged. List rates at launch, in USD per output minute:

| Task | Rate | `pricesPerMinute` key |
|---|---|---|
| Generate (text, audio clips, voices or an image) | $0.15 | `audio` |
| Generate with a reference video | $0.90 | `audio_video_ref` |
| Separate tracks (summed across every returned track) | $0.05 | `audio_separation` |

The live rates are in `list_models` → `audioModels[].pricesPerMinute`, and `usdPerCredit` converts them to credits. Pre-run estimates assume 1 minute of output for generation, and 2 tracks as long as the input for separation. Tell the user the real charge follows the actual length: a 1-minute clip split into voice + music bills about 2 minutes.

### Preset voices (`speaker://`)
`voices` takes premium preset voices from the Seed Speech TTS 2.0 voice list: https://docs.byteplus.com/en/docs/byteplusvoice/tts-voice-list. The ID is the part after `speaker://`, made of letters, digits, `_` and `-`. **Never invent an ID.** Display names often differ from IDs (the voice named "Blair" is `en_female_nadia_uranus_bigtts`), so copy the ID column.

A starter list, copied from that page:

| ID | Language | Voice |
|---|---|---|
| `speaker://en_female_stokie_uranus_bigtts` | American English | Stokie, female: trendy, casual, expressive |
| `speaker://en_female_dacey_uranus_bigtts` | American English | Dacey, female: crisp, confident, engaging |
| `speaker://en_male_tim_uranus_bigtts` | American English | Tim, male: clear, versatile, friendly mid-range |
| `speaker://en_male_kevin_uranus_bigtts` | American English | Kevin, male: young, clear, fluent |
| `speaker://zh_female_vv_uranus_bigtts` | Chinese | Vivi, female: youthful, vibrant |
| `speaker://zh_female_xiaohe_uranus_bigtts` | Chinese | Mindy, female: gentle, soft-spoken |
| `speaker://zh_male_m191_uranus_bigtts` | Chinese | Kian, male: steady, clear mid-range |
| `speaker://zh_male_taocheng_uranus_bigtts` | Chinese | Cedric, male: steady, articulate |

Only `zh_female_vv_uranus_bigtts` appears in Seed Audio's own examples. The others come from the TTS 2.0 list that the Seed Audio API points to. Before a long job with a new voice, run a short test line with it.

### Workflow Pattern

```
1. generate_audio(prompt='A warm narrator says: "Welcome back to the studio."',
                  voices=["speaker://en_male_tim_uranus_bigtts"]) → visual_id
2. Poll check_generation_status(generation_id=visual_id) every ~10-20 s
3. succeeded → asset_url (mp3), duration_ms; tell the user the charged length
4. To voice a Seedance clip with it: on the Flows canvas, wire the audio into a
   generatorNode's reference_audio (see flow-reference.md, Audio nodes)
```

```
separate_audio_tracks(audio_url="{asset_url}", prompt="Split the voice from the background music")
→ poll → tracks: [{url, type: "speaker"}, {url, type: "bgm"}]
```

---

## Text Generation (`generate_text`)

Generate text using Seed LLM models.

### Parameters

| Parameter | Type | Default | Options | Required |
|-----------|------|---------|---------|----------|
| `prompt` | string | — | Free text | Yes |
| `model` | string | `"2.0 Pro LLM"` | `"2.0 Pro LLM"`, `"2.0 Lite"`, `"2.0 Mini"`, `"1.8"`, `"1.6"`, `"1.6-flash"` | No |
| `system_prompt` | string | `null` | Free text | No |

### Models
- **2.0 Pro LLM** — Latest and most capable.
- **2.0 Lite** — Balanced quality and cost.
- **2.0 Mini** — Fast, low cost.
- **1.8** — Strong general-purpose.
- **1.6** — Stable, good quality.
- **1.6-flash** — Fastest, lowest cost.

> These are Seed **LLM** models — the `2.0 Lite` / `2.0 Mini` here are text models, distinct from the Seedance **video** models of the same names.

---

## Safety gating & blocking errors

### Content-policy rejections are cumulative — stop the batch

A rejection carrying a content-policy code (e.g.
`InputImageSensitiveContentDetected.PrivacyInformation`) is not just a failed
generation. It is recorded as a **safety event against the account**, and safety events
escalate:

| Safety events | Window | Result |
|---|---|---|
| 1st | 30 days | warning — no status change, nothing visible to the user |
| 2nd | 30 days | account **suspended** |
| 3rd | 90 days | account **terminated** |

Because the first event is silent, the second one arrives as a surprise — and it locks
**all** generation, not just the call that tripped it.

**When a generation fails with a content-policy code: stop.** Do not retry it, and do
not move on to the next item in the batch. Report the flag to the user and let them
decide. Retrying a filter-tripping input is the single fastest way to escalate a
recoverable warning into a locked account, and a batch is the worst place to find out.

This is why human-subject video wants a **one-clip probe before the batch** — see
*Human subjects in video* above, and the canvas note in `flow-reference.md`.

### `Account is suspended. Generation is not permitted.` (403)

Reverie's **own compliance gate**, not a ModelArk error and not a billing problem. It
reads the account's status and blocks every generation tool — images, video, canvas,
3D, all of it — regardless of credit balance. Credits are untouched; nothing bills.

Diagnostic tell: a trivial unrelated `generate_image` also returns it. That confirms the
block is account-wide rather than specific to the input that tripped the filter.

It cannot be cleared from the MCP tools — it needs an operator status reset or an
appeal. **Surface it to the user plainly and stop.** Do not retry, do not try another
model, and do not switch to the canvas hoping for a different path; they all read the
same gate.

---

## Utility Tools

### Media inputs (images for generation / understanding)

ProjectReverie Visualfeed can only proxy known storage hosts. **Do not hotlink** product-page / Shopify / arbitrary CDN URLs into visuals.

| Source | Tool |
|--------|------|
| Local file on the agent machine | `create_media_upload(content_type, size_bytes, filename?)` → PUT bytes to `upload_url` → `finalize_media_upload(upload_id)` → use returned `asset_url` |
| Web / product-page image URL | `import_image_url(url)` → use returned `url` (account-hosted clone) |
| Already account-hosted / `asset://…` | Pass through to `generate_*` / `edit_image` |

MCP tools that accept image URLs (`edit_image`, `generate_image` refs, `generate_video` frames/refs) **auto-clone** third-party `http(s)` URLs via the same path before calling the API — but prefer calling `import_image_url` explicitly when the user pastes a web image.

### `import_image_url(url)`

Clone a public web image into the user's account storage (≤10 MB; PNG/JPEG/WebP/GIF). Returns `{"url": "<account-hosted>"}`. Errors: `unreachable_url`, `unsupported_media`.

### `create_media_upload` / `finalize_media_upload`

Direct upload of a local file (image ≤10 MB; video ≤50 MB; audio ≤15 MB). See tool descriptions for the 3-step flow. `finalize_media_upload` is the only source of the validated `asset_url`. Audio uploads (wav/mp3) feed `generate_audio` / `separate_audio_tracks` and the Flows `audioNode`.

### `list_models`
Returns all available models with their IDs, display names, and pricing. Call this first to see what's available. Audio models are listed in `audioModels`, each with `pricesPerMinute` (USD per output minute, keyed `audio` / `audio_video_ref` / `audio_separation`); `usdPerCredit` converts USD to credits.

### `get_credit_balance`
Returns the current user's available credits along with `plan_slug` and `plan_credits_per_month`. Credits are the sole currency that gates generation — USD wallet balance is not exposed. Check before batch operations.

### `get_generation_capacity`
No parameters. Returns the account's **concurrency** state, not a credit quota: `limit` (the plan's concurrent-generation ceiling), `in_flight` (generations currently pending/processing), and `available` (free slots right now). Pairs with `get_credit_balance` (which covers spend/credits) for pre-flight checks before a batch.

> **`limit: 1` on a cold account is a fallback, not your real ceiling.** `limit` reads the
> plan's `max_concurrent_generations`, and falls back to **1** when the plan can't be
> resolved — which is exactly what happens before the account's first generation, since
> the user row is created lazily on that first call. A pre-flight capacity check on a
> fresh account therefore under-reports, often badly (a plan whose real ceiling is 8 will
> read as 1). Re-check after the first successful generation before committing to a
> strictly sequential execution shape, or you will serialize a batch that could have
> fanned out.

---

## Project Tools

Projects group generated images and videos under the "Recent Projects" section of the Studio UI. When the user asks to "create a folder", "put this in a project", or "start a new workspace" in a Reverie context, use these tools — never a filesystem folder. (See `SKILL.md` for the full folder/Project terminology rules.)

### `list_projects`
Returns the current user's projects (`id`, `name`, `slug`, `visual_count`). Call this to show the user where their generations can be saved, or to resolve a fuzzy project name before generating.

### `create_project(name)`
Creates a new project. Names must be unique per user (1–100 chars). After creating, pass the same `name` as `project_name` to `generate_image` / `generate_video` to save generations into it.

### Using projects with generation
Both `generate_image` and `generate_video` accept an optional `project_name` argument (case-insensitive). Omit it to save to the default `"General"` project.

```
create_project(name="reverie-linkedin-mei")
generate_image(prompt="...", project_name="reverie-linkedin-mei")
```

To rename or delete a project, see **Project & Visual Management** below.

---

## Visual Lookup (`list_visuals`)

Find existing visuals the user wants to act on — typically before calling `create_variant` (which needs a `visual_id`) or when the user references something they generated earlier ("the harbor one", "clip-d-head-on-wheel").

### Parameters

| Parameter | Type | Default | Notes | Required |
|-----------|------|---------|-------|----------|
| `project_name` | string | — | Scope to one project (case-insensitive). Omit to search across all the user's projects. | No |
| `type` | string | — | `"image"`, `"video"`, `"audio"`, or `"llm"`. Omit for image, video and text results; audio is listed only with `type="audio"`. | No |
| `search` | string | — | Substring match (case-insensitive) against the visual's **prompt, name, and slug**. | No |
| `limit` | int | `20` | 1–100, most recent first. | No |

### Behaviour
- `search` matches `Visual.prompt`, `Visual.name`, **and** `Visual.slug` (kebab-case). So passing a slug verbatim — e.g. `search="clip-d-head-on-wheel"` — finds the visual directly. Partial slugs work too (`search="clip-d"`).
- Each item returned is trimmed to the agent-essential fields: `id`, `name`, `slug`, `type`, `prompt`, `model`, `asset_url`, `timestamp`, `folder_id`. Use the `id` for follow-up calls (e.g. `create_variant`).
- Top-level `total` indicates the unpaginated match count; raise `limit` (max 100) if the user asks for more.

### Typical chains

**Find then re-roll a specific visual the user names:**
```
list_visuals(search="clip-d-head-on-wheel")            # → [{ id: "v_abc...", ... }]
create_variant(visual_id="v_abc...", prompt="...")
```

**Enumerate a project before showing the user choices:**
```
list_visuals(project_name="reverie-linkedin-mei", type="image", limit=20)
```

**Find recent videos across all projects:**
```
list_visuals(type="video", limit=10)
```

> Use `list_visuals` instead of asking the user for an ID whenever they reference a visual by name, slug, or a description that maps to a prompt substring.

---

## Project & Visual Management

Rename, move, delete and restore the user's projects and visuals — the same actions as the ProjectReverie `/projects`, `/visuals` and `/settings/trash` pages. Resolve names and ids first with `list_projects` / `list_visuals`; never ask the user for a raw id.

| Tool | Parameters | What it does |
|------|------------|--------------|
| `rename_project` | `project_name`, `new_name` | Renames a project. `new_name` is 1–100 chars and unique per user. Returns the project's `id`, `name`, `slug`, `visual_count`. |
| `delete_project` | `project_name` | Deletes a project. Its visuals go to **Trash** (recoverable), not destroyed. Returns `{"deleted": "<name>", "id": ...}`. |
| `rename_visual` | `visual_id`, `name` | Renames a visual (image / video / text). `name` is 1–100 chars; the slug is re-derived from it. Returns the updated visual. |
| `move_visual` | `visual_id`, `project_name` (optional) | Moves a visual into another project. Omit `project_name` to unfile it back into `"General"` (`folder_id` becomes `null`). Returns the updated visual. |
| `delete_visual` | `visual_id` | Soft delete: moves the visual to Trash. It drops out of projects and `list_visuals`. Returns `{"trashed": "<id>", "name": ...}`. |
| `list_trash` | `limit` (1–100, default 20), `page` (default 1) | Lists trashed visuals, most recent first. Returns `{"items": [...], "total", "page", "total_pages"}` with the same trimmed fields as `list_visuals`. |
| `restore_visual` | `visual_id` | Restores a trashed visual. Returns the restored visual. |
| `permanently_delete_visual` | `visual_id` | **Irreversible.** Deletes a visual that is already in Trash. Returns `{"permanently_deleted": "<id>"}`. |

### Rules
- **System projects are protected.** `"General"` and `"Enhance"` can't be renamed or deleted — the call returns an `error`. Tell the user instead of retrying.
- **Confirm before deleting.** Ask the user before `delete_project`, and always before `permanently_delete_visual`. `delete_visual` is recoverable, but still say it went to Trash.
- **Trash is a two-step delete.** `permanently_delete_visual` only works on items `list_trash` shows — call `delete_visual` first. To undo a delete, `list_trash` → `restore_visual`.
- **Which id to pass.** `rename_visual` / `move_visual` / `delete_visual` take a visual's `id` **or slug** (from `list_visuals`). `restore_visual` / `permanently_delete_visual` take the `id` from `list_trash` — trashed visuals don't show up in `list_visuals`.
- `project_name` is case-insensitive, as in the other project tools.
- Errors come back as JSON with an `error` key; a visual the user doesn't own, or that isn't in Trash, returns `status_code` 404.

### Typical chains

**File a visual into a project the user names:**
```
list_visuals(search="harbor sunset")                    # → [{ id: "v_abc...", folder_id: null, ... }]
move_visual(visual_id="v_abc...", project_name="reverie-linkedin-mei")
```

**Undo an accidental delete:**
```
list_trash(limit=20)                                    # → { items: [{ id: "v_abc...", name: "harbor-sunset", ... }], ... }
restore_visual(visual_id="v_abc...")
```

**Empty one item from Trash (after the user confirms):**
```
delete_visual(visual_id="harbor-sunset")                # slug works here → { trashed: "v_abc...", ... }
permanently_delete_visual(visual_id="v_abc...")         # trashed id only
```

---

## Common Workflows

### Generate an image, then animate it as video
1. `generate_image(prompt="a serene mountain lake at sunset", model="4.5", aspect_ratio="16:9")`
2. Get the `asset_url` from the result
3. `generate_video(prompt="gentle water ripples and clouds drifting", first_frame_url="{asset_url}", model="1.5 Pro", audio_sync=true)`
4. Poll `check_generation_status(generation_id)` until complete

### Generate a video using a character/style reference (not a literal first frame)
1. Have one or more reference images (e.g. character sheets, mood boards) as public URLs.
2. `generate_video(prompt="the character walks through a neon-lit alley, cinematic", reference_image_urls=["{url1}", "{url2}"], model="2.0 Pro", audio_sync=true)` — use `2.0 Pro` (or `2.0 Pro-Fast`) for premium quality (up to 9 image refs), or `2.0 Mini` for cheaper runs (up to 9 image refs, but no audio).
3. Poll `check_generation_status(generation_id)` until complete. The model takes inspiration from the references but doesn't insert them as literal frames.

### Animate an image with spoken line ("make it say …")
1. `generate_video(prompt='the subject says: "Assalamualaikum, hari ini Re:source Friday saya ke 10", natural lip-sync, keep framing consistent with the reference image', first_frame_url="{asset_url}", model="1.5 Pro", audio_sync=true)`
2. Poll `check_generation_status(generation_id)` until complete — the returned video will include the spoken audio.

### Iterate on a visual (regenerate with a different prompt)
1. `generate_image(prompt="cyberpunk cityscape", aesthetic_mode="cinematic")` → returns visual `v_abc`
2. User asks "try a daytime version" → `create_variant(visual_id="v_abc", prompt="cyberpunk cityscape at noon, bright")`
3. User asks "more rainy" → `create_variant(visual_id="v_abc", prompt="cyberpunk cityscape at noon, heavy rain")`

The visual stays as a single tile; previous prompts + assets are kept in `metadata.variations[]` so the user can scroll back. Do **not** call `generate_image` again for these iterations — it creates duplicates.

### Iterate on a visual from a previous session (user names it by slug)
The user says "regenerate clip-d-head-on-wheel with a different angle" — but the visual was generated before this conversation started, so there's no id in context.

1. `list_visuals(search="clip-d-head-on-wheel")` → returns `[{ id: "v_xyz...", ... }]`
2. `create_variant(visual_id="v_xyz...", prompt="...same subject, low-angle shot")`

### Batch generation with different styles (when the user wants alternatives side-by-side)
Use this only when the user explicitly wants multiple visuals to compare in parallel — not for iteration:
1. `generate_image(prompt="cyberpunk cityscape", aesthetic_mode="cinematic")`
2. `generate_image(prompt="cyberpunk cityscape", aesthetic_mode="photorealism")`
3. `generate_image(prompt="cyberpunk cityscape", aesthetic_mode="high_aesthetic")`

---

## Tips

- **Prompt quality matters.** Be specific about composition, lighting, style, and subject. The `optimize_prompt` setting can help improve vague prompts.
- **Check your balance** with `get_credit_balance` before batch operations.
- **Use 4.5 or 5.0 for images** (up to 4K, up to 10 sequential images); reach for `5.0-Pro` for a single highest-fidelity hero shot (1K/2K only, `batch_size` fixed at 1), or `5.0-Lite` for faster generation or canvas-only `guidanceScale` / `jpeg`–`png` output tuning via the Flows `generatorNode` (not `generate_image` parameters).
- **Picking a video model**: default to `1.5 Pro` for audio + frame work; reach for `2.0 Pro` (or the cheaper `2.0 Pro-Fast`) when the user wants premium quality, 4K (2.0 Pro only), OR multiple style/character reference images (up to 9). Use `2.0 Mini` (up to 9 image refs, no audio) when cost matters more than premium quality. Default `audio_sync=true` unless the user asks for a silent clip — "make it say", "sings", and similar prompts imply audio is required.
- **Frame vs reference**: if the user wants the video to literally start (or end) on a specific image, use `first_frame_url` / `last_frame_url`. If they want the model to take stylistic/character cues from images without locking them as frames, use `reference_image_urls` (2.0 Pro, 2.0 Pro-Fast, 2.0 Mini only). Never combine both in the same call.
- **Video is async.** Always poll `check_generation_status` — do not assume instant results.
- **Audio is async too, and billed by actual length.** `generate_audio` / `separate_audio_tracks` return a `visual_id` to poll; the charge follows the output length, not the estimate.
- **Media inputs:** local file → `create_media_upload` / `finalize_media_upload`; web image → `import_image_url` (or rely on auto-clone). Never depend on hotlinked third-party CDNs for Visualfeed display.

---

> Seedream 5.5 at 3K / 4K (sizes, pixel caps, the $0.079 tier, the 2K limit and 29-layer count of a layer split) and `edit_image`'s `size` / `aspect_ratio` synced against backend 95db239 (`app/mcp/server.py`, `app/utils/model_registry.py`, `app/services/seededit_service.py`, `app/services/pricing_defaults.py`, `app/utils/pricing.py`; the feature landed in projectreverie-backend#184) on 2026-12-20.
>
> Seedance 2.6, and the Seedance 2.5 / 2.5 Flash rows next to it (4K on 2.5 included), synced against backend 95db239 (`app/utils/model_registry.py`, `app/mcp/server.py`, `app/services/pricing_defaults.py`, `app/utils/pricing.py`, `app/services/seedance_4k_gate.py`; projectreverie-backend#192) on 2026-12-20.
>
> Newer models (Seedream 5.5, Seedance 2.5 Flash) synced against backend 21beeaa (`app/utils/model_registry.py`, `app/mcp/server.py`, `app/services/pricing_defaults.py`) on 2026-12-09.
>
> Audio Generation synced against backend 70410ba / ba0eda1 (projectreverie-backend#177) on 2026-12-09.
>
> Project & Visual Management synced against backend 132b841 (projectreverie-backend#169) on 2026-12-07.
>
> Synced against backend 6819202 on 2026-08-13. (The flow tool surface was first
> synced from the standalone `nodeflow-mcp` repo at cf82821 on 2026-07-18 — that
> was the repo's name then; it is Flows now, but the provenance stands.)
