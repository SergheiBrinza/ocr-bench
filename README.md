# ocr-bench

A local OCR benchmark that compares Tesseract, PaddleOCR, Surya and a vision language model on 200 synthetic German, English and Russian A4 pages with ground truth, in clean and degraded versions. The goal was to choose a reader for photographed archive pages. In the single run so far, the vision model (Gemma 4 26B) had the lowest error: a character error rate (CER) of 0.0097 on clean pages and 0.009 on degraded pages. PaddleOCR was the fastest: 127.1 pages per minute at a CER of 0.0239.

## In short

- 200 synthetic pages (67 German, 67 English, 66 Russian), each with a degraded copy (blur, perspective, shadow or low light, 50 pages each).
- Vision model: CER 0.0097 on clean and 0.009 on degraded pages, at 22.9 and 19.5 pages per minute.
- PaddleOCR: CER 0.0239 on clean and 0.0293 on degraded pages, at 125.8 to 127.1 pages per minute, with a VRAM peak of about 1,141 to 1,143 MB.
- Tesseract's CER rises from 0.0294 on clean pages to 0.1788 on degraded pages. On shadowed pages its amount accuracy drops to 0.132.

<p align="center"><img src="figures/speed_vs_error.png" width="85%" alt="Speed against character error rate for each engine on clean (filled) and degraded (open) pages."></p>
<p align="center"><em>Speed against character error rate for each engine on clean (filled) and degraded (open) pages.</em></p>

## What it does

- Generates seeded synthetic letters, invoices and tables with dates, amounts and document numbers, and writes the ground truth as JSON. It also makes printable PDFs of the first 60 pages, so they can be photographed later.
- Runs each engine over the clean and degraded sets and stores raw output, timings and resource use (CPU, RAM, GPU utilisation, VRAM, sampled once a second; not sampled for the vision model).
- Scores every page and writes a table broken down by engine, quality, language and degradation type.

## Method

- **Pages:** 200 dpi A4 (1654×2339 px), rendered with several system fonts; made-up text only.
- **Engines:**
  - Tesseract 5.5.0 (deu+eng+rus, tessdata_fast, one CPU thread)
  - PaddleOCR 3.7.0 with PP-OCRv5 detection plus Latin and Cyrillic recognition (GPU)
  - Surya 0.17.1 (GPU)
  - Gemma 4 26B (AWQ 4-bit), served by vLLM behind an OpenAI-compatible API

  The Docker-based engines run in throwaway containers with no network.
- **Metrics:**
  - CER and WER computed over the page's words in sorted order
  - `cer_strict` in reading order
  - share of ground-truth dates, amounts and document numbers found verbatim
  - hallucinated characters per 100 ground-truth characters
- **Combinations:**
  - `paddle+vlm@95`: PaddleOCR's text, replaced by the vision model's text on pages where Paddle's mean confidence is below 95
  - agreement between PaddleOCR and Tesseract: pages where they differ by less than 5 % CER

## Results

All 200 pages per set. CER and WER are fractions; s/page is seconds per page.

| Engine | Set | CER | WER | Strict CER | Dates | Amounts | Doc. numbers | Halluc./100 | s/page | Pages/min |
|---|---|---|---|---|---|---|---|---|---|---|
| Gemma 4 26B (VLM) | clean | 0.0097 | 0.0113 | 0.0038 | 0.998 | 0.996 | 0.926 | 0.39 | 2.63 | 22.9 |
| Gemma 4 26B (VLM) | degraded | 0.009 | 0.0107 | 0.0039 | 0.999 | 1.0 | 0.924 | 0.33 | 3.07 | 19.5 |
| PaddleOCR + VLM below 95 | clean | 0.019 | 0.019 | 0.0042 | 0.992 | 0.994 | 0.954 | 0.79 | 0.61 | 98.3 |
| PaddleOCR + VLM below 95 | degraded | 0.0208 | 0.0211 | 0.0179 | 0.998 | 0.992 | 0.943 | 0.83 | 0.7 | 86.1 |
| PaddleOCR | clean | 0.0239 | 0.024 | 0.0052 | 0.991 | 0.995 | 0.954 | 0.98 | 0.47 | 127.1 |
| PaddleOCR | degraded | 0.0293 | 0.0303 | 0.0222 | 0.997 | 0.986 | 0.944 | 1.05 | 0.48 | 125.8 |
| Surya | clean | 0.0241 | 0.0289 | 0.1566 | 0.998 | 0.995 | 0.85 | 1.32 | 1.79 | 33.6 |
| Surya | degraded | 0.0219 | 0.0355 | 0.1487 | 1.0 | 0.992 | 0.845 | 0.96 | 1.83 | 32.8 |
| Tesseract | clean | 0.0294 | 0.0248 | 0.3207 | 0.993 | 0.956 | 0.912 | 1.17 | 0.62 | 97.5 |
| Tesseract | degraded | 0.1788 | 0.1879 | 0.3328 | 0.877 | 0.593 | 0.847 | 2.72 | 0.87 | 69.2 |

Observations from the same run:

- Russian is the hardest language for every engine. Clean CER on Russian pages: PaddleOCR 0.0523, Surya 0.0403, Tesseract 0.0431, VLM 0.023.
- Document numbers on Russian clean pages: Tesseract 0.973, PaddleOCR 0.86, VLM 0.79, Surya 0.528.
- In the PaddleOCR + VLM combination, the vision model read 11 clean pages and 16 degraded pages.
- PaddleOCR and Tesseract agreed on a 0.49 share of clean pages. On those pages Paddle's CER was 0.019, against 0.0286 where they disagreed.
- Resources: Tesseract peaked at 68.0 MB RAM on clean pages; Surya used 2546.0 MB of additional VRAM.

## Status and limitations

- One run (2026-11-15) on synthetic pages only. The photographed set (print, photograph, match by page number) has not been run.
- The GPU engines share their cards with other running model servers, so the speed figures are indicative.
- A GPU smoke test of PaddleOCR, Surya and the vision model is still pending.
- There are no unit tests. Re-scoring the stored raw output reproduces the results table.

## Licence

The engines are third-party software with their own licences: Tesseract and PaddleOCR (Apache 2.0), Gemma 4 (Apache 2.0), and Surya (code GPL-3.0). Surya's model weights use a modified AI Pubs Open Rail-M licence that is free only for organisations under $5M in gross revenue or funding. Surya is included for comparison only.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
