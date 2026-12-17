# Saved models

The compact demo includes `roberta_int8` (default), `int8` (DistilBERT), `baseline` and `baseline_int8`. Keep both RoBERTa weight parts together. The API joins them at startup.

The full package also includes the original-precision checkpoints below. You can recreate any of them by running its notebook and restarting the API.

| Notebook | Model ID |
|---|---|
| 01 | distilbert |
| 02 | bert |
| 03 | roberta |
| 04 | albert |
| 05 | electra |
| 06 | deberta |

The full package defaults to RoBERTa. Set `INTENT_MODEL` before startup to choose another installed model. Only load trusted checkpoint files.
