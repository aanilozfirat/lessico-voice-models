# Lessico Voice Models

Supertonic 3 neural TTS ONNX models, mirrored here as GitHub Release assets so the
[Lessico](https://github.com/aanilozfirat/lessico-app) app can download them on demand
(the app bundle no longer ships them directly — see that repo's `SupertonicModelStore`).

Original source: https://huggingface.co/Supertone/supertonic-3 (OpenRAIL-M license).
This repo is not affiliated with Supertone; models are mirrored here only because
Supertone's own hosting for this checkpoint was scheduled to close.

## Files (release `supertonic-v1`)

| File | Purpose |
|---|---|
| `duration_predictor.onnx` | Phoneme duration prediction |
| `text_encoder.onnx` | Text/phoneme encoding |
| `vector_estimator.onnx` | Flow-matching latent denoiser (largest model) |
| `vocoder.onnx` | Latent-to-waveform vocoder |

No app source code lives in this repo — see `lessico-app` for that.
