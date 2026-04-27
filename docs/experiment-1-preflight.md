# 実験1開始前チェックリスト

## 目的

この文書は、`llm-rag-quality-experiments.md` に書かれた「実験1: RAG vs 全文コンテキスト投入」を始める前に、追加で決めるべき前提、仮説、データセット規模、評価観点、実験設計を整理するためのもの。

実験コードを書く前にこの内容を固定し、後から結果の解釈がぶれないようにする。

## 実験1の主目的の再確認

実験1の主目的は、同じ質問セットに対して以下の条件を比較し、回答品質と失敗原因を切り分けること。

| 条件 | 目的 |
| --- | --- |
| No Context | LLM単体の事前知識・推測による回答をベースラインとして確認する |
| Full Context | 対象文書を可能な限り全文投入した場合の上限性能と長文ノイズの影響を見る |
| RAG Top-k | 通常のRAG構成で、検索された一部コンテキストだけでどこまで答えられるかを見る |
| Oracle Context | 正解根拠だけを与え、検索失敗と生成失敗を切り分ける |

この目的は既存メモの内容と整合している。

ただし、実験1ではチャンキング戦略そのものを主対象にしない。RAG条件では、まず固定した1つのチャンキング方式と検索方式を使う。固定長チャンクとセマンティックチャンクの本格比較は実験2として分ける。

## 実験1で答えたい問い

実験1では、最低限次の問いに答える。

1. Full Context と RAG Top-k のどちらが、同じ質問セットで高い回答正解率を出すか。
2. RAG Top-k の不正解は、検索漏れによるものか、検索結果に根拠があるのに生成に失敗したものか。
3. Full Context は、全文投入によって RAG より安定するのか、それとも長文ノイズで悪化するのか。
4. Oracle Context を与えれば、モデルは正解根拠から正しく答えられるのか。
5. 品質差に対して、コストとレイテンシの差は実用上許容できるか。

## 事前に固定する前提

比較対象以外の条件はできるだけ固定する。

- 使用するLLM
- temperature
- system prompt
- 回答フォーマット
- 対象ドキュメント
- 質問セット
- RAGの検索方式
- RAGのTop-k
- RAGのチャンク方式
- Full Context の投入順序
- コンテキスト上限を超えた場合の切り詰め方
- 評価方法

特に Full Context がモデルのコンテキスト長を超える場合は、単なる全文投入ではなくなる。その場合は、投入対象を「全文」ではなく「指定した順序で上限まで詰めた長文コンテキスト」と明記する。

## 実験前に明文化する仮説

開始前に、少なくとも以下の仮説を記録しておく。

| ID | 仮説 |
| --- | --- |
| H1 | Oracle Context は RAG Top-k 以上の回答正解率になる |
| H2 | Oracle Context で不正解になる質問は、主に生成・プロンプト・問題設定に原因がある |
| H3 | RAG Top-k が不正解で Oracle Context が正解の場合、主因は検索漏れである |
| H4 | Full Context は検索漏れを避けられる一方、長文ノイズや位置効果で不正解になる場合がある |
| H5 | RAG Top-k は Full Context より低コスト・低レイテンシになるが、検索漏れにより品質が落ちる場合がある |
| H6 | No Context で正解する質問は、対象文書に依存しない一般知識問題の可能性がある |

H6に該当する質問が多い場合、評価セットがRAG評価に適していない可能性がある。

## データセット規模

既存メモでは最初の質問セットを20〜50問としている。これはパイロット実験としては妥当だが、統計的に強い結論を出すには不足しやすい。

推奨する進め方は次の2段階。

| 段階 | 質問数 | 目的 |
| --- | ---: | --- |
| Pilot | 30〜50問 | スキーマ、ログ、評価手順、失敗分類が機能するか確認する |
| Main | 120〜200問 | 条件間の差を比較し、信頼区間付きで結果を読む |

質問数の目安:

- 50問では、正解率50%付近の95%信頼区間が概算で約±14ポイントになり、差の解釈が粗い。
- 200問では、同条件の95%信頼区間が概算で約±7ポイントになり、実験結果を比較しやすくなる。
- 400問では約±5ポイントまで狭まるが、人手で gold evidence を作る負荷が大きい。

そのため、最初から200問を作るのではなく、30〜50問で評価設計を検証してから、120〜200問へ拡張する。

条件比較は同じ質問に対する paired comparison として扱う。単純な正解率だけでなく、質問ごとに「どの条件が正解したか」を保存する。集計時には、条件間の勝敗数、差分、信頼区間、必要なら McNemar 検定や bootstrap を使う。

## 評価質問の型

質問は型を分けて作る。型ごとの件数が偏ると、特定の能力だけを評価してしまう。

Pilot では各型5問程度、Main では各型20〜30問程度を目安にする。

| 型 | 内容 | 実験上の意味 |
| --- | --- | --- |
| single_evidence | 1箇所の根拠で答えられる | 検索と抽出の基本性能を見る |
| multi_evidence | 複数箇所の根拠を統合する | RAGのTop-k不足や統合能力を見る |
| condition_exception | 条件・例外・但し書きを含む | 回答の過不足と忠実性を見る |
| numeric_date | 数値、日付、上限、期間などを問う | 事実抽出の正確性を見る |
| procedure | 手順や順序を問う | 長めの根拠を保持できるか見る |
| comparison | AとBの違いを問う | 複数根拠の比較能力を見る |
| unanswerable | 文書だけでは答えられない | ハルシネーション抑制を見る |

unanswerable は必ず入れる。これがないと、根拠不足時に「不明」と答える能力を測れない。

## データセット作成で決めること

各質問には最低限、次の情報を持たせる。

```json
{
  "id": "q001",
  "question": "...",
  "question_type": "single_evidence",
  "gold_answer": "...",
  "gold_evidence": [
    {
      "doc_id": "doc_001",
      "quote": "...",
      "reason": "この記述が回答に必要"
    }
  ],
  "answerable": true
}
```

`gold_chunk_ids` はチャンク戦略によって変わるため、質問データの一次情報としては持たない。必要なら、チャンク生成後に `gold_evidence` とチャンクを突合して派生データとして作る。

## 実験パターン

最初の実験パターンは以下に限定する。

| ID | 条件 | 説明 |
| --- | --- | --- |
| no_context | No Context | 文書なしで回答させる |
| full_context | Full Context | 対象文書を可能な限り投入する |
| rag_top3 | RAG Top-3 | 検索上位3チャンクを投入する |
| rag_top5 | RAG Top-5 | 検索上位5チャンクを投入する |
| oracle_context | Oracle Context | gold evidence の根拠だけを投入する |

RAG Top-k は1つだけでも実験可能だが、Top-3とTop-5を入れると、検索結果数を増やしたときの改善とノイズ増加を見やすい。

ただし、実験1の主比較は `full_context`、`rag_top5`、`oracle_context` とする。`no_context` と `rag_top3` は補助比較として扱う。

## 評価観点と指標

### 回答品質

主指標:

- exact_or_acceptable: 正解または許容可能な回答か
- completeness: 必要条件・例外・制約を含んでいるか
- conciseness: 質問に対して過不足がないか

最初は `correct / partially_correct / incorrect` の3段階でよい。Main 実験では `0.0 / 0.5 / 1.0` に変換して集計する。

### 忠実性

主指標:

- grounded: 回答が与えたコンテキストに基づいているか
- unsupported_claim: 根拠にない断定があるか
- contradiction: 根拠と矛盾していないか

unanswerable では、文書に根拠がない場合に「不明」と答えられるかを評価する。

### 検索品質

RAG条件では、回答評価とは別に検索評価を行う。

- Recall@k
- MRR
- nDCG@k
- retrieved_gold_evidence_count

検索評価の単位は、正解チャンクIDではなく gold evidence を含むチャンクが検索されたかどうかにする。

### 実用面

各実行で以下を保存する。

- input_tokens
- output_tokens
- estimated_cost
- latency_ms
- context_tokens
- retrieved_chunk_count

品質が同程度なら、低コスト・低レイテンシの条件を高く評価する。

## 失敗分類

不正解や部分正解には、可能な範囲で失敗分類を付ける。

| 分類 | 意味 |
| --- | --- |
| retrieval_miss | 必要根拠がRAGの検索結果に含まれていない |
| context_noise | 根拠はあるが、他の文脈に影響されて誤答した |
| generation_error | 根拠はあるが、読み取りや推論を誤った |
| incomplete_answer | 条件、例外、必要要素が抜けた |
| hallucination | 根拠にない情報を断定した |
| contradiction | 根拠と矛盾する回答をした |
| unanswerable_failure | 不明と答えるべき質問で断定した |
| dataset_issue | gold answer、gold evidence、質問文に問題があった |

`dataset_issue` は重要。評価セット自体の欠陥を実験結果の失敗として扱わないために使う。

## ログとして保存するもの

各質問、各条件ごとに以下を保存する。

```json
{
  "run_id": "...",
  "question_id": "q001",
  "condition": "rag_top5",
  "model": "...",
  "temperature": 0,
  "prompt_version": "v1",
  "retrieved_chunks": [
    {
      "chunk_id": "...",
      "rank": 1,
      "score": 0.82,
      "text": "..."
    }
  ],
  "context_doc_ids": ["doc_001"],
  "answer": "...",
  "input_tokens": 1234,
  "output_tokens": 120,
  "latency_ms": 2345,
  "evaluation": {
    "answer_grade": "correct",
    "grounded": true,
    "failure_type": null
  }
}
```

prompt本文も、別ファイルまたはログ内に保存する。プロンプトを保存しないと、後から結果を再現できない。

## 実験開始前のチェックリスト

実験コードを書く前に、以下を完了させる。

- 実験1の主比較条件を固定する
- 使用するLLMを決める
- temperatureを固定する
- 対象ドキュメントを決める
- Pilot用の30〜50問を作る
- 各質問に question_type を付ける
- 各質問に gold_answer を付ける
- 各質問に gold_evidence を付ける
- unanswerable 質問を含める
- 評価ラベルを固定する
- 失敗分類を固定する
- 実験ログのJSONLスキーマを固定する
- Full Context のコンテキスト超過時の扱いを決める
- RAGのTop-kとチャンク方式を固定する

## 最初に作るべき成果物

実験1を開始する前に、最低限次を作る。

```text
datasets/
  docs/
  questions_pilot.jsonl

experiments/
  experiment_1_conditions.json

prompts/
  answer_v1.txt
  evaluate_answer_v1.txt

results/
  runs/
```

実装はこの後でよい。先にデータセット、条件定義、プロンプト、ログ形式を固定する。

## 開始基準

次の状態になったら、実験1の実装に進む。

1. Pilot用の質問が30問以上ある。
2. 各質問に gold_answer と gold_evidence がある。
3. 質問型が少なくとも5種類に分かれている。
4. unanswerable が全体の10〜20%含まれている。
5. 評価ラベルと失敗分類が固定されている。
6. 実験条件がJSONで表現できる。

この基準を満たさずに実験を始めると、結果が出ても「何が原因で差が出たのか」を判断しにくくなる。
