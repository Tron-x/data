# Pangu Omni v2 Toy Multimodal SFT Data

Small local smoke dataset used by VeOmni Pangu Omni v2 8-card multimodal SFT tests.

## Files

- `train.jsonl`: 14 conversation-format samples with `source: pangu_mm_sft_v1`.
- `images/`: OCR image snippets referenced by the image samples.
- `audios/`: audio snippets referenced by the audio samples.

The JSONL uses paths relative to this directory, so it can be used directly as a
VeOmni `data.train_path` when this directory is available on every training node.

Example VeOmni config field:

```yaml
data:
  train_path: /path/to/pangu_mm_toy
  data_type: conversation
  source_name: pangu_mm_sft_v1
```
