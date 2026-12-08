# Monaka AI Model Repository

> **ライセンスについて（暫定）:** 現在、このリポジトリのすべてのモデルは**非商用利用に限り**、クリエイティブ・コモンズ 表示-非営利-継承（CC BY-NC-SA）で公開しています。これは一時的な措置で、今後ライセンスを変更する可能性があります。商用利用をご希望の場合は Monaka AI までお問い合わせください。

## 文節・長単位 models

WordTagging モデル（`LUW-Bunsetsu` デコーダ、最大長 4096）です。

**元モデル:** [nlp-waseda/bigbird-base-japanese](https://huggingface.co/nlp-waseda/bigbird-base-japanese)（早稲田大学による日本語 BigBird base。日本語 Wikipedia・CC-100・OSCAR で事前学習）。
元モデルは [クリエイティブ・コモンズ 表示-継承 4.0（CC BY-SA 4.0）](https://creativecommons.org/licenses/by-sa/4.0/deed.ja) で配布されています。このセクションのモデルはすべてこれをファインチューニングしたもので、現在は [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja)（非商用、暫定）で公開しています。
`cv_0`〜`cv_2`（または `_0`〜`_2`）は3分割交差検定の各foldのモデルで、個別に使うこともアンサンブルすることもできます。

### 現代語（BCCWJ）

| # | Model | 説明 | License |
|---|-------|-------------|---------|
| 1 | bccwj_core_bigbird_cv{0,1,2} | BCCWJ1 のコア（OC, OW, OY, PB, PM, PN）で学習したモデル。BCCWJ2 の長単位付与の公式モデル。 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) |
| 2 | bccwj_filtered_bccwj2_2008core_complete | フィルタリングした BCCWJ1 データと BCCWJ2（2008）のコアで学習したモデル。`cv_0`〜`cv_2` を含む。 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) |

### 古典語（CHJ）

| # | Model | 説明 | License |
|---|-------|-------------|---------|
| 3 | heian_all_bigbird | CHJ 平安時代資料（01・02）で学習したモデル。`cv_0`〜`cv_2` を含む。 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) |
| 4 | heian_waka_bigbird | 平安時代資料に八代集を加えて学習したモデル。`cv_0`〜`cv_2` を含む。 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) |
| 5 | kamakura_all_bigbird | CHJ 鎌倉時代資料（日記・説話・軍記）で学習したモデル。`cv_0`〜`cv_2` を含む。 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) |
| 6 | muromachi_all_bigbird | CHJ 室町時代資料（狂言・キリシタン資料）で学習したモデル。`cv_0`〜`cv_2` を含む。 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) |
| 7 | muromachi_KMPM_bigbird_{0,1,2} | 室町時代資料（狂言・キリシタン資料）に鎌倉説話・BCCWJ書籍（PB）・近代（明治期）データを加えて学習したモデル。 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) |

### 近代語（明治期）

| # | Model | 説明 | License |
|---|-------|-------------|---------|
| 8 | modern_KPM_bigbird | 鎌倉説話・BCCWJ書籍（PB）・CHJ収録の明六雑誌（明治期）で学習したモデル。 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) |
| 9 | modern_kamrakura_PB_modern_bigbird | `modern_KPM_bigbird` と同じデータで学習した初期のお試しリリース。 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) |

## 係り受け解析 models

文節単位の係り受け解析モデルです（`ChunkDep` モデル、attention による単語プーリング、UD の依存関係ラベル、最大長 512）。

**元モデル:** [cl-tohoku/bert-base-japanese-whole-word-masking](https://huggingface.co/cl-tohoku/bert-base-japanese-whole-word-masking)（東北大学による日本語 BERT base、whole word masking 版）。
元モデルは [クリエイティブ・コモンズ 表示-継承 3.0（CC BY-SA 3.0）](https://creativecommons.org/licenses/by-sa/3.0/deed.ja) で配布されています。以下のモデルはこれをファインチューニングしたもので、現在は [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/deed.ja)（非商用、暫定）で公開しています。

| # | Model | 説明 | License |
|---|-------|-------------|---------|
| 1 | dep_bccwj_bert_attn | UD_Japanese-BCCWJ で学習したモデル。`sd_0`〜`sd_2` は同じ分割で乱数シードを変えて学習した3モデル。 | [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/deed.ja) |
| 2 | dep_genji_bccwj_attn | 源氏物語の UD データと BCCWJ を合わせて学習した古典語向けモデル。`cv_0`〜`cv_2`（3分割交差検定）を含む。 | [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/deed.ja) |

## ONNX (int8) models

上記のモデルを、Monaka の ONNX Runtime による推論（`pip install "monaka[onnx]"`）向けに変換した CPU 用のモデルです。
元のモデルのアンサンブルの全モデルを1つの `model.onnx` にまとめ、int8 に量子化しています（MatMul の重みの動的量子化）。
`monaka export-onnx ... --int8` で作成したもので、元のモデルと同じようにモデル名で指定できます:
`monaka parse bccwj_core_bigbird_onnx_int8 今日はいい天気ですね --dep-model dep_bccwj_bert_attn_onnx_int8`。
現代語の50文で比べた結果は、係り先1か所（318中317が一致）を除いて元のモデルと同じでした。

各 ONNX モデルは元のモデルを変換したもので、元のモデルと同じライセンスで公開します。

| # | Model | 元のモデル | License |
|---|-------|-----------|---------|
| 1 | bccwj_core_bigbird_onnx_int8 | bccwj_core_bigbird_cv{0,1,2}（3つの fold のアンサンブル） | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja)（元のモデルと同じ。上記を参照） |
| 2 | dep_bccwj_bert_attn_onnx_int8 | dep_bccwj_bert_attn（`sd_0`〜`sd_2` のアンサンブル） | [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/deed.ja)（元のモデルと同じ。上記を参照） |
