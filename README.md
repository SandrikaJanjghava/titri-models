# Titri models

Translation between English and Georgian for the Titri app, as ONNX files. They are in [Releases](../../releases).

## English to Georgian (release `v1`)

This is a converted copy of [tbilisi-ai-lab/english-georgian-translation](https://huggingface.co/tbilisi-ai-lab/english-georgian-translation) by Tbilisi AI Lab, revision `37f5c6925d3ab6144c2f0909074750059c024bec`. It is not made or endorsed by them.

Changes from the original:

- converted to ONNX as two files, encoder and decoder
- the source vocabulary keeps only the 87,451 pieces that English needs
- layers are quantized to 8 bits, vocabulary tables to 4 bits

| File | SHA-256 |
| --- | --- |
| `enc.onnx` | `a9921690ca2c24aae1e87c6b84cf713ecb8c8a86c5c8432283d54c8783af4885` |
| `dec.onnx` | `c2d0044cf66ea94bd49caf3f2cb9be3a9b282d9f87f7d90696be764737a6496d` |

## Georgian to English (release `v2`)

This is a converted copy of [tbilisi-ai-lab/georgian-english-translation](https://huggingface.co/tbilisi-ai-lab/georgian-english-translation) by Tbilisi AI Lab, revision `cf482de60bc927b209c8117a5b5e9e647c37642f`. It is not made or endorsed by them.

Changes from the original:

- converted to ONNX as two files, encoder and decoder
- the target vocabulary keeps only the 110,078 pieces that English needs
- encoder layers are quantized to 8 bits, decoder layers and vocabulary tables to 4 bits
- the decoder's input and output share one vocabulary table

| File | SHA-256 |
| --- | --- |
| `ka-enc.onnx` | `6df70df48a99b86611c79fc19920528dcc842e108be2197699a6696af6ea3f3b` |
| `ka-dec.onnx` | `849c1c289368304754b9b1a97cb902a812f6834ca57a55ea74dec984f2d35ce2` |

## License

Apache 2.0, see `LICENSE`. The originals build on XLM-RoBERTa base (MIT), see `THIRD_PARTY_NOTICES.txt`.
