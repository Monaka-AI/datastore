# Monaka AI Model Repository

> **License notice (temporary):** All models in this repository are currently released for **non-commercial use only**, under Creative Commons Attribution-NonCommercial-ShareAlike (CC BY-NC-SA). This is a temporary measure and the license may be changed in the future. For commercial use, please contact Monaka AI.

## Bunsetsu, LUW models

WordTagging models with the `LUW-Bunsetsu` decoder (max length 4096).

**Base model:** [nlp-waseda/bigbird-base-japanese](https://huggingface.co/nlp-waseda/bigbird-base-japanese) (Japanese BigBird base by Waseda University, pretrained on Japanese Wikipedia, CC-100 and OSCAR).
The base model is distributed under the [Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) license. All models in this section are fine-tuned from it, and are currently released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (non-commercial, temporary).
Models with `cv_0` / `cv_1` / `cv_2` (or `_0` / `_1` / `_2`) are the three folds of a 3-fold cross-validation; they can be used individually or as an ensemble.

### Contemporary Japanese (BCCWJ)

| # | Model | Description | License |
|---|-------|-------------|---------|
| 1 | bccwj_core_bigbird_cv{0,1,2} | Trained on BCCWJ1 core data (OC, OW, OY, PB, PM, PN). BCCWJ2 official model. | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
| 2 | bccwj_filtered_bccwj2_2008core_complete | Trained on filtered BCCWJ1 data and BCCWJ2 (2008) core data. Contains `cv_0`–`cv_2`. | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |

### Historical Japanese (CHJ)

| # | Model | Description | License |
|---|-------|-------------|---------|
| 3 | heian_all_bigbird | Trained on CHJ Heian-period data (subsets 01 and 02). Contains `cv_0`–`cv_2`. | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
| 4 | heian_waka_bigbird | Trained on Heian-period data plus the Hachidaishū (Eight Imperial Waka Anthologies). Contains `cv_0`–`cv_2`. | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
| 5 | kamakura_all_bigbird | Trained on CHJ Kamakura-period data (diaries, setsuwa, war tales). Contains `cv_0`–`cv_2`. | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
| 6 | muromachi_all_bigbird | Trained on CHJ Muromachi-period data (Kyōgen and Kirishitan materials). Contains `cv_0`–`cv_2`. | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
| 7 | muromachi_KMPM_bigbird_{0,1,2} | Trained on Muromachi-period data (Kyōgen, Kirishitan) plus Kamakura setsuwa, BCCWJ books (PB) and modern (Meiji) data. | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |

### Modern Japanese (Meiji period)

| # | Model | Description | License |
|---|-------|-------------|---------|
| 8 | modern_KPM_bigbird | Trained on Kamakura setsuwa, BCCWJ books (PB) and CHJ Meiroku-zasshi (Meiji period). | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
| 9 | modern_kamrakura_PB_modern_bigbird | Earlier sample release trained on the same data as `modern_KPM_bigbird`. | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |

## Dependency parsing models

Bunsetsu-based dependency parsers (`ChunkDep` model) with attention word pooling and UD dependency relation labels (max length 512).

**Base model:** [cl-tohoku/bert-base-japanese-whole-word-masking](https://huggingface.co/cl-tohoku/bert-base-japanese-whole-word-masking) (BERT base Japanese, whole word masking, by Tohoku University).
The base model is distributed under the [Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/) license. The models below are fine-tuned from it, and are currently released under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) (non-commercial, temporary).

| # | Model | Description | License |
|---|-------|-------------|---------|
| 1 | dep_bccwj_bert_attn | Trained on UD_Japanese-BCCWJ. `sd_0`–`sd_2` are three models trained on the same split with different random seeds. | [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) |
| 2 | dep_genji_bccwj_attn | Trained on The Tale of Genji (UD) together with BCCWJ, for Classical Japanese. Contains `cv_0`–`cv_2` (3-fold cross-validation). | [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) |

## ONNX (int8) models

CPU-oriented versions of the models above, for Monaka's ONNX Runtime backend (`pip install "monaka[onnx]"`).
Each archive contains all members of the source ensemble in a single `model.onnx`, quantized to int8 (dynamic quantization of MatMul weights).
They were created with `monaka export-onnx ... --int8`, and can be used by name in the same way as the source models:
`monaka parse bccwj_core_bigbird_onnx_int8 今日はいい天気ですね --dep-model dep_bccwj_bert_attn_onnx_int8`.
On 50 contemporary Japanese sentences, the results were identical to the source models except for one dependency head (317 of 318).

Each ONNX model is a converted form of its source model and is distributed under the same license as the source model.

| # | Model | Source model | License |
|---|-------|--------------|---------|
| 1 | bccwj_core_bigbird_onnx_int8 | bccwj_core_bigbird_cv{0,1,2} (ensemble of the three folds) | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (same as the source model, see above) |
| 2 | dep_bccwj_bert_attn_onnx_int8 | dep_bccwj_bert_attn (ensemble of `sd_0`–`sd_2`) | [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) (same as the source model, see above) |
