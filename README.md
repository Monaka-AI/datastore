# Monaka AI Model Repository

## Bunsetsu, LUW models

All models are trained from [nlp-waseda/bigbird-base-japanese](https://huggingface.co/nlp-waseda/bigbird-base-japanese) (WordTagging model with the `LUW-Bunsetsu` decoder, max length 4096).
Models with `cv_0` / `cv_1` / `cv_2` (or `_0` / `_1` / `_2`) are the three folds of a 3-fold cross-validation; they can be used individually or as an ensemble.

### Contemporary Japanese (BCCWJ)

| # | Model | Description | License |
|---|-------|-------------|---------|
| 1 | bccwj_core_bigbird_cv{0,1,2} | Trained on BCCWJ1 core data (OC, OW, OY, PB, PM, PN). BCCWJ2 official model. | Apache License 2.0 |
| 2 | bccwj_filtered_bccwj2_2008core_complete | Trained on filtered BCCWJ1 data and BCCWJ2 (2008) core data. Contains `cv_0`–`cv_2`. | Apache License 2.0 |

### Historical Japanese (CHJ)

| # | Model | Description | License |
|---|-------|-------------|---------|
| 3 | heian_all_bigbird | Trained on CHJ Heian-period data (subsets 01 and 02). Contains `cv_0`–`cv_2`. | Apache License 2.0 |
| 4 | heian_waka_bigbird | Trained on Heian-period data plus the Hachidaishū (Eight Imperial Waka Anthologies). Contains `cv_0`–`cv_2`. | Apache License 2.0 |
| 5 | kamakura_all_bigbird | Trained on CHJ Kamakura-period data (diaries, setsuwa, war tales). Contains `cv_0`–`cv_2`. | Apache License 2.0 |
| 6 | muromachi_all_bigbird | Trained on CHJ Muromachi-period data (Kyōgen and Kirishitan materials). Contains `cv_0`–`cv_2`. | Apache License 2.0 |
| 7 | muromachi_KMPM_bigbird_{0,1,2} | Trained on Muromachi-period data (Kyōgen, Kirishitan) plus Kamakura setsuwa, BCCWJ books (PB) and modern (Meiji) data. | Apache License 2.0 |

### Modern Japanese (Meiji period)

| # | Model | Description | License |
|---|-------|-------------|---------|
| 8 | modern_KPM_bigbird | Trained on Kamakura setsuwa, BCCWJ books (PB) and CHJ Meiroku-zasshi (Meiji period). | Apache License 2.0 |
| 9 | modern_kamrakura_PB_modern_bigbird | Earlier sample release trained on the same data as `modern_KPM_bigbird`. | Apache License 2.0 |
