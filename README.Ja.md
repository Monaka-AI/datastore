# Monaka AI Model Repository

## 文節・長単位 models

すべて [nlp-waseda/bigbird-base-japanese](https://huggingface.co/nlp-waseda/bigbird-base-japanese) をベースに学習したモデルです（WordTagging モデル、`LUW-Bunsetsu` デコーダ、最大長 4096）。
`cv_0`〜`cv_2`（または `_0`〜`_2`）は3分割交差検定の各foldのモデルで、個別に使うこともアンサンブルすることもできます。

### 現代語（BCCWJ）

| # | Model | 説明 | License |
|---|-------|-------------|---------|
| 1 | bccwj_core_bigbird_cv{0,1,2} | BCCWJ1 のコア（OC, OW, OY, PB, PM, PN）で学習したモデル。BCCWJ2 の長単位付与の公式モデル。 | Apache License 2.0 |
| 2 | bccwj_filtered_bccwj2_2008core_complete | フィルタリングした BCCWJ1 データと BCCWJ2（2008）のコアで学習したモデル。`cv_0`〜`cv_2` を含む。 | Apache License 2.0 |

### 古典語（CHJ）

| # | Model | 説明 | License |
|---|-------|-------------|---------|
| 3 | heian_all_bigbird | CHJ 平安時代資料（01・02）で学習したモデル。`cv_0`〜`cv_2` を含む。 | Apache License 2.0 |
| 4 | heian_waka_bigbird | 平安時代資料に八代集を加えて学習したモデル。`cv_0`〜`cv_2` を含む。 | Apache License 2.0 |
| 5 | kamakura_all_bigbird | CHJ 鎌倉時代資料（日記・説話・軍記）で学習したモデル。`cv_0`〜`cv_2` を含む。 | Apache License 2.0 |
| 6 | muromachi_all_bigbird | CHJ 室町時代資料（狂言・キリシタン資料）で学習したモデル。`cv_0`〜`cv_2` を含む。 | Apache License 2.0 |
| 7 | muromachi_KMPM_bigbird_{0,1,2} | 室町時代資料（狂言・キリシタン資料）に鎌倉説話・BCCWJ書籍（PB）・近代（明治期）データを加えて学習したモデル。 | Apache License 2.0 |

### 近代語（明治期）

| # | Model | 説明 | License |
|---|-------|-------------|---------|
| 8 | modern_KPM_bigbird | 鎌倉説話・BCCWJ書籍（PB）・CHJ収録の明六雑誌（明治期）で学習したモデル。 | Apache License 2.0 |
| 9 | modern_kamrakura_PB_modern_bigbird | `modern_KPM_bigbird` と同じデータで学習した初期のお試しリリース。 | Apache License 2.0 |
