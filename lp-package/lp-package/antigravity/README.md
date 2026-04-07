# Antigravity LP制作パッケージ

Antigravityで「調査 → コピー → コーディング → レビュー」の4工程をワークフロー化したLP制作テンプレート。

## 構成

```
my-lp-project/
├── GEMINI.md                          ← Rules（常時ON）
├── .agent/
│   ├── workflows/                     ← Workflows（/で呼び出す）
│   │   ├── lp-research.md
│   │   ├── lp-copywriting.md
│   │   ├── lp-coding.md
│   │   └── lp-review.md
│   └── skills/                        ← Skills（意味検索でロード）
│       └── lf9-copywriting/
│           └── SKILL.md
├── 01_research/                       ← 調査結果（自動生成）
├── 02_copy/                           ← コピー案（自動生成）
├── 03_build/                          ← 実装物（自動生成）
└── 04_review/                         ← レビュー記録（自動生成）
```

## セットアップ

1. このパッケージの中身を新しいAntigravityワークスペースのルートにコピー
2. `01_research/`〜`04_review/` の空ディレクトリを作成（または初回ワークフロー実行時に自動作成される）
3. Antigravityでワークスペースを開く

## 使い方

Agent Manager のチャットで順番にワークフローを呼び出す:

```
/lp-research      → ヒアリング→競合調査→ペルソナ作成（停止）
/lp-copywriting   → コピー作成（停止）
/lp-coding        → HTML実装（停止）
/lp-review        → 指摘リスト出力（停止）
```

各ワークフローは終わるたびに**必ず停止**するので、人間がレビューを挟める。
勝手に次工程に進むことはない。

## カスタマイズ

- **不変ルール（言語・トーン・技術スタック）** → `GEMINI.md` を編集
- **工程の手順** → `.agent/workflows/*.md` を編集
- **コピーライティングのノウハウ** → `.agent/skills/lf9-copywriting/SKILL.md` を編集

## 設計の考え方

- **Rules = 憲法**: プロジェクト全体に常時適用される不変ルール
- **Workflows = 実行手順**: 工程ごとの「何をどう進めるか」
- **Skills = ノウハウ百科事典**: フレームワークや専門知識の参照本

ノウハウ本体はSkillに置き、Workflowsは「Skillを参照しろ」と書くだけにする。
こうするとノウハウ更新時にWorkflowを触らなくて済む（DRY原則）。
