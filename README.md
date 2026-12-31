# Titri models

English to Georgian translation for the Titri app, as ONNX files. They are in [Releases](../../releases).

This is a converted copy of [tbilisi-ai-lab/english-georgian-translation](https://huggingface.co/tbilisi-ai-lab/english-georgian-translation) by Tbilisi AI Lab, revision `37f5c6925d3ab6144c2f0909074750059c024bec`. It is not made or endorsed by them.

Changes from the original:

- converted to ONNX as two files, encoder and decoder
- the source vocabulary keeps only the 87,451 pieces that English needs
- layers are quantized to 8 bits, vocabulary tables to 4 bits

| File | SHA-256 |
| --- | --- |
| `enc.onnx` | `a9921690ca2c24aae1e87c6b84cf713ecb8c8a86c5c8432283d54c8783af4885` |
| `dec.onnx` | `c2d0044cf66ea94bd49caf3f2cb9be3a9b282d9f87f7d90696be764737a6496d` |

License: Apache 2.0, see `LICENSE`. The original builds on XLM-RoBERTa base (MIT), see `THIRD_PARTY_NOTICES.txt`.
