---
type: note
title: 輸入候補の台帳
description: "外部の awesome リストを輸入元として洗い出した思考ツール候補と、その受け入れ判定・収録状態の記録。"
timestamp: 2026-08-26T12:00:00+09:00
tags: [分類, 輸入, 運用ルール]
---

# 輸入候補の台帳

外部の awesome リストから洗い出した思考ツール候補と、その判定結果を記録します。
運用の経緯は [ADR: 外部リストからの一括輸入は候補台帳で管理し、却下はパターン単位で集約する](../adr/20260826-bulk-import-from-external-lists/README.md) を参照してください。

判定の基準は [`taxonomy.md`「収録の前提」](./taxonomy.md) が正本です。
このファイルは基準を持たず、基準を適用した結果だけを持ちます。

輸入するのは概念であって、輸入元の文面ではありません。
本文はスキル `add-thinking-concept` のテンプレートで日本語に書き起こし、出典は輸入元とは別に確認します。

## 輸入元

### Tier A：ほぼそのまま候補になる

1概念1ファイルの構成で、粒度がこのリポジトリと近いソースです。

| ソースキー | リポジトリ | 件数 | 中身 |
| --- | --- | --- | --- |
| `untools` | [Levix/untools.co](https://github.com/Levix/untools.co) | 22 | untools.co のミラー。意思決定・問題解決・システム思考・コミュニケーションの思考ツール |
| `cc-skills` | [tjboudreaux/cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills) | 28 | OODA・プレモーテム・Cynefin・制約理論・TRIZ・via negativa・steel-manning など |

### Tier B：件数は多いが選別が要る

思考ツールと領域知識が同じ一覧に混在するソースです。

| ソースキー | リポジトリ | 規模 | 選別が要る理由 |
| --- | --- | --- | --- |
| `concepts` | [lukasz-madon/awesome-concepts](https://github.com/lukasz-madon/awesome-concepts) | 100+ | Moore の法則などの領域知識と、SOLID・DRY などの設計原則が大半を占める |
| `aml` | [AdrienLemaire/awesome-mental-models](https://github.com/AdrienLemaire/awesome-mental-models) | 120+ | 半減期・優先株・臨界質量のような領域知識が多く混ざる |
| `reasoning` | [dvdarkin/reasoning-tools](https://github.com/dvdarkin/reasoning-tools) | 500+ | 32ドメインの reasoning primitive。粒度が細かく、既存項目への吸収と新規収録の切り分けが要る |
| `machinarii` | [machinarii/awesome-mental-models](https://github.com/machinarii/awesome-mental-models) | 249 | 中身は未調査 |
| `model-thinking` | [kcchien/model-thinking](https://github.com/kcchien/model-thinking) | 200+ | 中身は未調査 |

### Tier C：輸入元にしない

| リポジトリ | 外す理由 |
| --- | --- |
| [iamwilhelm/awesome-thinking-tools](https://github.com/iamwilhelm/awesome-thinking-tools) | Bret Victor らの記事と思考支援ソフトウェアのリンク集で、思考ツールそのものを列挙していない |

## 候補一覧

各列の意味は次のとおりです。

| 列 | 内容 |
| --- | --- |
| ソース | 上の「輸入元」のソースキー。複数のソースに出てくる概念は、最初に見つけたソースを書き、残りを併記する |
| 原語名 | 輸入元での呼称 |
| 日本語名 | 収録するときの日本語タイトル。判定が却下なら `—` |
| 判定 | `採用` / `却下` / `別名` のいずれか。`別名` は既存項目の言い換えで、既存項目の `aliases` に足すもの |
| タイプ | 🧠 メンタルモデル / 🧩 思考フレームワーク / 🌊 思考法 / ⚡ 思考術。採用のときだけ埋める |
| 状態 | `未着手` / `収録済み AT-XXXX` / 却下・別名なら対応の内容 |

判定が `却下` の行は、却下理由の種類を状態列に書きます。
同じ理由の行がまとまった時点で、その理由を [`out-of-scope.md`](./out-of-scope.md) にパターン1行として集約します。

| ソース | 原語名 | 日本語名 | 判定 | タイプ | 状態 |
| --- | --- | --- | --- | --- | --- |

候補の抽出はこれからです。
Tier A から着手し、判定した分をこの表に追記していきます。

[← トップの一覧へ戻る](../README.md)
