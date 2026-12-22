# Korean ONNX INT8 Model Packs

Uncompressed (`ZIP_STORED`) ONNX INT8 model packs for on-device Korean NLP.

## Release v1

| Asset | Archive contents (root) | Archive size |
|---|---|---|
| [`kure.zip`](https://github.com/bwq100400/ko-onnx-packs/releases/download/v1/kure.zip) | `model.onnx`, `tokenizer.json` | 585,534,677 B |
| [`nli.zip`](https://github.com/bwq100400/ko-onnx-packs/releases/download/v1/nli.zip) | `model_int8.onnx`, `tokenizer.json` | 112,647,271 B |
| [`kote.zip`](https://github.com/bwq100400/ko-onnx-packs/releases/download/v1/kote.zip) | `model_int8.onnx`, `tokenizer.json` | 126,906,801 B |

Each archive contains only the ONNX model and its tokenizer at the archive root;
`config.json` is not included. Archives are stored without compression so the model
file can be extracted without inflating.

## Models

### `kure.zip` — Korean text embeddings (KURE-v1, ONNX INT8)

- Upstream: [nlpai-lab/KURE-v1](https://huggingface.co/nlpai-lab/KURE-v1) (MIT)
- ONNX INT8 export: [LaraAI-Labs/KURE-v1-onnx-int8](https://huggingface.co/LaraAI-Labs/KURE-v1-onnx-int8) (MIT)
- Files: `model.onnx` (568,451,402 B), `tokenizer.json` (17,083,053 B)
- Graph: XLM-RoBERTa, opset 17; inputs `input_ids`, `attention_mask`; output
  `last_hidden_state` `[batch, seq, 1024]` (masked mean pooling and L2 normalization
  are applied downstream).

### `nli.zip` — Korean natural language inference

- Upstream: [Huffon/klue-roberta-base-nli](https://huggingface.co/Huffon/klue-roberta-base-nli)
  (fine-tuned from [klue/roberta-base](https://huggingface.co/klue/roberta-base));
  the upstream model card declares no license.
- Files: `model_int8.onnx` (112,152,179 B), `tokenizer.json` (494,860 B)
- Graph: RoBERTa sequence classification; labels `ENTAILMENT`, `NEUTRAL`, `CONTRADICTION`.

### `kote.zip` — Korean emotion classification (KOTE)

- Upstream: [searle-j/kote_for_easygoing_people](https://huggingface.co/searle-j/kote_for_easygoing_people)
  (MIT; fine-tuned from [beomi/KcELECTRA-base](https://huggingface.co/beomi/KcELECTRA-base))
- Files: `model_int8.onnx` (126,118,521 B), `tokenizer.json` (788,048 B)
- Graph: ELECTRA sequence classification; 44 emotion labels (see the upstream model card).

## Licenses

Each model retains the license of its upstream source listed above.
