# QNN-ASR-add-on

Pre-compiled QNN models for the Buzz ARM64 alpha, for Windows on Snapdragon X Elite and X2 Elite laptops.

This repository exists for one reason: it hosts the model bundles that Buzz's ARM64 build cannot fetch from their original homes, because they are compiled derivatives we built ourselves on Qualcomm AI Hub. The bundles ship as release assets (one zip per model per chipset); this repository's git content is just the documentation, checksums, and the machine-readable registry rows.

Buzz ships the runtime. This repo ships four compiled Hexagon contexts, covering two features:

- **Word-level timestamps** — an MMS-300m forced-aligner graph that also doubles as the acoustic model for speaker identification's emissions stage.
- **Speaker identification** (who spoke when) — three models in one bundle: pyannote segmentation (voice activity + overlapping speech), TITANet speaker embeddings, and the MSDD decoder.

Everything else Buzz needs is downloaded from its original source at first use: whisper-base for NPU transcription from Qualcomm's public release bucket, the Silero VAD from the upstream project, and the punctuation model plus the MMS tokenizer from Hugging Face. Those are not hosted here.

## Contents

| File | Feature | Compiled for | Size |
|---|---|---|---|
| `mms-300m-fp16-x2-elite-qairt250.zip` | Word timestamps (+ speaker-ID emissions) | HTP v81 (Snapdragon X2 Elite) | 643.9 MB |
| `mms-300m-fp16-x-elite-qairt250.zip` | Word timestamps (+ speaker-ID emissions) | HTP v73 (Snapdragon X Elite / X Plus) | 643.5 MB |
| `speaker-id-npu-x2-elite-qairt250.zip` | Speaker identification | HTP v81 (Snapdragon X2 Elite) | 109.9 MB |
| `speaker-id-npu-x-elite-qairt250.zip` | Speaker identification | HTP v73 (Snapdragon X Elite / X Plus) | 102.2 MB |

Which one do you need? Snapdragon **X2 Elite** machines take the `x2-elite` files; first-generation **X Elite / X Plus** machines take the `x-elite` files. Note the contexts are forward-compatible one way: a v73 bundle also runs on a v81 machine, never the reverse. If you are unsure which chip you have, Buzz only offers the NPU engines on machines it recognizes, and its speaker-identification error message names the exact folder it expects.

Every zip contains the model files plus `metadata.json` (provenance, per-file sha256), `SHA256SUMS`, `LICENSE`, and `ATTRIBUTION`. Keep the license files next to the model files.

## Installing (alpha testing — manual copy)

The model folder lives at:

    %LOCALAPPDATA%\Buzz\Buzz\Cache\models

1. Word timestamps: pick the MMS zip for your machine and extract **all** files into

       %LOCALAPPDATA%\Buzz\Buzz\Cache\models\mms-aligner-npu\<chipset>

   where `<chipset>` is `x2-elite` or `x-elite`, same as the zip name.

2. Speaker identification: pick the trio zip for your machine and extract **all** files into

       %LOCALAPPDATA%\Buzz\Buzz\Cache\models\speaker-id-npu

   (this folder is the same for both chipsets; the zip just has to match your machine).

That's it. Start Buzz — the model dropdown should show "Whisper NPU" and it is selected by default. Without these copies the app still works: transcription runs on the NPU after the automatic whisper-base download, word timestamps quietly fall back to a slower CPU path, and speaker identification reports that its assets are missing until you copy them in.

Automatic download on first use is wired into the app and will start working against this repository's releases once published (see the maintainer notes).

## Licenses

Each model carries its own license; the terms travel inside every zip as `LICENSE` and `ATTRIBUTION`, and the summaries below are the authoritative list. See [LICENSES.md](LICENSES.md) for the full per-model detail.

| Bundle component | License | Notes |
|---|---|---|
| MMS-300m (both zips) | **CC-BY-NC-4.0** | Compiled derivative of facebook/mms via the MahmoudAshraf97 export. Redistribution of the blob is permitted for **non-commercial** use only, with attribution. Transcripts/timestamps produced by the model are unrestricted. |
| pyannote segmentation (both trio zips) | MIT (weights) | Served as Qualcomm AI Hub's precompiled release; provenance in `ATTRIBUTION`. |
| TITANet (both trio zips) | Apache-2.0 (NeMo weights) | Community sherpa-onnx export; checkpoint-page verification pending. |
| MSDD decoder (both trio zips) | Apache-2.0 (NeMo/NGC weights) | Reconstructed export of `diar_msdd_telephonic`; checkpoint-page verification pending. |

The short version: this is a non-commercial alpha distribution with attribution. Commercial redistribution of the MMS bundle is prohibited without replacing that model; the compiled contexts themselves were produced with the Qualcomm AI Hub cloud service at toolchain QAIRT 2.50.0.

## Verifying a download

Every zip's sha256 is in [`SHA256SUMS`](SHA256SUMS). After downloading, on Windows PowerShell:

    Get-FileHash <file.zip> -Algorithm SHA256

and compare against `SHA256SUMS`. The app performs the same check automatically when it downloads these bundles itself.

## Maintainer notes (publishing)

The zips in [`bundles/`](bundles/) are **not** part of git (they are release assets, not repository blobs). To publish:

1. Create a release with tag `npu-assets-v1` and upload the four zips from `bundles/` **with exactly these file names** — the app's registry rows address them by name.
2. Point Buzz at this repo: one line in `buzz/buzz/model_loader.py`, `NPU_ASSETS_BASE` → `https://github.com/<owner>/QNN-ASR-add-on/releases/download/npu-assets-v1`. `rows.json` holds the exact `{file, sha256, zip_bytes}` values the rows must pin.
3. Smoke-test: run `porting/scripts/npu/verify/npu_rows_check.py` with `BUZZ_NPU_ASSETS_BASE` pointed at the published release URL. It downloads both rows into a scratch model root and runs a real diarization through them.
