# musicat-public

Public distribution for **Musicat**, an Android music player by GTCSoft.

This repository holds no source code. It exists to host two kinds of release
artifact that the app and its website need to fetch from a public URL:

- the **Android APK**, for people who install outside Google Play
- the **on-device ML models** the app uses for lyrics alignment

## Download the app

**→ https://www.gtcsoft.kr/musicat/download**

That page lists every version with its changelog, file size and SHA-256, and is
generated from this repository's releases. The [Releases](../../releases) tab
here holds the same files without the changelog.

Verify what you downloaded against the SHA-256 shown on the download page:

```
# Windows
certutil -hashfile Musicat-v3.1.0-rc08-3010008-release.apk SHA256

# macOS / Linux
shasum -a 256 Musicat-v3.1.0-rc08-3010008-release.apk
```

Musicat is also on Google Play. Note that the Play build and the APK here are
released on separate tracks, so their versions can differ.

## On-device lyrics-alignment models

Released under the [`lrc-models-v4`](../../releases/tag/lrc-models-v4) tag and
fetched by the app at runtime. All inference runs on the device; no audio or
lyrics text is sent anywhere.

| File | Size | Purpose |
|---|---|---|
| `w2v_ctc_mix_v4.onnx` | 252.3 MB | Korean + English forced alignment (wav2vec2 CTC, jamo + letters), fine-tuned for singing voice |

Earlier app versions fetch the models under the
[`lrc-models-v1`](../../releases/tag/lrc-models-v1),
[`lrc-models-v2`](../../releases/tag/lrc-models-v2) (one Korean and one
English model each) and
[`lrc-models-v3`](../../releases/tag/lrc-models-v3) tags, which stay available
for them.

The app aligns lyrics **you already have** against **your own audio file**. It
does not search for, retrieve, or distribute lyrics.

## Licensing and attribution

The artifacts here are licensed differently. Read this section before
redistributing anything.

### Forced-alignment model, v3 and later — Musicat app only

The fine-tuned weights in `w2v_ctc_mix_v3.onnx`, `w2v_ctc_mix_v4.onnx` and in
later model releases are
© GTCSoft, all rights reserved. They are published here solely so that the
Musicat app can download them. Use in any other product or service,
redistribution, and modification are not permitted.

Attribution: derived from
[facebook/wav2vec2-base](https://huggingface.co/facebook/wav2vec2-base)
(Apache-2.0) and modified by fine-tuning (v4 also by layer removal). Speech
training data: Zeroth-Korean and LibriSpeech (CC BY 4.0), credited below.

### Forced-alignment models, v1 and v2 — Apache-2.0

The v1 and v2 models (`w2v_ctc_ko.onnx`, `w2v_ctc_en.onnx` and their `_v2`
successors) are ONNX conversions of wav2vec2 CTC models, licensed under
Apache-2.0.

| | Source | Training data |
|---|---|---|
| `w2v_ctc_ko.onnx` | [Kkonjeong/wav2vec2-base-korean](https://huggingface.co/Kkonjeong/wav2vec2-base-korean) | Zeroth-Korean |
| `w2v_ctc_en.onnx` | [facebook/wav2vec2-base-960h](https://huggingface.co/facebook/wav2vec2-base-960h) | LibriSpeech |
| both fine-tuned from | [facebook/wav2vec2-base](https://huggingface.co/facebook/wav2vec2-base) | |

Both training corpora are CC BY 4.0 and require attribution. Credit them as
follows if you reuse or redistribute these models.

**Zeroth-Korean (CC BY 4.0)**

> Zeroth-Korean, created by Lucas Jo (Atlas Guide Inc.) and Wonkyum Lee
> (Gridspace Inc.), released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
> Source: [OpenSLR SLR40](https://www.openslr.org/40/) ·
> [goodatlas/zeroth](https://github.com/goodatlas/zeroth)

The corpus provides 51.6 hours of training audio (22,263 utterances from 105
speakers) plus 1.2 hours for testing. The model was trained via the
[kresnik/zeroth_korean](https://huggingface.co/datasets/kresnik/zeroth_korean)
mirror, which redistributes the OpenSLR data — credit belongs to the creators
above, not to the mirror.

**LibriSpeech (CC BY 4.0)**

> LibriSpeech ASR corpus, created by Vassil Panayotov, Guoguo Chen, Daniel Povey
> and Sanjeev Khudanpur, released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
> Source: [OpenSLR SLR12](https://www.openslr.org/12/)

### The app — proprietary

The Musicat APK is proprietary software. All rights reserved. It is published
here for installation only — not for redistribution, modification, or reverse
engineering.

## References

- wav2vec 2.0 — [arXiv:2006.11477](https://arxiv.org/abs/2006.11477)
- LibriSpeech: an ASR corpus based on public domain audio books, ICASSP 2015 —
  [OpenSLR SLR12](https://www.openslr.org/12/)
- Unsupervised cross-lingual representation learning for speech recognition
  (XLSR) — [arXiv:2006.13979](https://arxiv.org/abs/2006.13979)

## Issues

Bug reports and questions about the app belong in this repository's
[Issues](../../issues), or by mail to contact@gtcsoft.kr.
