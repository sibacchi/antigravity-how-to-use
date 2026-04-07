# Claude Code LP制作パッケージ

Claude Codeで「調査 → コピー → コーディング → レビュー」の4工程を
**専門サブエージェントに委譲**してLPを制作するテンプレート。

## 構成

```
my-lp-project/
├── CLAUDE.md                              ← プロジェクトルール
├── .claude/
│   ├── agents/                            ← サブエージェント定義
│   │   ├── lp-researcher.md              （Sonnet, 調査専門）
│   │   ├── lp-copywriter.md              （Opus, コピー専門）
│   │   ├── lp-coder.md                    （Sonnet, 実装専門）
│   │   └── lp-reviewer.md                 （Opus, レビュー専門・読み取り専用）
│   ├── commands/                          ← スラッシュコマンド
│   │   ├── lp-research.md
│   │   ├── lp-copywriting.md
│   │   ├── lp-coding.md
│   │   └── lp-review.md
│   └── skills/                            ← Skills
│       └── lf9-copywriting/
│           └── SKILL.md
├── 01_research/                           （lp-researcherが書く）
├── 02_copy/                               （lp-copywriterが書く）
├── 03_build/                              （lp-coderが書く）
└── 04_review/                             （lp-reviewerが書く）
```

## サブエージェント設計の特徴

| エージェント | モデル | 権限 | 役割 |
|---|---|---|---|
| lp-researcher | Sonnet | WebSearch + WebFetch + Read + Write | 網羅的調査 |
| lp-copywriter | **Opus** | Read + Write | 創造的判断 |
| lp-coder | Sonnet | Read + Write + Edit + Bash | 実装の正確さ |
| lp-reviewer | **Opus** | **Read + Grep のみ** | 独立した批評 |

ポイントは2つ:

**1. モデルの使い分け**
判断・創造・批評が必要な工程（コピー・レビュー）はOpus、
網羅性・実行速度が必要な工程（調査・実装）はSonnet。
Koshiさんの「Opus = 設計/判断/コピー、Sonnet = 実行/コーディング」原則に一致。

**2. lp-reviewerの権限制約**
レビュアーには意図的に書き込み権限を渡していない。
これは「批評家が直接書き換えると、コピーライターの意図が壊れる」ため。
指摘リストを出すまでが仕事で、修正は別途ユーザー指示を受けてから別工程で実行する。
権限分離による安全設計の典型例。

## セットアップ

1. このパッケージの中身を新しいClaude Codeプロジェクトのルートにコピー
2. プロジェクトディレクトリで `claude` を起動
3. `/agents` で4つのサブエージェントが認識されているか確認

## 使い方

### スラッシュコマンドで進める場合

```
/lp-research      → lp-researcher に委譲
/lp-copywriting   → lp-copywriter に委譲
/lp-coding        → lp-coder に委譲
/lp-review        → lp-reviewer に委譲
```

### 自然言語で依頼する場合

CLAUDE.md に「依頼内容から工程を判断して適切なサブエージェントを呼ぶ」と
書いてあるので、以下のように自然に話してもメインのClaude Codeが委譲先を選ぶ:

```
「英会話スクール向けのLP作りたい。まずは競合調べて」
→ メインがlp-researcherに委譲

「コピー書いて」
→ メインがlp-copywriterに委譲

「これ実装して」
→ メインがlp-coderに委譲

「レビューして」
→ メインがlp-reviewerに委譲
```

## Antigravity版との違い

| 観点 | Antigravity版 | Claude Code版 |
|---|---|---|
| 役割分担の仕組み | Workflows（手順書） | Subagents（独立コンテキスト） |
| コンテキストの扱い | メイン1本に追記 | 工程ごとに独立 |
| モデルの使い分け | 不可（ワークスペース単位） | 工程ごとに指定可能 |
| 権限の絞り込み | 不可 | toolsで指定可能 |
| 並列実行 | 不可 | 可能 |
| 介入のしやすさ | ◎（同一文脈で対話） | △（ブラックボックス感あり） |

**Antigravity版が向いているケース**: Koshiさんが各工程で壁打ちしながら詰めたい場合。
**Claude Code版が向いているケース**: ある程度自動化して任せたい場合、複数工程を並列で回したい場合。

両方のパッケージで `lf9-copywriting` skill は**同じファイル**を使っている。
ノウハウ本体はSkillに集約しているため、片方を更新したらもう片方にコピーするだけで済む。
