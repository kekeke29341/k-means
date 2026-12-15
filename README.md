# SIFT 特徴の k-means 分類

2014 年の画像分類パイプラインです。SIFT を抽出して k-means で視覚単語にし、近い画像を分類します。サブモジュラ関数の実験メモが元の説明でしたが、ツリー上の処理は次のとおりです。保守していません。

## 流れ

1. `train.sh` / `extract_sift.py` — SIFT をテキストに書き出す
2. `reduction.sh` — k 個のベクトルへ圧縮する（`k-means.cpp` / `k-means.py`）
3. `classify.sh` / `exec_classify.py` — テスト画像と比較する

次元 K は学習とテストで揃えてください。

ほかに `random_forest.py`、`svm.py`、`calc_similarity.cpp` があります。コンパイル結果（`*.out`, `*.gch`）は追跡から外しました。

```bash
g++ -o k-means main.cpp
sh train.sh
```
