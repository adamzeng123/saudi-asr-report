# Arabic and Urdu speech recognition benchmarks

Reports from tests on a server with two RTX PRO 6000D GPUs.

- Saudi Arabic: [English](index.html) · [中文](zh.html). Four models, the same 300 SADA clips: 100 Gulf, 100 Hijazi and 100 Najdi.
- Urdu: [English](urdu.html) · [中文](urdu-zh.html). Whisper Large-v3, Large-v3-Turbo and kingabzpro Urdu Large-v3, using the same 300 FLEURS recordings.
- Complete-file concurrency: included in each language report. [Full methods in English](capacity.html) · [完整测试方法](capacity-zh.html).

- Live telephone replay: [Arabic / English](index.html#streaming) · [阿语 / 中文](zh.html#streaming) · [Urdu / English](urdu.html#streaming) · [乌尔都语 / 中文](urdu-zh.html#streaming). Latency, GPU/CPU/RAM use and all tested call levels are included.

Choose a recording to play it alongside the reference and model transcripts. CSV and JSON downloads contain the measured errors, timings and resource summaries. Complete-file request concurrency and real-time telephone replay are reported separately. Telephone replay uses two audio tracks per call, 20 ms paced G.711 frames, and sustained confirmation at the highest passing load. It measures ASR over localhost WebSocket, not SIP/RTP switch capacity.

## Preview

Run `python3 -m http.server 8080` in this directory. Open http://localhost:8080/ . Audio is loaded on demand from Base64 JSON packs; decoding preserves the exact evaluation WAV bytes. No inference service or API key is needed to view the reports.

GitHub Pages uses the `main` branch and repository root, with no build step.

## Sources and licenses

SADA audio and derived material: CC BY-NC-SA 4.0. FLEURS Urdu audio: CC BY 4.0, converted from float32 to PCM16 for evaluation. These are separate dataset terms. See [attribution](ATTRIBUTION.html) for authors, source links and modifications. Model weights are not distributed; their licenses remain separate.

Results describe the documented recordings, inference configurations and test period. They do not establish performance on emergency calls or long-running production traffic.
