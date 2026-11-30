# LLM講座2 2026 最終課題（日本語 Wikipedia RAG）

最終提出：`submission/rag_run046.ipynb`（本番スコア 0.68106）。

配布の標準コード（`rag_baseline.ipynb`）から、検索部分と生成のパラメーター（モデル・`answer_prompt`）を変更しています。生成のコードそのものは変えていません。すべてのノートブックは Google Colab で実行しました。セルの出力は消してあります。

## 使用モデル（Hugging Face、非公開）

| 役割 | モデル | ベース |
|---|---|---|
| 回答の生成 | `Taaaaa228888/qwen3.5-0.8b-rag-sft026-t50` | Qwen/Qwen3.5-0.8B |
| 橋渡しの名前を書く（検索段階のみ） | `Taaaaa228888/qwen3.5-0.8b-rag-mhq003-ep2` | Qwen/Qwen3.5-0.8B |
| リランキング | `Taaaaa228888/ruri-v3-reranker-310m-rag-rr003` | Ruri v3 Reranker 310m |
| 密ベクトル検索 | Ruri v3 310m（学習なし） | |

## フォルダ

### `submission/`：提出時に使った検索・推論コード

| ファイル | 中身 |
|---|---|
| `rag_run046.ipynb` | BM25＋Ruri → RRF → rr003、たどる記事、比べる問題の A・B の資料、1段目の資料と mhq003 による橋渡しの資料、質問の形ごとの規則、sft026_t50 による回答生成 |

### `training/`：学習用コード（実行した順）

学習データ・中間モデルは Google Drive の作業フォルダ（`LLM講座最終コンペ_work/`）に保存し、後のノートブックはそれを読みます。

**回答モデル sft026_t50**（`training/answer_model/`）

| 順 | ファイル | 作ったもの |
|---|---|---|
| 1 | `rag_train001.ipynb` | 基本の学習データ data001（JEMHopQA・NIILC・auto-wiki-qa・JSQuAD） |
| 2 | `rag_train007.ipynb` | 比べる問題の合成（質問文は Qwen3.5-0.8B）＋ sft007 |
| 3 | `rag_train014.ipynb` | data014（混ぜる問題と、紛らわしい資料の候補） |
| 4 | `rag_train015.ipynb` | sft015（紛らわしい資料入りの2段階の問題） |
| 5 | `rag_interp_sft015.ipynb` | sft015_t25 = sft007 ＋ 0.25 ×（sft015 − sft007） |
| 6 | `rag_compose001.ipynb` | 質問2つを機械的に組み合わせた2段階の問題 compose001 |
| 7 | `rag_train021.ipynb` | sft021、sft021_p25 = sft015_t25 ＋ 0.25 ×（sft021 − sft007） |
| 8 | `rag_compose002.ipynb` | 組み合わせた2段階の問題 compose002 |
| 9 | `rag_train022.ipynb` | data022（sft026 の問題と正解の元） |
| 10 | `rag_ctx026.ipynb` | data022 の問題に本番と同じ並びの資料を付ける（mhq003・rr003 を使用） |
| 11 | `rag_train026.ipynb` | sft026、sft026_t50 = sft021_p25 ＋ 0.50 ×（sft026 − sft021_p25） |

**リランカー rr003**（`training/reranker/`）

| 順 | ファイル | 作ったもの |
|---|---|---|
| 1 | `rag_train005.ipynb` | data005（rr003 の学習に使う質問と検索結果） |
| 2 | `rag_train006.ipynb` | sft006（有用性ラベルを測る回答モデル） |
| 3 | `rag_rerank003_v2.ipynb` | rr003（sft006 が資料1件だけで正解を出す確率を教師にして学習） |

**検索用 Qwen mhq003_ep2**（`training/bridge_qwen/`）

| 順 | ファイル | 作ったもの |
|---|---|---|
| 1 | `rag_mh002.ipynb` | mhdata002（JEMHopQA・NIILC の rr003 の検索結果） |
| 2 | `rag_mh003.ipynb` | mhq003（2エポック目を採用） |

## 学習の設定（主なもの）

- 回答モデル・mhq003：LoRA（r=16、α=32、dropout 0.05）、最大長 8192。学習率は初回 1e-4（3エポック）、追加学習 5e-5（2エポック）
- rr003：全パラメーター、学習率 5e-6、1エポック、損失は有用性の分布との KL

## ルール上の注意

- 本番の質問は学習・データ作成・設定の調整に使っていません
- 学習データの選別は、機械的な規則と、使用可能モデル（Qwen3.5-0.8B とその自作の派生モデル）の出力だけで行っています
- 手元の評価用に取り分けた問題は学習データから除いています
