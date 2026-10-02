# SDK 6.23.0 catalog update

This update compares SDK **6.23.0** with the **6.2.3** catalog published here on September 19, 2026.
The production catalog grows from **201 to 223 models**: **22 additions and no removals**.
It contains 71 image, 91 video, 31 audio, and 30 text models.

## New production models

| Model ID | Name | Mode | Provider |
|---|---|---|---|
| `ltx-v2.3-reframe` | LTX 2.3 Reframe | video | [LTX](Provider-Ltx) |
| `ltx-v2.3-outpaint` | LTX 2.3 Outpaint | video | [LTX](Provider-Ltx) |
| `ltx-v2.5-pro` | LTX 2.5 Pro | video | [LTX](Provider-Ltx) |
| `ltx-v2.5-fast` | LTX 2.5 Fast | video | [LTX](Provider-Ltx) |
| `creatify-boreal` | Creatify Boreal | video | [Creatify](Provider-Creatify) |
| `seedream-5.0-flash` | Seedream 5.0 Flash | image | [ByteDance](Provider-Bytedance) |
| `flux-3-image` | Flux 3 Image | image | [Flux](Provider-Flux) |
| `gemini-3.8-flash-tts` | Gemini 3.8 Flash TTS | audio | [Google](Provider-Google) |
| `gemini-3.8-flash-lite-tts` | Gemini 3.8 Flash Lite TTS | audio | [Google](Provider-Google) |
| `eleven-v4` | Eleven v4 | audio | [ElevenLabs](Provider-Elevenlabs) |
| `eleven-v4-turbo` | Eleven v4 Turbo | audio | [ElevenLabs](Provider-Elevenlabs) |
| `eleven-dialogue-v4` | Eleven Dialogue v4 | audio | [ElevenLabs](Provider-Elevenlabs) |
| `eleven-text-to-dialogue` | Eleven Dialogue v3 | audio | [ElevenLabs](Provider-Elevenlabs) |
| `eleven-speech-to-text` | Eleven Scribe v2 | text | [ElevenLabs](Provider-Elevenlabs) |
| `eleven-video-to-music` | Eleven Video to Music | audio | [ElevenLabs](Provider-Elevenlabs) |
| `minimax-h3-max-lip-sync` | MiniMax H3 Max Lip Sync | video | [MiniMax](Provider-Minimax) |
| `minimax-h3-max-extend` | MiniMax H3 Max Extend | video | [MiniMax](Provider-Minimax) |
| `ideogram-4-5` | Ideogram 4.5 | image | [Ideogram](Provider-Ideogram) |
| `ideogram-4-5-precise-edit` | Ideogram 4.5 Precise Edit | image | [Ideogram](Provider-Ideogram) |
| `recraftv4_1_flash` | Recraft V4.1 Flash | image | [Recraft](Provider-Recraft) |
| `gpt-6-sol` | GPT-6 Sol | text | [OpenAI](Provider-Openai) |
| `gpt-6-luna` | GPT-6 Luna | text | [OpenAI](Provider-Openai) |

## Provider grouping

The provider count changes from **31 to 28**.
The SDK now groups Seedance, Seedream, and Seed Audio under **ByteDance**.
Their model IDs remain unchanged. This does not remove models.
The previous provider links point to the current [ByteDance reference](Provider-Bytedance).

## Parameter updates

Provider tables use the SDK 6.23.0 parameter definitions.
The refresh includes changes to Kling, MiniMax, Seedance, Gemini, ElevenLabs, and PixVerse models.
Ideogram 4.5 exposes separate `aspectRatio` and `resolution` fields, plus its current quality choices.
Use the model reference for allowed values and defaults.

## Version and availability

This is an SDK catalog snapshot, not a guarantee that every installed CLI or server exposes every model.
Check your CLI with `gen-ai models` and `gen-ai models info <id> --json` before use.
For MCP, check the connected server's model discovery tools.
Preview, disabled, and deprecated models are excluded from this production catalog.

```bash
npm install @picsart/ai-sdk@6.23.0
```

See the [SDK source comparison](https://github.com/PicsArt/ai-sdk/compare/v6.2.3...v6.23.0)
and the [SDK guide](SDK).
