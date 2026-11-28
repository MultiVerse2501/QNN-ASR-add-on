# Licenses

This repository hosts compiled model contexts for the Buzz ARM64 alpha. Each
component keeps its upstream license; the compiled derivatives are distributed
under those terms with attribution. The full notice text travels **inside
every zip** (`LICENSE` + `ATTRIBUTION` next to the model files), so a bundle
downloaded from this repo — or copied by hand — carries its obligations with
it. This file is the human-readable summary and the canonical links.

## 1. MMS-300m forced aligner — `mms-300m-fp16-<chipset>-qairt250.zip`

- **Upstream model:** facebook/mms (Meta), **CC-BY-NC-4.0**
  <https://creativecommons.org/licenses/by-nc/4.0/>
- **ONNX export:** MahmoudAshraf97/mms-300m-1130-forced-aligner (Hugging Face)
- **What we distribute:** a fp16 whole-graph compiled for the Hexagon Tensor
  Processor via Qualcomm AI Hub (`precompiled_qnn_onnx`, QAIRT 2.50.0), as a
  derivative work of the CC-BY-NC-4.0 model.

What that means:

- Sharing and adapting the **archive** is permitted for **non-commercial
  purposes only**, with attribution (the in-bundle `ATTRIBUTION` file
  satisfies this).
- Model **outputs** — transcripts, word timestamps, emissions — are not
  restricted by the license.
- The restriction is on redistributing the blob itself: a commercial
  distribution of Buzz cannot carry this file; the model would need to be
  replaced with a permissively licensed aligner first.
- The compiled contexts were produced with the Qualcomm AI Hub cloud service.

## 2. pyannote segmentation — inside `speaker-id-npu-<chipset>-qairt250.zip`

- **Upstream model:** pyannote speaker diarization segmentation, **MIT**
  (weights verified ungated).
- **What we distribute:** Qualcomm AI Hub's **precompiled** release
  (`pyannote_speaker_diarization-voice_ai-mixed_with_float`), re-served as a
  bundled file rather than hot-linked; provenance and the vendor metadata
  ship in-bundle.

MIT permits redistribution with the copyright and permission notice — carried
in-bundle. The compiled context was produced by Qualcomm AI Hub.

## 3. TITANet speaker embeddings — inside `speaker-id-npu-<chipset>-qairt250.zip`

- **Upstream model:** NVIDIA NeMo `titanet_large`, **Apache-2.0**.
- **What we distribute:** a community sherpa-onnx ONNX export of titanet,
  batch-32, compiled for the HTP via Qualcomm AI Hub.

Apache-2.0 permits redistribution with the license and attribution notices —
carried in-bundle. **Pending verification:** the exact checkpoint page of the
community export has not yet been re-checked against the Apache-2.0 claim;
the bundle `LICENSE` says so honestly. Resolve before any non-alpha
distribution.

## 4. MSDD decoder — inside `speaker-id-npu-<chipset>-qairt250.zip`

- **Upstream model:** NVIDIA NeMo `diar_msdd_telephonic`, **Apache-2.0**
  per the NeMo/NGC catalog.
- **What we distribute:** a reconstructed ONNX export of the decoder (T50
  input shape), compiled for the HTP via Qualcomm AI Hub.

Apache-2.0, same conditions as above. **Pending verification:** the NGC
checkpoint page (NGC `.nemo` files carry no embedded license and the page is
JS-only, so the check is manual); the bundle `LICENSE` flags it the same way.

---

## Repository content

The git content of this repository (README, this file, `SHA256SUMS`,
`rows.json`) is documentation about the bundles and carries no additional
license terms. The bundles themselves are release assets and are governed by
the licenses above.
