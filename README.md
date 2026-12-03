# Saudi Arabic ASR comparison / 沙特阿语 ASR 对比

Bilingual research report comparing Qwen3-ASR-1.7B and three Whisper candidates on the same 300 SADA-derived clips. Select **English / 中文** at the top of either report. The audio-review section offers original WAV playback, dataset references, all four model transcripts and clip-level metrics.

## Pages

- `index.html`: English report
- `zh.html`: 中文报告
- `audio-pack-*.json`: 300 unchanged evaluation WAVs encoded losslessly as Base64 (100 per dialect), loaded in small groups on demand. The browser reconstructs the exact WAV bytes for playback and download.
- `ATTRIBUTION.html`: source attribution, changes and license
- CSV files: 1,200 model/clip metric rows each

## Deploy

GitHub repository Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save. No build step, API key, GPU or inference server is required. Relative asset paths work on a GitHub Pages project URL.

## Local preview

Run `python3 -m http.server 8080` in this directory and open http://localhost:8080/ . Use the local HTTP preview because audio packs are loaded with fetch.

## License and limitations

Report and SADA-derived review material: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [attribution](ATTRIBUTION.html) for the original SDAIA/NCAI and SBA source and modifications. Model weights are not included. Their licenses are separate.

These are television-derived public samples, not real emergency calls. References are not independently reviewed; training overlap is unknown, especially for SADA-fine-tuned Voho. Measurements are historical. No live service health is implied.

## Urdu comparison / 乌尔都语对比

[English](urdu.html) · [中文](urdu-zh.html). Three pinned Whisper models on the same 300 FLEURS Urdu recordings. Audio packs retain the exact PCM16 bytes used for inference. FLEURS: CC BY 4.0; its terms are separate from SADA. See the report for conversion, sampling, scoring, resource scope and recovery checks. Full measured JSON and 900-row CSV are included.
