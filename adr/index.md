<!-- このファイルは自動生成です。手で編集せず `node scripts/gen-okf-index` で再生成してください。 -->

# 目次

## ドキュメント

* [意思決定の記録（ADR）](./README.md) - リポジトリの構成・方針・分類に関する意思決定（ADR）を収録するディレクトリ。

## サブディレクトリ

* [タイプを L1〜L4 の通し番号で階層化しない](./20260602-no-layer-numbering/) - 4タイプを L1〜L4 の1本の軸に並べる階層化を検討し、並列の4分類を維持して却下した記録。
* [収録の受け入れ要件を定め、対象外は却下リストに記録する](./20260604-admission-criteria/) - 収録の受け入れ要件を docs/taxonomy.md に明文化し、対象外は reject として docs/out-of-scope.md に記録する運用を定める。
* [思考の4タイプをトップ直下にフラットに置く（thinking/ でまとめない）](./20260604-flat-directory-structure/) - 4タイプのディレクトリはトップ直下にフラットに置き、thinking/ などの親ディレクトリでの階層化は採用しないと定める。
* [2グループの絵文字を確定する（レンズ=🔍 / プロセス=⚙️）](./20260604-group-emoji/) - 2グループの絵文字をレンズ=🔍・プロセス=⚙️ に確定する。
* [思考ツールを「レンズ系（1）」と「プロセス系（3）」に大別する](./20260604-lens-vs-process-grouping/) - 思考ツールの最上位の切れ目を「1 対 3」とし、レンズ系・プロセス系の2つの中間カテゴリ（グループ）を置くと定める。
* [項目追加の手順・テンプレートはスキルを正本とする](./20260604-procedure-in-skill/) - 項目追加の手順・テンプレートの正本をスキル add-thinking-concept の1か所に集約し、CLAUDE.md からはポインタで参照する。
* [詳細ファイルに「似ている用語との違い」節を追加する](./20260604-similar-terms-section/) - 詳細ファイルのテンプレートに「似ている用語との違い」節を新設し、混同しやすい概念との切り分けを書くと定める。
* [トップ README の一覧を単一テーブルに統合する](./20260604-single-table-index/) - トップ README の一覧を、絵文字付きのジャンル列を持つ1つの統合テーブルにまとめる。
* [思考ツールの階層の呼称をカタカナ英語で揃える（総称＝思考ツール／グループ／タイプ）](./20260604-tier-terminology/) - 思考の知識の階層の呼称を「思考ツール（総称）／グループ（中間）／タイプ（最小）」の3段で確定する。
* [4タイプの判別絵文字を確定する（思考法=🌊 / 思考術=⚡）](./20260604-type-emoji/) - 4タイプの判別絵文字を 🧠 メンタルモデル・🧩 思考フレームワーク・🌊 思考法・⚡ 思考術 に確定する。
* [4タイプを束ねる総称を「思考ツール（thinking tools）」とする](./20260604-umbrella-term-thinking-tools/) - 4タイプを束ねる中間概念の総称を「思考ツール（thinking tools）」とし、リポジトリ全体の総称 thinking と役割を分ける。
* [項目名は特定出典の造語より一般的・確立した呼称を優先する](./20260608-prefer-established-general-naming/) - 項目の命名は特定の著者・一冊の本の造語より、その分野で一般的・確立した呼称を優先し、出典は単一に依存しないと定める。
* [CHANGELOG.md と GitHub Releases を併用する](./20260713-adopt-changelog-and-github-releases/) - 利用者向けの概要は CHANGELOG.md、PR 単位の詳細は GitHub Releases に分けて変更を公開する。
* [ナレッジ管理フォーマットに OKF-AT を採用する](./20260713-adopt-okf-at-knowledge-format/) - OKF v0.1 をベースにした独自プロファイル OKF-AT を定義し、リポジトリ全体のナレッジ管理フォーマットとして採用する。
* [思考ツールに不変の通し番号 ID を付ける](./20260713-adopt-thinking-ids/) - 思考ツールの詳細ファイルに AT-0001 から始まる不変の通し番号 ID を付け、一覧と CI で維持する。
* [OKF の目次 index.md をツールで自動生成する](./20260713-generate-okf-index/) - OKF の予約ファイル index.md を scripts/gen-okf-index で全ディレクトリに自動生成し、CI で最新かを検査する運用を定める。
* [関連セクションのリンクを Markdown リンクに統一する](./20260713-markdown-links-for-related-sections/) - 詳細ファイルの関連付けに使っていた wikilink（[[スラッグ]]）を廃止し、参照元からの相対パスの Markdown リンクに統一する。
* [詳細ファイルに任意の「図解」節を設け、mermaid で図示する](./20260713-optional-diagram-section/) - 構造そのものが図的な項目に限り、定義の直後に mermaid の図解節を置く。全項目必須にはしない。
* [README の一覧列挙は index.md に委ねる（トップ README を除く）](./20260713-readme-delegates-listing-to-index/) - README.md には配下の一覧を列挙せず index.md へのリンクを置き、コアコンテンツであるトップ README の一覧だけを手書きで維持すると定める。
* [手書き文書には規則だけを書き、実体の列挙は index.md に委ねる](./20260713-rules-not-inventory/) - CLAUDE.md・トップ README の「ディレクトリ構成」節から増減する実体の列挙を除き、配置の規則だけを書くと定める。
* [4タイプのディレクトリ名を thinking- prefix で統一する](./20260713-thinking-prefix-for-type-directories/) - メインコンテンツの4タイプを一覧で判別できるよう、ディレクトリ名を thinking- prefix で統一すると定めた記録。
* [英語名など多言語の正式名を frontmatter の titles で管理する](./20260713-titles-frontmatter-for-multilingual-names/) - 多言語の正式名を frontmatter の拡張フィールド titles（言語コード→名称のマップ）で管理し、トップ README の一覧に英語名を併記する。
* [外部リストからの一括輸入は候補台帳で管理し、却下はパターン単位で集約する](./20260826-bulk-import-from-external-lists/) - 外部の awesome リストから思考ツールを一括輸入するとき、判定の途中経過を docs/import-candidates.md で管理し、機械的な却下は却下パターン単位で out-of-scope.md に集約する運用を定める。
