**Data**: [benchmark_segmentation](https://github.com/huridocs/pdf-labeled-data/tree/main/labeled_data/benchmark_segmentation) dataset in [pdf_labeled_data](https://github.com/huridocs/pdf-labeled-data) repo.

**What this measures:** each model receives a document and returns layout blocks — a box plus a class label (`Text`, `Section header`, `Table`, …). We compare those boxes against human-labelled blocks from 19 documents (788 pages, 5.7k scored blocks out of 9.3k labelled). A block counts as correct if a predicted box overlaps it and the class matches. Two equivalences are allowed: `Title` = `Section header`, and `List item` is accepted for `Text`.

| model | input | outputs | labels | not found | wrong segmentation | wrong token type | mistakes | accuracy |
|---|---|---|---:|---:|---:|---:|---:|---:|
| VGT | PDF | boxes + text | 5,720 | 137 | 5 | 119 | 261 | **95.44** |
| Marker | PDF | boxes + text | 5,718 | 191 | 17 | 179 | 387 | 93.23 |
| Marker + Llama 3.1 | PDF | boxes + text | 5,717 | 194 | 16 | 181 | 391 | 93.16 |
| Marker + Aya Expanse | PDF | boxes + text | 5,717 | 198 | 17 | 186 | 401 | 92.99 |
| Marker + Phi-4 | PDF | boxes + text | 5,607 | 196 | 17 | 184 | 397 | 92.92 |
| MinerU | PDF | boxes + text | 5,721 | 252 | 9 | 173 | 434 | 92.41 |
| Docling | PDF | boxes + text | 5,732 | 269 | 37 | 213 | 519 | 90.95 |
| YOLOv8x | page image | boxes only | 5,797 | 253 | 27 | 286 | 566 | 90.24 |
| Nemotron 3.5 Parse (200 DPI) | page image | boxes + text | 5,726 | 280 | 14 | 268 | 562 | 90.19 |
| YOLOv10b | page image | boxes only | 5,810 | 290 | 32 | 249 | 571 | 90.17 |
| Aryn AI | PDF | boxes + text | 5,720 | 332 | 13 | 234 | 579 | 89.88 |
| YOLOv10m | page image | boxes only | 5,833 | 268 | 34 | 290 | 592 | 89.85 |
| LightGBM | PDF text lines | class per line | 5,733 | 413 | 50 | 416 | 879 | 84.67 |
| DeepDoc | PDF | boxes + text | 6,166 | 660 | 189 | 308 | 1,157 | 81.24 |

**Column meanings:**

- **input** - what the tool receives at pipeline level. `page image` = it only accepts a rendered page; `PDF` = it receives the PDF and internally uses the text layer and/or rendered images. Most PDF tools are hybrid, so `PDF` doesn't mean "text only".
- **outputs** - what the tool returns. `boxes only` = no text; `class per line` = it labels existing PDF lines rather than detecting new boxes.
- **labels** - how many ground-truth blocks were actually compared for that model. This differs slightly between rows because of how the scoring script handles blocks overlapped by a single box. Compare **accuracy**, not raw counts.
- **not found** - labelled blocks the model did not cover with an acceptable box.
- **wrong segmentation** - predicted boxes that don't line up with a labelled block.
- **wrong token type** - the box is in the right place but the class is wrong (e.g. a paragraph predicted as `Section header`).
- **mistakes** - the sum of the three error columns.
- **accuracy** - `(labels - mistakes) / labels`.


**What to take from it:**

- **VGT is the strongest on this task** (95.4%).
- **Marker is next (~93.2%)**. Adding small local LLMs (Llama 3.1, Aya Expanse, Phi-4) changes the result by less than 0.4 points — that's noise, so "no measurable improvement" is the fair claim.
- **Docling is ~91%**
- **Nemotron 3.5 Parse is ~90.2% at 200 DPI**, level with YOLOv8x. Its 72 DPI run scores 90.85%, but treat that as the same result, not better quality: at higher resolution it calls more numbered subheadings `Section header`, while this dataset labels those as `Text`. It is a full parser (text, tables, page furniture) rather than a layout detector, and it is much slower (see below).
- **YOLOv8x / 10m / 10b are layout-only detectors**, yet they sit in the same accuracy range as the full parsers while being roughly 100× faster.
- **LightGBM and DeepDoc** are CPU-only options and score lower.

**Caveat:** differences under ~1 point are noise; 2–3 points are meaningful. This benchmark only grades `Text` vs `Section header` blocks and ignores the other labels (footnotes, tables, pictures, captions, page headers/footers, formulas, list items). It also ignores text quality. It is a layout-block ranking, not an overall parser ranking.

