## Speed

**Definitions:** seconds per page after warm-up, model load excluded. Compare only within the same hardware group.

| model | input | device | hardware | speed (s/page) |
|---|---|---|---:|---:|
| YOLOv10m | page image | GPU | RTX 4070 Ti Super | 0.013 |
| YOLOv10b | page image | GPU | RTX 4070 Ti Super | 0.021 |
| YOLOv8x | page image | GPU | RTX 4070 Ti Super | 0.023 |
| LightGBM | PDF text lines | CPU | Intel i7-14700K | 0.04 |
| VGT | PDF | GPU | RTX 4070 Ti Super | 0.34 |
| DeepDoc | PDF | CPU | Intel i7-14700K | 0.34 |
| Docling | PDF | GPU | RTX 4070 Ti Super | 0.39 |
| LightGBM | PDF text lines | CPU | Intel i7-8700 | 0.42 |
| Marker | PDF | GPU | RTX 4070 Ti Super | 0.44 |
| MinerU | PDF | GPU | RTX 4070 Ti Super | 0.60 |
| Docling | PDF | CPU | Intel i7-14700K | 0.61 |
| Nemotron 3.5 Parse (72 DPI images) | page image | GPU | RTX 4070 Ti Super | 0.97 |
| Nemotron 3.5 Parse (200 DPI images) | page image | GPU | RTX 4070 Ti Super | 2.46 |
| Docling | PDF | GPU | GTX 1070 | 0.89 |
| Marker | PDF | CPU | Intel i7-14700K | 1.04 |
| Marker | PDF | GPU | GTX 1070 | 1.09 |
| VGT | PDF | GPU | GTX 1070 | 1.75 |
| VGT | PDF | CPU | Intel i7-14700K | 7.45 |
| VGT | PDF | CPU | Intel i7-8700 | 13.5 |

**What to take from it:** the YOLO detectors are ~100× faster than the parsers because they only do layout detection. The parsers trade speed for text/tables. Nemotron is a small VLM but still far slower than the classical parsers — that is the cost of doing OCR and structure from pixels.

## GPU memory

**Definition:** peak memory during inference. It depends on batch size and input resolution.

| model | input | peak GPU memory | note |
|---|---|---:|---|
| LightGBM | PDF text lines | N/A | CPU only |
| DeepDoc | PDF | N/A | CPU only |
| YOLOv8x / 10m / 10b | page image | not measured | ONNX, layout only |
| Docling | PDF | ~1.7 GB | |
| Marker | PDF | ~3.2 GB | |
| Nemotron 3.5 Parse | page image | ~3.4 GB peak at batch 8 (about 2.2 GB at batch 1) | 2.5 GB of weights; batch 8 used |
| VGT | PDF | ~4.2 GB | |
| MinerU | PDF | ~5 GB | |

