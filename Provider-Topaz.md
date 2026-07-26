# Topaz

**Modes:** image · video · **Models:** 2

**Vendor:** [Topaz Labs](https://docs.topazlabs.com) · **Official API docs:** [developer.topazlabs.com](https://developer.topazlabs.com)

Topaz Labs provides AI upscaling and restoration for images and video. SDK
3.19.0 consolidates the previous preset-specific image IDs into one configurable
image model and adds a matching video model.

## Models

| id | Name | Input type |
|---|---|---|
| `topaz-upscale-image` | Topaz Image Upscale | `i2i` |
| `topaz-upscale-video` | Topaz Video Upscale | `v2v` |

## CLI

```bash
# upscale and restore an image (Standard V2 engine by default)
gen-ai generate -m topaz-upscale-image -i ./portrait.jpg

# upscale and restore a video (Proteus engine by default)
gen-ai generate -m topaz-upscale-video --video ./clip.mp4
```

The task-shaped image command also routes to Topaz upscaling:

```bash
gen-ai upscale ./portrait.jpg
```

## MCP

```json
{ "name": "picsart_generate",
  "arguments": {
    "model": "topaz-upscale-image",
    "imageUrls": ["https://example.com/portrait.jpg"]
  } }
```

```json
{ "name": "picsart_generate",
  "arguments": {
    "model": "topaz-upscale-video",
    "videoUrl": "https://example.com/clip.mp4"
  } }
```

The task-shaped `picsart_enhance` tool also routes image enhancement to
Topaz:

```json
{ "name": "picsart_enhance",
  "arguments": {
    "imageUrls": ["https://example.com/portrait.jpg"]
  } }
```

## Parameters

The catalog model is selected with CLI `-m` / MCP `model`. Each Topaz model
also has an SDK-level enhancement-engine setting named `model`; CLI and MCP use
its default because that name is reserved for catalog-model selection.

### `topaz-upscale-image` — Topaz Image Upscale

[Try `topaz-upscale-image` in Playground ↗](https://picsart.com/ai-playground/?model=topaz-upscale-image)

Input type: `i2i`

| Param | CLI flag | Type | Values |
|---|---|---|---|
| `imageUrls` | `-i` | file | **required** image (up to 1) |
| `model` | SDK setting | enum | `Standard V2` (default), `Standard MAX`, `Low Resolution V2`, `High Fidelity V2`, `CGI`, `Text Refine`, `Redefine`, `Recovery`, `Recovery V2`, `Wonder`, `Wonder 3` |

### `topaz-upscale-video` — Topaz Video Upscale

[Try `topaz-upscale-video` in Playground ↗](https://picsart.com/ai-playground/?model=topaz-upscale-video)

Input type: `v2v`

| Param | CLI flag | Type | Values |
|---|---|---|---|
| `videoUrl` | `--video` | file | **required** video |
| `model` | SDK setting | enum | `Proteus` (default), `Artemis HQ`, `Artemis MQ`, `Artemis LQ`, `Nyx`, `Nyx Fast`, `Nyx XL`, `Nyx HF`, `Gaia HQ`, `Gaia CG`, `Gaia 2`, `Starlight Precise 1`, `Starlight Precise 2`, `Starlight Precise 2.5`, `Starlight HQ`, `Starlight Mini`, `Starlight Sharp`, `Starlight Fast 1`, `Starlight Fast 2` |

## Migrating old image IDs

The following preset IDs are no longer listed in the public catalog:

- `topaz-enhance-standard-v2`
- `topaz-enhance-low-res-v2`
- `topaz-enhance-cgi`
- `topaz-enhance-high-fidelity-v2`
- `topaz-enhance-text-refine`
- `topaz-enhance-redefine`
- `topaz-enhance-recovery`
- `topaz-enhance-recovery-v2`

Use `topaz-upscale-image` instead. The consolidated model exposes the same
families as enhancement-engine choices and adds Standard MAX, Wonder, and
Wonder 3.

## Pricing

```bash
gen-ai pricing topaz-upscale-image
gen-ai pricing topaz-upscale-video
```

Image upscaling is billed by output megapixels, so cost scales with the output
resolution. Query live pricing before larger image or video jobs.
