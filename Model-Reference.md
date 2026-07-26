# Model Reference

The full Picsart AI Playground catalog: **162 models** from **31 providers**, across image, video, audio, and text. Every model is usable from both the [gen-ai CLI](CLI-Quickstart) and the [MCP server](MCP-Quickstart) with the same id.

<div class="reference-cta">

[**🔎 Browse the Model Catalog →**](Model-Catalog) &nbsp;·&nbsp; [**🏷️ All Providers →**](Providers)

</div>

## By mode

| Mode | Models | Browse |
|---|---|---|
| 🖼️ Image | 62 | [Image generation](Image-Generation) |
| 🎬 Video | 75 | [Video generation](Video-Generation) |
| 🔊 Audio | 20 | [Audio generation](Audio-Generation) |
| 📝 Text | 5 | [Text & analysis](Text-And-Analysis) |

## Providers

All **31 providers** have a dedicated reference page. Browse them as cards on the **[Providers →](Providers)** page, or pick a model directly from the **[Model Catalog →](Model-Catalog)**.

## How to read a provider page

Each provider page lists its models with:

- a **models table** (id, display name, mode, input type),
- a **CLI example** and an **MCP example** for the flagship model,
- a **key parameters** table sourced from the live catalog,
- vendor-specific notes and constraints.

## Discover live

The catalog evolves as new models ship. Query it directly:

```bash
gen-ai models --json | jq '.[] | {id, provider, mode}'
gen-ai models --provider kling
```

```json
{ "name": "picsart_list_models", "arguments": { "provider": "kling" } }
```

SDK 3.19.0 also records a release tier for each model. Production and
general-availability models are visible by default; preview models may appear
on staging and development surfaces before they reach production.
