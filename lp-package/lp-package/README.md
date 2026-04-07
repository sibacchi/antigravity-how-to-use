# LP制作テンプレート - Antigravity / Claude Code 対応版

「調査 → コピー → コーディング → レビュー」の4工程をAIエージェントで回すLP制作テンプレート。
**Antigravity版**と**Claude Code版**の2種類を同梱しており、同じLP制作フローを各プラットフォームの作法で実装している。

## 同梱パッケージ

### `antigravity/` - Antigravity版

- **Rules** (`GEMINI.md`) で常時ルールを定義
- **Workflows** (`/lp-research` 等) で工程ごとの手順を呼び出す
- **Skills** (`lf9-copywriting`) でコピーライティングのノウハウを参照
- 1ワークスペース内で工程を順番に進める
- 各工程の境目で必ず停止し、人間がレビューを挟む

### `claude-code/` - Claude Code版

- **CLAUDE.md** でプロジェクトルールを定義
- **Subagents** (`lp-researcher` 等) が独立コンテキストで動く
- **Slash Commands** (`/lp-research` 等) で委譲を呼び出す
- **Skills** はAntigravity版と同じものを共有
- 工程ごとにモデル（Opus / Sonnet）と権限を最適化

## どちらを使うべきか

| ケース | 推奨 |
|---|---|
| 各工程で壁打ちしながら詰めたい | **Antigravity版** |
| 全工程を一気に自動で回したい | **Claude Code版** |
| メインのコンテキストを汚したくない | **Claude Code版** |
| 工程ごとにモデルを変えたい | **Claude Code版** |
| ブラウザでの確認を頻繁に行いたい | **Antigravity版** |
| 権限分離で安全設計したい | **Claude Code版** |

両方試して、自分の進め方に合う方を採用するのが一番。
ノウハウ本体（`lf9-copywriting` skill）は両方で同じファイルなので、移行コストは低い。

## 共通の設計思想

両パッケージで貫いている設計原則:

### 1. 工程の停止

各工程の終わりで**必ず停止する**。
エージェントが暴走して全工程を一気に進めることを防ぐ。
Koshiさんの「考える人」ロール（診断と設計に集中、実装と感情サポートは委譲）に最適化。

### 2. ファイル経由の引き継ぎ

工程をまたぐ情報伝達は**会話履歴ではなくファイル経由**で行う。
理由は2つ:

- コンテキストが切れても再開できる
- Claude Code版では各サブエージェントが独立コンテキストで動くため、ファイルが唯一の引き継ぎ手段になる

### 3. ノウハウのSkill化

LF9のフレームワークなど、再利用可能な専門知識は**Skill**に集約する。
WorkflowsやSubagentからは「Skillを参照しろ」と書くだけ。
ノウハウを更新したいときに、呼び出し側を触らずに済む（DRY原則）。

### 4. レビュアーの独立性

レビュー工程は**書き込み権限を持たない**設計。
Antigravity版では「書き換え禁止」をワークフロー内で明示し、
Claude Code版では`tools: Read, Grep`で機械的に制限している。
これによりレビュアーが批評家としての独立性を保てる。

## 想定ユースケース

- 英会話スクール向けLP制作
- AI consultingサービスのLP制作
- リベシティのオフ会告知LP
- 単発講座の集客LP
- メルマガ登録ページ

汎用的に作っているので、商材を問わず使える。
ただし、特定業界（英語教育など）に特化したい場合は `GEMINI.md` / `CLAUDE.md` を編集すると精度が上がる。

## 拡張のヒント

### Skill追加

`lf9-copywriting` 以外にも、コピーライティングのノウハウをSkill化できる:

- `pasona-structure` - PASONA法則の詳細
- `ogp-design` - OGP画像設計のベストプラクティス
- `accessibility-checklist` - アクセシビリティチェック項目

### Workflow / Subagent追加

5番目以降の工程を追加することも可能:

- `/lp-deploy` - Vercel/Netlifyへのデプロイ
- `/lp-ab-test` - A/Bテスト用の派生バージョン作成
- `/lp-localize` - 多言語対応版の生成

### モデルの再調整（Claude Code版）

Opus配分を増やすと品質は上がるがコストも上がる。
予算に応じて `lp-coder` を Sonnet → Haiku に下げることも検討可能。
逆に重要案件では `lp-researcher` も Opus に上げると深い洞察が得られる。
