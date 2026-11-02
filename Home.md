# insar-unwrap-annealing Wiki

InSAR の位相アンラッピングを QUBO として定式化し、シミュレーテッドアニーリング (SA) とシミュレーテッド量子アニーリング (SQA) で解いて比較するプロジェクトの Wiki。従来手法の参照には SNAPHU を使う。実装状況とコードは [リポジトリの README](https://github.com/s-sasaki-earthsea-wizard/insar-unwrap-annealing) を参照。

## ページ一覧

- [[量子アルゴリズムで位相アンラッピングを解く意義]]: 古典的にどこまで解けているか、QUBO への写像、「量子」の中身の区別、それでも取り組む理由と主張しないこと
- [[先行研究のまとめ]]: Kelany et al. (2020)、Glatting et al. (2025)、Sekwao et al. (2026) の要約と、本プロジェクトへの示唆

## 設計判断の記録 (ADR)

- [[ADR-001-コヒーレンスによる辺重み]]: 辺重みを $\gamma_i \gamma_j$ とし、中央値で正規化する。一様重みは対照腕（2026-11-03 採択）

## 現状

初期実装の段階。ベンチマーク結果と性能値はまだない。
