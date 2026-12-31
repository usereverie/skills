# Reverie MCP Reference

Parameter tables, model capabilities, constraints, and tool documentation for the `reverie` MCP server.

Load this file when actually calling MCP tools — see `SKILL.md` in the same directory for the workflow router (direct vs plan mode), product naming, and folder terminology.

**Pre-flight:** before generating, you can call `list_models` to see what's available, `get_credit_balance` to check credits, and `get_generation_capacity` to check how many generations can run concurrently right now (plan `limit`, current `in_flight`, and free `available` slots — not a credit quota). To tell the user what a job costs before it starts, call `estimate_generation` (image, edit, text, audio), `estimate_video` (video) or `flow_estimate_run` (a flow): see *Credits before a job starts* below.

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
| Enhance tools (`add_enhance_images` → `start_enhance_items`) | The user wants the same photo, only bigger or sharper ("upscale this", "make it sharper"). Upscales to 2K with no prompt and no change to the picture. See *Enhance* below. |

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

> **Same photo, only bigger or sharper?** To upscale a photo to 2K without changing it, use the Enhance tools (see *Enhance* below), not `edit_image` with a prompt of your own: Enhance takes no prompt and keeps the picture as it is.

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

> **A talking avatar reading a script?** For subtitles (SRT) spoken by one avatar, one clip per segment, use the Avatar Generator tools (see *Avatar Generator* below), not `generate_video` clip by clip.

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

### Private assets — verified people and original characters (quota-gated)

These tools cover a user's own verified people and original characters, each with
its own admin-set quota. A group is one person or one character, and its assets
yield `asset://` URIs for video references:

- **People:** real, liveness-verified. Each asset is face-matched against that
  person, and its URI passes the likeness filter.
- **Characters:** the user's own, not a real person. Never face-matched; BytePlus
  reviews the content instead. Create one with `create_character`.

| Tool | Purpose |
|---|---|
| `start_person_verification(person_name)` | Start identity verification. Returns an H5 link — **hand it to the human**: the person opens it on their phone and completes the face liveness scan (single-use, expires in 3 minutes, so send it right away). The group is created under `person_name`. |
| `check_verification_status(session_id)` | Poll ~every 30 s until `completed` (returns the new `group_id`), or `failed`/`expired` (start a new session). |
| `upload_private_asset(group_id, url, name?, rights_confirmed?)` | Add an asset by public https URL (image ≤30MB / video ≤50MB / audio ≤15MB). Ingestion is async — starts as `Processing`. Characters also need `rights_confirmed=True`, only after the user agreed to the rights statement (`create_character` returns it when called with `rights_confirmed=False`). |
| `check_private_asset_status(asset_id)` | Re-sync from ARK. `Active` → use `asset://<id>` as a generation reference; `Failed` → the error code, the message and what to do next. Go by the code and don't assume a face mismatch: a clip that is too short needs a longer clip, not a new face photo. |
| `list_private_assets(group_id?, asset_type?, offset?, library?)` | Browse Active assets, 3 per page with thumbnails. `library` is `"people"` (default) or `"characters"`. |

For people, the liveness step is the one thing an agent cannot do — always relay
the H5 link and wait. Renaming/deleting people, characters or assets is **not**
available via MCP: direct the user to **Sources → Private people** or
**Sources → Private characters** in the Studio UI (click a
group's name to rename it; trash icon "Delete group" removes it and all its
assets; per-asset pencil/trash icons rename/delete one asset).

Quota errors (403/409) mean the account has no quota for people or for characters
(admin-set), or all its slots are used.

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

### Credits before you start — `estimate_video`

`estimate_video` says what a `generate_video` or `finalize_draft_video` call would cost: the figure ProjectReverie shows before the user starts it. It starts nothing and spends nothing. Call it with what you will pass to the job, and tell the user the credits first.

| Parameter | Type | Default | Notes | Required |
|-----------|------|---------|-------|----------|
| `model` | string | `"2.0 Mini"` | As in `generate_video`. Pass it explicitly, the same one the job will get | No |
| `duration` | int | `5` | Seconds. `-1` (Smart duration) is priced at the model's longest clip | No |
| `resolution` | string | the model's default | As in `generate_video`. With `draft_task_id`: `"1080p"` (default) or `"4K"` | No |
| `generate_audio` | bool | `false` | `true` when the clip will have audio. There is no `audio_sync` here: a job with `audio_sync=true` is `generate_audio=true` | No |
| `draft` | bool | `false` | Draft mode, always priced at 480p | No |
| `reference_video_urls` | list[str] | `null` | The clips the job will take. Their length adds to the cost, and the server measures them | No |
| `draft_task_id` | string | `null` | Prices finalizing this finished draft instead. The draft decides everything but `resolution` | No |

Returns `credits`, or an `error`: `invalid_params` with a `reason` for an unknown model, and `status_code` 404 when `draft_task_id` isn't a finished draft of the user's. The rules for the figure are in *Credits before a job starts* below.

```
estimate_video(model="2.6", resolution="1080p", duration=8, generate_audio=True)   # → credits: {C}
estimate_video(draft_task_id="{draft task_id}", resolution="4K")   # before finalize_draft_video(task_id=…, resolution="4K")
```

---

## Newer models: Seedream `"5.5"`, Seedance `"2.6"`, `"2.6 Flash"` and `"2.5 Flash"`

These models take the same tools and parameters as the models above. This section lists only what is different about them. Some notes elsewhere in this file say a feature is "`5.0-Pro` / `5.0-Flash` only" or "`"2.5"` only", or that 4K video is "`2.0 Pro` only". Those notes were written before these models. The tables below say which of those features each newer model has, and they are the ones to follow: `task_type`, audio-only references and `"mov"` output work on `"2.6"`, `"2.6 Flash"`, `"2.5"` and `"2.5 Flash"`; 4K works on `"2.6"` and `"2.5"` as well as `2.0 Pro`; Draft is the one feature that is still `"2.5"` only. `list_models` is the live source for every flag and price.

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

### Seedance `"2.6"`, `"2.6 Flash"` and `"2.5 Flash"` — `generate_video`

`"2.6"` is the newest Seedance. It follows the 2.5-series rules (clips up to 30 s, `task_type`, audio-only references, `"mov"` output) and differs from `"2.5"` in two ways: it has **no 480p** and **no Draft**. `"2.6 Flash"` is the cheaper 2.6: it has 480p, but no 4K, no Draft and lower reference caps. `"2.5 Flash"` is the cheaper member of the 2.5 series. The table has `"2.5"` for comparison. Rows marked **differs** are where a model departs from `"2.5"`.

| | `"2.6"` | `"2.6 Flash"` | `"2.5"` | `"2.5 Flash"` |
|---|---|---|---|---|
| Model id | `dreamina-seedance-2-6-261215` | `dreamina-seedance-2-6-flash-261215` | `dreamina-seedance-2-5-260628` | `dreamina-seedance-2-5-flash-261115` |
| `resolution` | **differs:** 720p / 1080p / 4K. **No 480p**: `resolution="480p"` is refused | **differs:** 480p / 720p / 1080p. **No 4K**: `resolution="4K"` is refused | 480p / 720p / 1080p / 4K | **differs:** 480p / 720p only |
| `resolution` left out | **differs:** 720p | 480p. Pass `"720p"` yourself: that is where the Studio picker starts | 480p | 480p |
| 4K | Yes. One 4K job at a time per model: while one renders, a second is refused with a "try again" error (429). Wait a few minutes, or offer 1080p | **differs:** no 4K | same | **differs:** no 4K |
| 1080p and 4K encoding | 10-bit H.265/HEVC (720p is 8-bit). Some playback environments can't play it; VLC, mpv and QuickTime Player can. Say so when the user picks 1080p or 4K | same at 1080p (480p and 720p are 8-bit) | same (480p and 720p are 8-bit) | n/a |
| References (`reference_image_urls` / `reference_video_urls` / `reference_audio_urls`) | 30 images + 10 videos + 10 audio | **differs:** 10 images + 5 videos + 5 audio | 30 images + 10 videos + 10 audio | **differs:** 10 images + 5 videos + 5 audio |
| `draft` + `finalize_draft_video` | **differs:** no. `draft=true` is refused. For a Draft preview, use `"2.5"` | **differs:** no. `draft=true` is refused; check the preview at 480p instead | Yes (480p preview → 1080p final by default, or 4K) | **differs:** no. `draft=true` is refused; check the preview at 480p instead |
| List price (USD per 1M tokens; with a video input in brackets) | **differs:** 720p 11.70 (7.00); 1080p 12.80 (7.70); 4K 5.20 (3.20) | **differs:** 480p 5.20 (3.20); 720p 4.70 (2.80); 1080p 4.20 (2.50). The only one with its own 480p rate | 480p / 720p 10.70 (6.40); 1080p 11.70 (7.00); 4K 4.70 (2.90) | **differs:** 480p / 720p 7.0 (4.3) |
| `duration` | 4–30 s; `-1` = Smart duration | same | same | same |
| `aspect_ratio="adaptive"` (Smart ratio) | Yes | same | same | same |
| `first_frame_url` / `last_frame_url` | Yes / Yes | same | same | same |
| `generate_audio` | Yes. Pass `true` by default, as with every audio-capable model | same | same | same |
| Audio-only references | Yes | same | same | same |
| `task_type` | All five intents, with the locks in the `task_type` table | same | same | same |
| `output_format` | `"mp4"` / `"mov"` | same | same | same |
| `seed`, `watermark`, `return_last_frame` | Yes | same | same | same |
| `frames`, `camera_fixed`, `service_tier="flex"` | Rejected | same | same | same |

Any note in this file that says `task_type`, audio-only references or `"mov"` output is "`"2.5"` only" covers `"2.6"`, `"2.6 Flash"` and `"2.5 Flash"` too. Video and audio reference URLs follow the same hosting rule on all four models: account-hosted or `asset://`. A digital character (`asset://asset-…` in `reference_image_urls`) works on all four.

**Which one to pick**

| The user wants… | Pick |
|---|---|
| The full 2.6 model: 4K, or more than 10 / 5 / 5 references | `"2.6"` |
| The lowest cost of these four at 480p, 720p or 1080p, with 10 / 5 / 5 references or fewer | `"2.6 Flash"` |
| A Draft preview before the full render, or 480p with more than 10 / 5 / 5 references | `"2.5"` |
| 2.5 Flash by name. `"2.6 Flash"` costs less at both of its resolutions and takes the same references | `"2.5 Flash"` |

- **Suggest 720p unless the user asks for more.** On `"2.6"` it is also what you get when `resolution` is left out.
- **Ask before choosing 1080p or 4K. They cost more.** Cost follows pixels × seconds, so at the same length a 1080p clip costs about 2.5× the 720p one and a 4K clip about 4×. The 4K rate per token is lower, but a 4K clip has 9× the pixels of a 720p one. At list price a 5 s `"2.6"` clip with no video input is about $1.27 at 720p, $3.14 at 1080p and $5.10 at 4K. The same clip on `"2.6 Flash"` is about $0.25 at 480p, $0.51 at 720p and $1.03 at 1080p. Tell the user the difference and let them choose.
- **Length costs too.** A 30 s clip costs about six times a 5 s one. Confirm long clips the same way.
- The user pays in credits. The prices above are list prices in USD; `list_models` has the live rates and `usdPerCredit` to convert them.
- `"2.0 Mini"` is still the tool's default model. Reach for `"2.6"`, `"2.6 Flash"`, `"2.5"` or `"2.5 Flash"` when the user names one of them, or needs what only they have: clips longer than 15 s, video edit / extend, or audio-only references.

```
generate_video(prompt="...", model="2.6", resolution="720p", duration=8, generate_audio=True)
generate_video(prompt="Extend the video: the drone keeps rising over the city at dusk", model="2.6", task_type="extend", reference_video_urls=["{account-hosted mp4}"], generate_audio=True)
generate_video(prompt="...", model="2.6 Flash", resolution="720p", duration=8, generate_audio=True)
generate_video(prompt="...", model="2.5", draft=True)   # 480p preview; promote it with finalize_draft_video
generate_video(prompt="...", model="2.5 Flash", resolution="720p", duration=12, generate_audio=True)
```

For prompt writing on these four models, see `prompts-guide/seedance-2.5-prompt-guide.md` and `prompts-guide/seedance-2.5-2.6-tutorial.md` (load them only when the user asks for prompt help).

---

## Avatar Generator (`get_avatar_options` → `estimate_avatar_job` → `create_avatar_job`)

The Avatar Generator turns subtitles (SRT text) into one talking-avatar video clip per subtitle segment, all with the same avatar. It runs as a **job**: the server splits the subtitles into clips, generates them `parallelism` at a time, charges each clip as it is generated, and files the finished clips into a project.

**Use it when** the user has a script or subtitles for one avatar to speak, e.g. "a talking avatar reading this script" or "turn this SRT into avatar clips". **Don't** call `generate_video` once per line for this, and don't build a flow for it: the job does the segmentation, keeps the same avatar and voice in every clip, and lets the user redo single clips. For one talking clip with no subtitles, `generate_video` is still the right tool.

Eleven tools, all on the main `reverie` connection:

| Tool | What it does | Spends credits |
|---|---|---|
| `get_avatar_options` | Lists the models, resolutions, voices and limits a job can use | No |
| `estimate_avatar_job` | Prices a job and shows how the subtitles split into clips | No |
| `create_avatar_job` | Starts the job | **Yes** |
| `list_avatar_jobs` | Lists the user's jobs, newest first | No |
| `get_avatar_job` | One job: status, clip counts, credits spent, zip | No |
| `list_avatar_clips` | A job's clips in subtitle order, with each finished clip's video URL | No |
| `estimate_avatar_regenerate` | Prices regenerating clips | No |
| `regenerate_avatar_clips` | Generates clips again, or retries failed ones | **Yes** |
| `lock_avatar_clips` | Locks finished clips so a regenerate skips them, or unlocks them | No |
| `cancel_avatar_job` | Stops a job; its queued clips are cancelled and never charged | No |
| `get_avatar_job_zip` | One zip of the job's finished clips | No |

### Order of calls

```
1. get_avatar_options()                 → models, resolutions, voices, limits
2. Pick the avatar with the user        → an asset:// image (see "The avatar" below)
3. estimate_avatar_job(srt, model, resolution[, voice_id])
                                        → clip_count, credits, needs_confirmation
4. Show the user the clip count and the credits. Create only once they agree.
5. create_avatar_job(srt, model, resolution, avatar_uri,
                     expected_credits=<credits from step 3>,
                     client_request_id=<a new UUID>, ...)
                                        → the job, status "running", job_url
6. get_avatar_job(job_id) every 15-30 s while status is "running"
7. list_avatar_clips(job_id)            → each finished clip's asset_url
   get_avatar_job_zip(job_id)           → one zip of the finished clips
```

After the job: `lock_avatar_clips` the takes the user likes, `estimate_avatar_regenerate` + `regenerate_avatar_clips` to redo the rest, `cancel_avatar_job` to stop a job that is still running.

### Money rules

1. **Always show `estimate_avatar_job`'s credits first.** Run it before every `create_avatar_job` and show the user the clip count and the credits. The server does the segmentation (short cues are merged, long ones are split to fit the model's clip length), so the clip count can differ from the number of subtitle cues. Create only once the user agrees.
2. **`expected_credits` is the estimate's figure.** Pass the `credits` that `estimate_avatar_job` returned, never a number of your own. If the price has moved since, the job is refused with 409 `estimate_changed` and the new figure: show the user the new figure, then call again with it.
3. **`confirmed_large=true` only after the user agrees.** An estimate with `needs_confirmation: true` (at or above `confirm_threshold_credits` from `get_avatar_options`) is a large job. Ask the user about that figure, then create with `confirmed_large=true`. Without it the job is refused with 409 `confirm_required`. Never pass it to get past the refusal on your own.
4. **A new `client_request_id` for each job.** Use a new unique id (a UUID) for each job you mean to start. Send the same id again only to retry the same call, e.g. after a timeout. A repeat returns the job the first call made and never starts or charges a second one, so a reused id does **not** create a job from new arguments.
5. **`replayed: true` means no new job was made.** The result is the job an earlier call with that `client_request_id` created. Don't tell the user a second job started, and don't expect new arguments to have applied.
6. **Each clip is charged as it is generated**, not the whole job up front. `cancel_avatar_job` stops the clips that have not started, and those are never charged. Clips already running finish and are charged.
7. **A refused call creates nothing and charges nothing.** Both estimate tools spend nothing. A voice does not change the price.
8. **Regenerating has the same rules and no retry key.** See `regenerate_avatar_clips` below before repeating one of its calls.

### The avatar and the voice

The avatar is an `asset://` image, passed as `avatar_uri`. Three sources:

- a preset digital character: `list_digital_characters`;
- one of the user's verified people: `list_private_assets`;
- one of the user's private characters: `list_private_assets(library="characters")`.

Show the candidates and let the user pick, as for any human subject in video (see *Human subjects in video* above).

The voice is optional (`voice_id`):

- a library voice: a `voices[].id` from `get_avatar_options`. Each voice has `name`, `description`, `gender`, `age_band`, `tone`, `language`, `sample_url` and `duration_ms`;
- a voice of one of the user's own characters: a `private_voices[].id`. It is an `asset://` voice id and works **only** with the avatars listed in its `avatar_uris`;
- left out: Auto, the model picks a voice.

A voice needs a model whose `max_reference_audios` is above 0. A model with 0 can't take one.

### `get_avatar_options`

No arguments. Returns:

| Field | Meaning |
|---|---|
| `models[]` | `name`, `label`, `resolutions`, `max_reference_audios` (0 = the model can't take a voice) |
| `default_model`, `default_resolution` | What to suggest when the user has no preference |
| `max_parallelism` | The plan's limit on clips generated at once |
| `confirm_threshold_credits` | A job or a regenerate estimated at or above it needs `confirmed_large=true` |
| `voices[]` | Library voices (fields above) |
| `private_voices[]` | Voices of the user's own characters (`id`, `avatar_uris`) |

Take `model` and `resolution` from this result. Don't assume the `generate_video` model list applies.

### `estimate_avatar_job`

| Parameter | Type | Notes | Required |
|-----------|------|-------|----------|
| `srt` | string | The raw SRT text. | **Yes** |
| `model` | string | A `models[].name` from `get_avatar_options`, e.g. `"2.0 Pro-Fast"`. | **Yes** |
| `resolution` | string | One of that model's `resolutions`, e.g. `"720p"`. | **Yes** |
| `voice_id` | string | Optional voice to check against the model. It does not change the price. | No |

Returns `clips` (each with `position`, `start_ms`, `end_ms`, `text`, `duration_s`, `credits`, `cue_indices`), `clip_count`, `credits` (the total: this is `expected_credits`), `needs_confirmation` and `warnings` (e.g. empty cues dropped).

On failure it returns `status_code` and `error`: 422 with `errors[{line, message}]` for subtitles that can't be read, or a `detail` saying the model, resolution or voice isn't available.

### `create_avatar_job`

Returns at once with the job `running`. Poll `get_avatar_job`.

| Parameter | Type | Default | Notes | Required |
|-----------|------|---------|-------|----------|
| `srt` | string | — | The raw SRT text, the same text that was estimated. | **Yes** |
| `model` | string | — | A `models[].name` from `get_avatar_options`. | **Yes** |
| `resolution` | string | — | One of that model's `resolutions`. | **Yes** |
| `avatar_uri` | string | — | The avatar's `asset://` image. | **Yes** |
| `expected_credits` | int | — | The `credits` that `estimate_avatar_job` returned (money rule 2). | **Yes** |
| `client_request_id` | string | — | A new UUID for each job; the same one only for a retry (money rule 4). | **Yes** |
| `voice_id` | string | Auto | A `voices[].id`, or a `private_voices[].id` (only with an avatar in its `avatar_uris`). Needs a model with `max_reference_audios` above 0. | No |
| `generate_audio` | bool | `true` | `false` makes silent clips in which the avatar still mouths the line. It can't be combined with a voice. This is a parameter of the job, not the `generate_audio` tool. | No |
| `ratio` | string | `"adaptive"` | `"adaptive"` (follows the avatar image), `"9:16"`, `"16:9"`, `"1:1"`, `"3:4"` or `"4:3"`. | No |
| `shot` | string | `"close_up"` | `"close_up"` or `"medium_close_up"` (from the chest up). | No |
| `camera` | string | `"auto"` | `"auto"` or `"fixed"` (a still camera in every clip). | No |
| `style_instruction` | string | — | Visual direction added to every clip, e.g. lighting or background. 200 characters at most. | No |
| `project_name` | string | `"General"` | Project to file the clips into (case-insensitive, from `list_projects`). | No |
| `parallelism` | int | `1` | Clips generated at once, at most `max_parallelism` from `get_avatar_options`. | No |
| `confirmed_large` | bool | — | `true` only after the user has agreed to an estimate with `needs_confirmation: true` (money rule 3). | No |

Returns the job: `id`, `status`, `clip_count`, `estimated_credits`, `credits_spent`, `counts`, `avatar`, `voice`, the settings above, `zip_status`, `job_url` (its page in ProjectReverie) and `replayed`.

Failures come back as `status_code` and `error` (`detail`, and for the coded ones `code` and `credits`):

| Status | `code` | What to do |
|---|---|---|
| 409 | `estimate_changed` | The price moved. Show the user the new `credits`, then call again with it. |
| 409 | `confirm_required` | A large job. Ask the user, then call again with `confirmed_large=true`. |
| 402 | `insufficient_credits` | Not enough credits (`available_credits` says how many there are). Tell the user. |
| 403 | — | The account may not generate, e.g. it is suspended. `detail` says why. Don't retry. |
| 422 | — | Subtitles, a model, a voice, an avatar or a parallelism that can't be used. Fix the argument. |

### `list_avatar_jobs`

| Parameter | Type | Default | Notes |
|-----------|------|---------|-------|
| `limit` | int | 10 | Jobs per page, 1–100. |
| `offset` | int | 0 | Jobs to skip, for the next page. |

Returns `items` (`id`, `status`, `avatar_name`, `voice_name`, `model`, `resolution`, `clip_count`, `counts` by clip status, `created_at`), `total`, `offset` and `limit`.

### `get_avatar_job`

`get_avatar_job(job_id)`: `job_id` is the job's `id`, from `create_avatar_job` or `list_avatar_jobs`. Poll it every 15–30 seconds while `status` is `"running"`. A clip takes a minute or more, and a job runs `parallelism` clips at a time.

Returns `id`, `status`, `counts` (`queued`, `running`, `done`, `failed`, `cancelled`, `locked`), `clip_count`, `estimated_credits`, `credits_spent` (the credits charged so far), `avatar`, `voice`, the job's settings, `zip_status`, `zip_url` (when the zip is ready) and `job_url`. A job that isn't the user's, or doesn't exist, comes back as 404 (`status_code`).

| Job `status` | Meaning |
|---|---|
| `running` | Clips are still queued or generating. Keep polling. |
| `done` | Every clip finished. |
| `partial` | Some clips finished; others failed or were cancelled. |
| `failed` / `cancelled` | No clip finished. |

| `zip_status` | Meaning |
|---|---|
| `none` | No zip has been built. |
| `building` | A build is running. |
| `ready` | `zip_url` is set. |
| `stale` | Clips changed since the zip was built. |
| `failed` | The build failed. |

### `list_avatar_clips`

| Parameter | Type | Default | Notes |
|-----------|------|---------|-------|
| `job_id` | string | — | The job's `id`. Required. |
| `limit` | int | 50 | Clips per page, 1–200. |
| `offset` | int | 0 | Clips to skip, for the next page. |

Returns `items`, `total`, `offset` and `limit`, in subtitle order. Each clip has `id`, `position`, `text`, `duration_s`, `status` (`queued` / `running` / `done` / `failed` / `cancelled`), `locked`, `generation_count`, `visual_id`, `asset_url` (the video, once done), `poster_url`, `error_code` and `error_message` (when failed), `estimated_credits` and `credits_charged` (summed over every take).

A finished clip is also a visual in the job's project, so `list_visuals` finds it too.

### `estimate_avatar_regenerate`

| Parameter | Type | Notes | Required |
|-----------|------|-------|----------|
| `job_id` | string | The job's `id`. | **Yes** |
| `clip_ids` | string[] | Clip ids from `list_avatar_clips`. Left out: prices every clip of the job. | No |

Returns `new` (the clips that would run again: done, failed or cancelled ones that aren't locked), `skipped_locked`, `skipped_busy` (queued or running clips, left alone) and `credits` (this is `expected_credits` for `regenerate_avatar_clips`).

Failures: 422 `model_unavailable` when the job's model has been switched off since the job was created (its clips can't be generated again: start a new job), 404 for a job or clip that isn't the user's.

### `regenerate_avatar_clips`

Generates clips again, or retries failed ones. Run `estimate_avatar_regenerate` with the same `clip_ids` first and show the user the credits.

| Parameter | Type | Notes | Required |
|-----------|------|-------|----------|
| `job_id` | string | The job's `id`. | **Yes** |
| `expected_credits` | int | The `credits` that `estimate_avatar_regenerate` returned for the same `clip_ids`. A different price is refused with 409 `estimate_changed` and the new figure. | **Yes** |
| `clip_ids` | string[] | Clip ids from `list_avatar_clips`. Left out: regenerates **every** clip that isn't locked or busy. | No |
| `confirmed_large` | bool | `true` only after the user has agreed to an estimate at or above `confirm_threshold_credits`. | No |

- A new take replaces the clip's video (the old one stays in the project) and is charged **on top of** the earlier takes.
- Locked clips are never regenerated, and queued or running clips are left alone. Both are reported as skipped, not as an error.
- A finished or cancelled job starts running again, so poll `get_avatar_job` as after a create.
- **There is no `client_request_id` here.** Repeating the call while the clips are still queued or running queues nothing (`new: 0`). Once they have finished, the same call generates and charges them again. Before repeating a call that may have gone through, check `list_avatar_clips`.

Returns what was queued: `new`, `skipped_locked`, `skipped_busy` and `credits`. `new: 0` means nothing ran and nothing is charged.

Failures: 409 `estimate_changed` / `confirm_required` (with `credits`), 402 `insufficient_credits` (with `credits` and `available_credits`), 422 `model_unavailable` (the job's model has been switched off: start a new job instead), 403 when the account may not generate, 404 for a job or clip that isn't the user's.

### `lock_avatar_clips`

Lock the takes the user is happy with before regenerating the rest. Only a finished (`done`) clip can be locked. Unlocking always works.

| Parameter | Type | Notes | Required |
|-----------|------|-------|----------|
| `job_id` | string | The job's `id`. | **Yes** |
| `locked` | bool | `true` to lock, `false` to unlock. | **Yes** |
| `clip_ids` | string[] | Clip ids from `list_avatar_clips`. Left out: every clip. With `locked=true` that locks all the finished ones. | No |

Returns `changed`: how many clips changed state. Named clips that aren't finished are skipped, not an error. 404 (`status_code`) for a job or clip that isn't the user's.

### `cancel_avatar_job`

`cancel_avatar_job(job_id)` stops a job. Its queued clips are cancelled and never charged. Clips already running finish and are charged, because the provider already has them. A job that isn't running is returned unchanged. Cancelled clips can be run later with `regenerate_avatar_clips`.

Returns the job, as `get_avatar_job` does. `status` stays `"running"` until the clips in flight finish, then becomes `"partial"` (some clips finished, some were cancelled), `"cancelled"` (none finished) or `"done"` (nothing was left to cancel).

### `get_avatar_job_zip`

`get_avatar_job_zip(job_id)` gets one zip of the job's finished clips, and builds it if needed.

- A zip that is ready comes back at once: `zip_status: "ready"` and `zip_url` (the download link).
- Otherwise the call starts the build (`zip_status: "building"`), also for a zip made before clips were regenerated. Then poll `get_avatar_job` every 10–20 seconds until its `zip_status` is `"ready"` (`zip_url` is set) or `"failed"`.
- Calling it again after `"failed"` starts the build over. Retry once, then tell the user. Don't loop.
- For a single clip, use its `asset_url` from `list_avatar_clips` instead.

Failures: 409 `not_done` when no clip has finished yet, 404 for a job that isn't the user's, 503 when the build couldn't be started.

### Example

```
get_avatar_options()
# → models[] (name, resolutions, max_reference_audios), max_parallelism,
#   confirm_threshold_credits, voices[], private_voices[]

estimate_avatar_job(srt="{the SRT text}", model="2.0 Pro-Fast", resolution="720p")
# → clip_count: {N}, credits: {C}, needs_confirmation: false
# Tell the user: "{N} clips, {C} credits. Go ahead?"  Wait for the answer.

create_avatar_job(srt="{the same SRT text}", model="2.0 Pro-Fast", resolution="720p",
                  avatar_uri="asset://asset-…", expected_credits={C},
                  client_request_id="{a new UUID}", project_name="Launch video")
# → {id: "{job_id}", status: "running", replayed: false, job_url: "…"}

get_avatar_job(job_id="{job_id}")        # every 15-30 s until status is no longer "running"
list_avatar_clips(job_id="{job_id}")     # asset_url per finished clip
get_avatar_job_zip(job_id="{job_id}")    # one zip; poll get_avatar_job for zip_status "ready"
```

`"2.0 Pro-Fast"` and `"720p"` are only examples: take the model and the resolution from `get_avatar_options`, and the clip count and the credits from the estimate.

---

## Enhance (`add_enhance_images` → `start_enhance_items` → `get_enhance_item`)

Enhance upscales a photo to 2K and sharpens it while keeping it the same picture. The prompt is fixed on the server, so there is nothing to write. Each result is also saved as a visual in the `"Enhance"` project.

**Use it when** the user wants the same photo, only bigger or sharper: "upscale this", "make this photo sharper", "higher resolution, don't change anything". **Don't** send that to `edit_image` with a prompt of your own: an edit follows its prompt and can change the picture. To change an image, `edit_image` is still the right tool.

Seven tools, all on the main `reverie` connection:

| Tool | What it does | Spends credits |
|---|---|---|
| `add_enhance_images` | Adds photos and returns what enhancing them will cost | No |
| `start_enhance_items` | Enhances added photos, retries failed ones, or enhances finished ones again | **Yes** |
| `list_enhance_items` | Lists the user's Enhance items, newest first | No |
| `get_enhance_item` | One item: its status and, once done, the enhanced image | No |
| `cancel_enhance_item` | Cancels an item that has not been sent to the model yet | No |
| `dismiss_enhance_item` | Puts a failed item away for good, so it leaves the user's list | No |
| `get_enhance_zip` | One zip of finished items as a download link | No |

### Order of calls

```
1. Bring the photo into the account:
     local file  → create_media_upload → PUT the bytes → finalize_media_upload → asset_url
     web image   → import_image_url(url) → url
2. add_enhance_images(image_urls=[...])  → items (status "pending"), rejected,
                                           credits_per_image, credits
3. Show the user `credits`. Start only once they agree.
4. start_enhance_items(item_ids=[...])   → the items, status "processing"
5. get_enhance_item(item_id) every 10-15 s while status is "processing"
6. One image: its enhanced_url.  Several: get_enhance_zip(item_ids=[...]) → zip_url
```

After that: `start_enhance_items` again retries a `"failed"` item, `dismiss_enhance_item` clears one the user no longer wants, `cancel_enhance_item` stops one that has not reached the model, and `list_enhance_items` finds items from an earlier session.

### Money rules

1. **Adding is free and tells you the price.** `add_enhance_images` spends nothing. It returns `credits_per_image` (what each image costs when it finishes) and `credits` (the total for the items it accepted). Show the user `credits` before `start_enhance_items`, and never quote a figure of your own. On a bring-your-own-key account `credits_per_image` is 0.
2. **Each image is charged when it finishes**, `credits_per_image` each, not when the batch starts.
3. **A failed item costs nothing. Neither does one cancelled before its turn.**
4. **An item the model is already working on can't be stopped.** `cancel_enhance_item` returns it still `"processing"`, and if it then finishes `"done"` it is charged like any other. Read the returned `status`, and only tell the user an item was cancelled, and nothing spent, when it says `"cancelled"`.
5. **Starting an item twice never charges twice.** In `item_ids`, only `"pending"` and `"failed"` items are started. A `"processing"`, `"done"`, `"cancelled"` or `"dismissed"` item comes back unchanged.
6. **`redo_item_ids` does charge again.** It enhances a `"done"` item again, for `credits_per_image` again when it finishes. Only pass an id the user asked to redo, after they have seen that cost.
7. **The balance has to cover every item the call would start, or nothing starts.** `start_enhance_items` returns 402 with the `credits` needed and `available_credits`, and the items stay as they were. Pass fewer items, or ask the user to top up.

### What a photo needs

- **Format and size:** PNG, JPG or WebP, 10 MB at most, long edge of 512 px or more. Anything else is refused, per URL, in `rejected`.
- **Where it comes from:** an account-hosted URL (the `asset_url` from `finalize_media_upload`, or the `url` from `import_image_url`) is used as it is. Any other public http(s) URL is imported into the account first. No file bytes pass through a tool.
- **It holds a reference slot until it is enhanced.** An upload or import counts as one of the user's unused references until its item has been enhanced, and that budget is small on a small plan (see `get_generation_capacity`). Add and start a few images at a time, rather than uploading a large batch first.
- **Don't delete an upload before its item is done.**

### `add_enhance_images`

| Parameter | Type | Notes | Required |
|-----------|------|-------|----------|
| `image_urls` | string[] | 1–20 image URLs per call (see *What a photo needs*) | Yes |
| `filenames` | string[] | Display names, one per URL in the same order. Used in the Enhance page and for the file's name in the zip | No |

Returns:

| Field | Meaning |
|---|---|
| `items[]` | One per accepted URL, `status` `"pending"`: `id`, `filename`, `source_url`, `source_width`, `source_height` |
| `rejected[]` | The URLs that were refused: `image_url`, `error`, `reason`. Errors include `unsupported_media`, `image_too_small`, `file_too_large`, `unreachable_url` and `invalid_params`; `budget_exceeded` also carries `manage_url`, `held` and `limit` |
| `credits_per_image` | Charged for each image that finishes; 0 on a bring-your-own-key account. Present when at least one URL was accepted |
| `credits` | The total for all of `items`. Present when at least one URL was accepted |

A call can accept some URLs and refuse others: check both lists. `budget_exceeded` means the user's references are full: show them the `manage_url`, where they choose what to delete, and don't delete an upload on your own. A bad argument (not 1–20 URLs, or `filenames` that doesn't have one name per URL) returns `{"error": "invalid_params", "reason"}` and adds nothing.

### `start_enhance_items`

| Parameter | Type | Notes | Required |
|-----------|------|-------|----------|
| `item_ids` | string[] | Item `id`s from `add_enhance_images` or `list_enhance_items`. `"pending"` and `"failed"` items are started; `"processing"`, `"done"`, `"cancelled"` and `"dismissed"` ones come back unchanged, so a finished item passed here is never charged twice | No |
| `redo_item_ids` | string[] | `"done"` items to enhance again (the page's "Re-enhance"). Each is charged `credits_per_image` again when it finishes. An id here need not be repeated in `item_ids` | No |

The call returns at once with the items `"processing"`. They run one after another, about 15–30 seconds each.

A redo replaces the item's `enhanced_url` with the new result; the earlier one stays in the `"Enhance"` project as a visual. If the new pass fails or is cancelled, the item ends `"failed"` or `"cancelled"` with no `enhanced_url`, and nothing more is charged.

A `"cancelled"` or `"dismissed"` item can't be restarted through either argument: add its image again.

Returns `items`, as `get_enhance_item` returns them. Ids that are not the user's are left out. Failures (`status_code` and `error`): 402 when the balance doesn't cover every item this call would start (`error` has `code` `"insufficient_credits"`, `credits` and `available_credits`; nothing starts), 404 when none of the ids is one of the user's items.

### `list_enhance_items`

| Parameter | Type | Default | Notes |
|-----------|------|---------|-------|
| `status` | string | all | `"pending"`, `"processing"`, `"done"`, `"failed"` or `"cancelled"`. Any other value returns `invalid_params` |
| `limit` | int | 100 | Items per page, 1–200 |
| `offset` | int | 0 | Items to skip, for the next page |

Returns `items` (as `get_enhance_item` returns them), newest first, `total` and `next_offset` (null on the last page). Items put away with `dismiss_enhance_item` are left out.

### `get_enhance_item`

`get_enhance_item(item_id)` checks one item (`item_id` is the item's `id`). Poll it every 10–15 seconds while `status` is `"processing"`. Items started together run one after another, so the last of a batch waits for the ones before it.

| Field | Meaning |
|---|---|
| `id`, `filename`, `created_at` | The item |
| `status` | `"pending"` (added, not started), `"processing"`, `"done"`, `"failed"`, `"cancelled"`, `"dismissed"` (failed, then put away) |
| `source_url`, `source_width`, `source_height` | The photo that was added |
| `enhanced_url` | The 2K image, when done |
| `output_width`, `output_height` | The enhanced image's size |
| `error_code`, `error_message` | Set when it failed. Retry with `start_enhance_items` |

An item still `"processing"` 30 minutes after its turn should have come (the server was restarted, say) will not finish: cancel it with `cancel_enhance_item` and add the image again.

404 (`status_code`) for an item that isn't the user's.

### `cancel_enhance_item`

`cancel_enhance_item(item_id)` cancels one item that has not been sent to the model yet (`item_id` is the item's `id`). What comes back depends on where the item was:

| The item was | After the call | Charged |
|---|---|---|
| `"pending"`, or `"processing"` and still waiting its turn in its batch | `"cancelled"` | Never |
| `"processing"`, the model already working on it | Still `"processing"`: it can't be stopped | Yes, when it finishes `"done"` |
| `"processing"`, its model call began over 30 minutes ago | `"cancelled"` (it lost its task and would never finish) | Never |
| `"done"`, `"failed"` or `"dismissed"` | Unchanged | — |

Returns the item as `get_enhance_item` returns it, after the cancel. Read its `status` before telling the user anything (money rule 4). A cancelled item can't be restarted: add the image again. 404 (`status_code`) for an item that isn't the user's.

### `dismiss_enhance_item`

`dismiss_enhance_item(item_id)` puts one failed item away (`item_id` is the item's `id`), like "Dismiss" on a failed image of the Enhance page. The item leaves `list_enhance_items` and the page for good. It spends nothing.

- **Only a `"failed"` item can be dismissed.** Any other answers 409 (`status_code`) and nothing changes.
- **It can't be retried afterwards.** If the user may still want the image, retry it with `start_enhance_items` instead. Dismiss only when the user wants it gone.

Returns the item as `get_enhance_item` returns it, now `"dismissed"` (also when it already was). 404 (`status_code`) for an item that isn't the user's.

### `get_enhance_zip`

| Parameter | Type | Notes | Required |
|-----------|------|-------|----------|
| `item_ids` | string[] | 1–50 item `id`s. Only `"done"` items go into the zip; the others are left out | Yes |

Returns `zip_url` (the download link), `count` (images in the zip) and `missing` (filenames of done items whose image couldn't be fetched). The zip is built during the call, which can take a minute for many items. For a single image, use its `enhanced_url` from `get_enhance_item` instead.

Failures (`status_code` and `error`): 404 when none of the ids is a finished item of the user's, 422 for no ids or more than 50, 502 `fetch_failed` when no image could be fetched, 503 `storage_unavailable` when the zip couldn't be stored.

### Example

```
# A local photo: upload it first (see "Media inputs" under Utility Tools).
create_media_upload(content_type="image/jpeg", size_bytes={bytes}, filename="portrait.jpg")
# PUT the file to upload_url, then:
finalize_media_upload(upload_id="{upload_id}")
# → asset_url

add_enhance_images(image_urls=["{asset_url}"], filenames=["portrait.jpg"])
# → items: [{id: "{item_id}", status: "pending", source_width: …, source_height: …}],
#   rejected: [], credits_per_image: {P}, credits: {C}
# Tell the user: "Enhancing 1 photo costs {C} credits. Go ahead?"  Wait for the answer.

start_enhance_items(item_ids=["{item_id}"])
# → items: [{id: "{item_id}", status: "processing"}]

get_enhance_item(item_id="{item_id}")    # every 10-15 s until status is no longer "processing"
# → status: "done", enhanced_url: "…", output_width: …, output_height: …

get_enhance_zip(item_ids=["{id_1}", "{id_2}"])   # only when the user wants several in one file
```

`{P}` and `{C}` are placeholders: take the credits from `add_enhance_images`, never from this page.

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
| `reference_audio_urls` | string[] | — | Account-hosted wav/mp3 clips of a clear human voice. **Only the speaker's voice is cloned**: music, ambience and effects in a clip are not reused, so describe those in `prompt`. Each clip 2–30 s and at most 15 MB; at most 180 s in total. | No |
| `voices` | string[] | — | Preset voices, each `speaker://<SPEAKER_ID>` (see *Preset voices* below). `reference_audio_urls` and `voices` together count toward **at most 6** audio references. | No |
| `reference_video_url` | string | — | One account-hosted mp4/mov to dub or score, 4–360 s, at most 200 MB. Billed at the video rate. | No |
| `reference_image_url` | string | — | One account-hosted image that shows a character. It only picks a matching voice; it can't drive music or a soundtrack. **Can't be combined** with audio or video references. | No |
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

The live rates are in `list_models` → `audioModels[].pricesPerMinute`, and `usdPerCredit` converts them to credits. Pre-run estimates (`estimate_generation`) assume 1 minute of output for generation, and 2 tracks as long as the input for separation. Tell the user the real charge follows the actual length: a 1-minute clip split into voice + music bills about 2 minutes.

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

## Credits before a job starts (`estimate_generation`)

Three tools say what a job would cost before it starts. They start nothing and spend nothing. Show the user the credits first, and never quote a figure of your own.

| Before | Call |
|---|---|
| `generate_image`, `edit_image`, `generate_text`, `generate_audio`, `separate_audio_tracks` | `estimate_generation(tool=…)` |
| `create_variant` | `estimate_generation(tool="generate_image", …)`: it costs what `generate_image` would with the same settings. Pass the settings the variant will have, the inherited ones included |
| `generate_video`, `finalize_draft_video` | `estimate_video` (see *Video Generation* above) |
| `flow_run`, `flow_run_and_wait` | `flow_estimate_run` (see `flow-reference.md`) |

The Avatar Generator has its own `estimate_avatar_job` and `estimate_avatar_regenerate`, and `add_enhance_images` returns the credits of an Enhance.

### Rules

- **The balance has to cover the estimate, or the job doesn't start.** A refused job answers with `status_code` 402 and an `error` that holds `code` `"insufficient_credits"`, `credits` (what it needs) and `available_credits` (what the user has). Nothing is charged. Tell the user both and ask them to top up; don't retry. A job that has started is never stopped for credits.
- **What the finished job really used is what's billed**, so the charge can differ from the estimate.
- **Pass what you will pass to the tool.** Anything left out counts as that tool's own default.

### `estimate_generation` parameters

| Parameter | Type | For which `tool` | Notes |
|-----------|------|------------------|-------|
| `tool` | string | — | **Required.** The tool you are about to call: `"generate_image"`, `"edit_image"`, `"generate_text"`, `"generate_audio"` or `"separate_audio_tracks"` |
| `model` | string | all | As in that tool |
| `resolution` | string | `generate_image` | |
| `aspect_ratio` | string | `generate_image`; `edit_image` at `"3K"` / `"4K"` | |
| `batch_size` | int | `generate_image` | The figure is for the whole batch |
| `reference_image_count` | int | `generate_image` | How many reference images it will take, 0–9. Some models charge for them |
| `size` | string | `edit_image` | |
| `mode` | string | `edit_image` | `"edit"` or `"layers"`. `"layers"` is priced at a typical 6 output images; each one that comes back is billed |
| `has_reference_video` | bool | `generate_audio` | `true` when you will pass `reference_video_url` (a higher rate). Priced at 1 minute of output |
| `audio_url` | string | `separate_audio_tracks` | **Required for that tool:** the clip to split. The server measures it and prices 2 tracks of that length |

Returns `credits`, or an `error` with the reason. An argument that doesn't belong to the tool is refused with `invalid_params`, and so is a model or size the tool would refuse.

```
estimate_generation(tool="generate_image", model="4.5", resolution="2K", batch_size=4)   # → credits: {C}
# Tell the user: "4 images cost {C} credits. Go ahead?"  Then generate_image with the same settings.

estimate_generation(tool="edit_image", model="5.5", size="4K", aspect_ratio="16:9")
estimate_generation(tool="separate_audio_tracks", audio_url="{asset_url}")
```

`{C}` is a placeholder: take the credits from the tool, never from this page.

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
Returns the current user's available credits along with `plan_slug` and `plan_credits_per_month`. Credits are the sole currency that gates generation — USD wallet balance is not exposed. Check before batch operations. A job starts only when `credits` covers its full estimated cost (see *Credits before a job starts* above); one that has started is never stopped for credits.

### `list_credit_history`
Lists the user's credit history, newest first: each charge, top-up, coupon and grant. Read-only. Call it when the user asks what a charge was for, or where their credits went. They are the lines of History on ProjectReverie's Settings → Credits & Usage, taken from the user's 500 most recent wallet lines.

| Parameter | Type | Default | Notes | Required |
|-----------|------|---------|-------|----------|
| `kind` | string | `"all"` | `"all"`, `"spent"` (charges and expired credits) or `"added"` (top-ups, coupons, plan and admin credits). Anything else is refused with `invalid_kind` | No |
| `limit` | int | `50` | How many lines to return, 1 to 500 | No |

Returns `items`. Each has `id`, `type`, `description`, `credits` (negative when spent), `credits_after`, `reference_id` and `created_at`.

`credits_after` is the credits left after that line. It is `null` on older lines, where it wasn't recorded: tell the user it isn't known. Don't read it as 0, and don't work out a figure of your own.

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

## Flows (`flow_*` tools)

The `flow_*` tools build and run graphs on the user's Flows canvas. Their call mechanics are in `flow-reference.md`, not in this file: read it before any `flow_*` call. `SKILL.md` → *Flows — when to use the canvas* says when a flow is the better choice than a direct tool.

**A ready-made flow** (the user asks for a starter, a template, or the llao llao campaign): `flow_list_presets` → `flow_create_workspace_from_preset(preset_id, name=None)` → `flow_get_graph` → fill the inputs with `flow_update_node` → run. Don't rebuild a preset's graph by hand. The arguments, the results and the rules (who sees a preset, new ids on every copy, the blank llao llao campaign, reopening the latest campaign) are in *Start from a preset* in `flow-reference.md`.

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
- **Check your balance** with `get_credit_balance` before batch operations, and tell the user the credits first with `estimate_generation`, `estimate_video` or `flow_estimate_run`.
- **Use 4.5 or 5.0 for images** (up to 4K, up to 10 sequential images); reach for `5.0-Pro` for a single highest-fidelity hero shot (1K/2K only, `batch_size` fixed at 1), or `5.0-Lite` for faster generation or canvas-only `guidanceScale` / `jpeg`–`png` output tuning via the Flows `generatorNode` (not `generate_image` parameters).
- **Picking a video model**: default to `1.5 Pro` for audio + frame work; reach for `2.0 Pro` (or the cheaper `2.0 Pro-Fast`) when the user wants premium quality, 4K (2.0 Pro only), OR multiple style/character reference images (up to 9). Use `2.0 Mini` (up to 9 image refs, no audio) when cost matters more than premium quality. Default `audio_sync=true` unless the user asks for a silent clip — "make it say", "sings", and similar prompts imply audio is required.
- **Frame vs reference**: if the user wants the video to literally start (or end) on a specific image, use `first_frame_url` / `last_frame_url`. If they want the model to take stylistic/character cues from images without locking them as frames, use `reference_image_urls` (2.0 Pro, 2.0 Pro-Fast, 2.0 Mini only). Never combine both in the same call.
- **Video is async.** Always poll `check_generation_status` — do not assume instant results.
- **Audio is async too, and billed by actual length.** `generate_audio` / `separate_audio_tracks` return a `visual_id` to poll; the charge follows the output length, not the estimate.
- **Media inputs:** local file → `create_media_upload` / `finalize_media_upload`; web image → `import_image_url` (or rely on auto-clone). Never depend on hotlinked third-party CDNs for Visualfeed display.

---

> `list_credit_history` synced against backend ba15bfd (`app/mcp/server.py`; projectreverie-backend#198) on 2026-12-29.
>
> `estimate_video`, `estimate_generation`, `dismiss_enhance_item` and the 402 `insufficient_credits` answer (with `credits` and `available_credits`) synced against backend 74e05f5 (`app/mcp/server.py`, `app/api/v1/estimate.py`, `app/api/v1/enhance.py`, `app/services/credit_gate.py`; they land with projectreverie-backend#194) on 2026-12-24.
>
> Flow presets (`flow_list_presets`, `flow_create_workspace_from_preset`; the pointer in *Flows* above, the reference itself is in `flow-reference.md`) synced against backend 32e9cd6 (`app/mcp/flow/server.py`; the tools land with projectreverie-backend#193) on 2026-12-20.
>
> Enhance (the 6 `*_enhance_*` tools, their arguments, results, errors and money rules) synced against backend 32e9cd6 (`app/mcp/server.py`, "Enhance" section and the server's routing instructions; the tools land with projectreverie-backend#193) on 2026-12-20.
>
> Avatar Generator (the 11 `*_avatar_*` tools, their arguments, results, errors and money rules) synced against backend d435aa0 (`app/mcp/server.py`, "Avatar Generator" section and the server's routing instructions; the tools land with projectreverie-backend#193) on 2026-12-20.
>
> Seedream 5.5 at 3K / 4K (sizes, pixel caps, the $0.079 tier, the 2K limit and 29-layer count of a layer split) and `edit_image`'s `size` / `aspect_ratio` synced against backend 95db239 (`app/mcp/server.py`, `app/utils/model_registry.py`, `app/services/seededit_service.py`, `app/services/pricing_defaults.py`, `app/utils/pricing.py`; the feature landed in projectreverie-backend#184) on 2026-12-20.
>
> Seedance 2.6 Flash, and what `generate_audio` takes from reference audio and images, synced against backend 5f4109c (`app/utils/model_registry.py`, `app/mcp/server.py`, `app/services/pricing_defaults.py`, `app/utils/pricing.py`; projectreverie-backend#197 and #195) on 2026-12-29.
>
> Private assets synced against backend 5f4109c (`app/mcp/server.py`) on 2026-12-31. The `Failed` text also matches 3fcaa36 (projectreverie-backend#199).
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
