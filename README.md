# `ocr-bench`

```text
$ ocr-bench report --set clean,degraded --pages 200

  best accuracy   Gemma 4 26B (VLM)   CER 0.0097 clean · 0.0090 degraded
  fastest         PaddleOCR           127.1 pages/min  · CER 0.0239
  best hybrid     PaddleOCR + VLM     98.3 pages/min   · CER 0.0190
  languages       de 67 · en 67 · ru 66
```

A local OCR benchmark built to choose a reader for photographed archive pages. It compares **Tesseract**, **PaddleOCR**, **Surya** and a **vision language model** on 200 synthetic German, English and Russian A4 pages with ground truth, in clean and degraded versions.

<table><tr>
<td><img src="figures/cer_heatmap.png" alt="CER heatmap"></td>
<td><img src="figures/speed_accuracy.png" alt="Speed vs accuracy"></td>
</tr></table>

*Source code is kept private and is available on request.*

## Pipeline

1. **Generate** seeded synthetic letters, invoices and tables with dates, amounts and document numbers; write ground truth as JSON; print the first 60 pages as PDF for a photographed set.
2. **Degrade** every page: blur, perspective, shadow or low light, 50 pages each.
3. **Run** each engine over both sets, storing raw output, timings and resource use (CPU, RAM, GPU utilisation, VRAM, sampled once a second).
4. **Score** every page and break results down by engine, quality, language and degradation type.

## Engines

| Engine | Setup |
|---|---|
| Tesseract 5.5.0 | deu+eng+rus, tessdata_fast, one CPU thread |
| PaddleOCR 3.7.0 | PP-OCRv5 detection plus Latin and Cyrillic recognition, GPU |
| Surya 0.17.1 | GPU |
| Gemma 4 26B (AWQ 4-bit) | served by vLLM behind an OpenAI-compatible API |

Docker-based engines run in throwaway containers with no network. Pages: 200 dpi A4 (1654×2339 px), several system fonts, made-up text only.

## Metrics

- `cer`, `wer` over the page's words in sorted order
- `cer_strict` in reading order
- share of ground-truth dates, amounts and document numbers found verbatim
- hallucinated characters per 100 ground-truth characters
- `paddle+vlm@95`: PaddleOCR text, replaced by the VLM on pages where Paddle's mean confidence is below 95

## Full results

| Engine | Set | CER | WER | Strict | Dates | Amounts | Doc no. | Halluc./100 | s/page | pages/min |
|---|---|---|---|---|---|---|---|---|---|---|
| Gemma 4 26B | clean | **0.0097** | 0.0113 | 0.0038 | 0.998 | 0.996 | 0.926 | 0.39 | 2.63 | 22.9 |
| Gemma 4 26B | degraded | **0.009** | 0.0107 | 0.0039 | 0.999 | 1.0 | 0.924 | 0.33 | 3.07 | 19.5 |
| Paddle + VLM | clean | 0.019 | 0.019 | 0.0042 | 0.992 | 0.994 | 0.954 | 0.79 | 0.61 | 98.3 |
| Paddle + VLM | degraded | 0.0208 | 0.0211 | 0.0179 | 0.998 | 0.992 | 0.943 | 0.83 | 0.7 | 86.1 |
| PaddleOCR | clean | 0.0239 | 0.024 | 0.0052 | 0.991 | 0.995 | 0.954 | 0.98 | 0.47 | **127.1** |
| PaddleOCR | degraded | 0.0293 | 0.0303 | 0.0222 | 0.997 | 0.986 | 0.944 | 1.05 | 0.48 | **125.8** |
| Surya | clean | 0.0241 | 0.0289 | 0.1566 | 0.998 | 0.995 | 0.85 | 1.32 | 1.79 | 33.6 |
| Surya | degraded | 0.0219 | 0.0355 | 0.1487 | 1.0 | 0.992 | 0.845 | 0.96 | 1.83 | 32.8 |
| Tesseract | clean | 0.0294 | 0.0248 | 0.3207 | 0.993 | 0.956 | 0.912 | 1.17 | 0.62 | 97.5 |
| Tesseract | degraded | 0.1788 | 0.1879 | 0.3328 | 0.877 | 0.593 | 0.847 | 2.72 | 0.87 | 69.2 |

## Findings

- Russian is the hardest language for every engine. Clean CER on Russian pages: PaddleOCR 0.0523, Surya 0.0403, Tesseract 0.0431, VLM 0.023.
- Tesseract is fragile under degradation: CER rises from 0.0294 to 0.1788, and on shadowed pages its amount accuracy drops to 0.132.
- In the hybrid, the vision model read only 11 clean and 16 degraded pages to bring Paddle's CER from 0.0239 to 0.019.
- PaddleOCR and Tesseract agreed on a 0.49 share of clean pages; there Paddle's CER was 0.019, against 0.0286 where they disagreed.
- PaddleOCR peaks at about 1,141 to 1,143 MB VRAM; Tesseract at 68.0 MB RAM.

## Third-party engines

Tesseract, PaddleOCR and Gemma 4 are Apache 2.0; Surya code is GPL-3.0 and its weights use a modified AI Pubs Open Rail-M licence.

`Copyright © 2026 Serghei Brinza. All rights reserved.`
