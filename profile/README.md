**13fragments** is an independent engineering collective. We publish open models, sealed diplomatic benchmarks, and
local CPU/ONNX/GGUF inference tools for German historical documents, from about 1550 to 1950.

[Website](https://13fragments.com) · [Writing](https://13fragments.com/blog/) · [Hugging Face](https://huggingface.co/13fragments) · [Benchmark & Pareto plots](https://kurrentpages.org/#results) · [Contact](mailto:contact@13fragments.com)

## Zero-install CLIs (`uv run`)

Run from any directory with [`uv`](https://docs.astral.sh/uv/) and no manual install:

```bash
# Try handwriting transcription on a bundled 374 KB public-domain 1829 Kurrent page:
uv run https://huggingface.co/13fragments/kurrent-transcriber-1b/resolve/main/transcribe.py --example --raw

# Offline laptop GGUF path (1.47 GB, no PyTorch / NVIDIA GPU; 24 s/page median on Apple M1 Pro smoke test):
uv run https://huggingface.co/13fragments/kurrent-transcriber-1b-GGUF/resolve/main/transcribe.py --example --raw

# Tag PER, LOC, ORG, MISC on CPU with int8 ONNX (no PyTorch; reads long ſ directly):
uv run https://huggingface.co/13fragments/ner-german-historic-large/resolve/main/tag_ner.py input/
```

## Capability matrix

| Requirement | Handwriting (`1B` / `GGUF`) | Historical NER (`int8 ONNX`) | Notes |
|---|---|---|---|
| Runs offline on laptop CPU | Yes (`GGUF 1.47 GB`) | Yes (`~2 sent/s` on 2 cores) | Zero PyTorch required for GGUF and ONNX CLIs |
| Preserves long `ſ` natively | Yes (`--raw` / `raw_text`) | Yes (trained on native `ſ`) | Benchmark and corpora avoid silent modernization |
| Whole-page / drop-in API | Whole page (`LightOnOCR-3-1B`) | Drop-in for `flair/ner-german-large` | Single-line crops are out of scope for the 1B model |
| Sealed / independent eval | `0.071` vLLM CER (unranked `†`) | `0.786` vs `0.680` F1 hist. pool | Outside benchmarks (`BullingerDB`, `ICFHR 2016`) on model card |
| Browser demo available | Yes (`ZeroGPU` Space) | Yes (`transformers.js` Spaces) | See [Collections](#collections) below |

## Collections

- **[German handwriting: Kurrent and Sütterlin](https://huggingface.co/collections/13fragments/german-handwriting-kurrent-and-sutterlin-6afdcf54bc1c33e08c19ac1b)**:
  sealed double-keyed diplomatic benchmark (no silent cleanup, long `ſ` kept in Fraktur print), open 1B page transcriber,
  offline GGUF (`1.47 GB`, `24 s`/page median on Apple M1 Pro), demo Space, and the 26,325-page
  [Bavarian medical survey](https://github.com/13fragments/bavarian-physikatsberichte) worked archive corpus.
- **[Historical German text models](https://huggingface.co/collections/13fragments/historical-german-text-models-6afdf413cd8ff0d78f677296)**:
  named-entity recognition and entity linking for German text from about 1600 to 1950, with `int8` ONNX on CPU (`~2`
  sentences/s on 2 cores), `transformers.js` in the browser, and native long `ſ` support.

## Public repositories & releases

### GitHub

| Repository | Focus |
|---|---|
| [kurrent-pages](https://github.com/13fragments/kurrent-pages) | Sealed held-out benchmark (53 pages, 1565–1948), protocol, harness, leaderboard, and [kurrentpages.org](https://kurrentpages.org/) |
| [bavarian-physikatsberichte](https://github.com/13fragments/bavarian-physikatsberichte) | Complete 212-volume (`26,325`-page) transcription, 30-volume accuracy eval, and 239-district verified epidemiology dataset (`BSB Cgm 6874`) |
| [noveltybench-reading-instruction](https://github.com/13fragments/noveltybench-reading-instruction) | NoveltyBench study of a "read books and essays first" prompt line |

<details>
<summary><strong>Hugging Face models, datasets, and demos</strong></summary>

**Handwriting**

- [kurrent-transcriber-1b](https://huggingface.co/13fragments/kurrent-transcriber-1b): page image in, diplomatic text
  out, for Kurrent, Sütterlin, and related hands. Median `cer_norm` `0.071` on the benchmark (vLLM, maintainer-reported,
  unranked `†`); 0 of 53 pages flagged for invented text by AI review.
- [kurrent-transcriber-1b-GGUF](https://huggingface.co/13fragments/kurrent-transcriber-1b-GGUF): offline `llama.cpp` GGUF
  files (`1.47 GB`, `24 s`/page median on Apple M1 Pro smoke test; no benchmark score).
- [Kurrent Transcriber demo](https://huggingface.co/spaces/13fragments/german-handwriting-ocr)
- [bavarian-physikatsberichte](https://huggingface.co/datasets/13fragments/bavarian-physikatsberichte): 212 volumes,
  26,325 pages of Bavaria's 1858–1861 medical survey (`3.45%` ink-adjudicated median `cer_norm` on 30 volumes) and 239
  canonical districts.
- [kurrent-pages-v1](https://huggingface.co/datasets/13fragments/kurrent-pages-v1): 53 held-out page images (gated,
  evaluation-only), scored offline against sealed double-keyed diplomatic ground truth.
- [Kurrent Pages Leaderboard](https://huggingface.co/spaces/13fragments/kurrent-pages-leaderboard)

**Historical German text**

- [ner-german-historic-large](https://huggingface.co/13fragments/ner-german-historic-large): `PER`, `LOC`, `ORG`,
  `MISC`. Drop-in for `flair/ner-german-large`; `0.786` vs `0.680` F1 on historical pool; native long `ſ`; `int8` ONNX
  on CPU (`~2` sentences/s on 2 cores) and browser demo.
- [entity-linker-german-historic-large](https://huggingface.co/13fragments/entity-linker-german-historic-large): links
  names to Wikidata and the GND (`CC BY-SA 4.0`, `int8` ONNX + `transformers.js`).
- [entity-index-german-wikipedia](https://huggingface.co/datasets/13fragments/entity-index-german-wikipedia): name index
  of 3.2 million Wikidata items (`737,590` with GND).
- Demos: [NER](https://huggingface.co/spaces/13fragments/historical-german-ner-demo) ·
  [entity linking](https://huggingface.co/spaces/13fragments/historical-german-entity-linking-demo)

</details>

<details>
<summary><strong>Citation and licences</strong></summary>

- Kurrent Transcriber 1B: [10.5281/zenodo.24342061](https://doi.org/10.5281/zenodo.24342061)
- Kurrent Pages Benchmark: [10.5281/zenodo.24015417](https://doi.org/10.5281/zenodo.24015417)
- Bavarian medical survey (BSB Cgm 6874): [10.5281/zenodo.24523213](https://doi.org/10.5281/zenodo.24523213)

Code repositories use permissive open-source licences (`Apache-2.0` or `MIT`). Model weights and datasets specify their
licences on each card (mostly `CC BY-SA 4.0` or `CC0 1.0`).

</details>
