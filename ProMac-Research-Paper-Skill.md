# ProMac 学術論文生成スキル

Research Questionを入力するだけで、査読可能な学術論文を自動生成するClaude Codeスキル。

## スキル一覧

| コマンド | 説明 |
|---------|------|
| `/research-paper` | 6ステージを対話的に実行 |
| `/research-paper-runner [RQ]` | 全ステージを全自動実行 |
| `/research-paper-templates` | Draw.io・HTMLテンプレート参照 |

---

## 6ステージの構成

### Stage 1: Research Question 評価・重複チェック
- 国際査読ジャーナル水準（JMS, AMJ, MIS Quarterly）の厳格な査読委員視点
- 新規性スコア（0-10点）、重複可能性の判定
- Accept / Minor Revision / Major Revision / Reject の4段階判定
- RQ改善提案3案を提示
- **出力**: `01_rq_evaluation.md`

### Stage 2: 参照論文・研究方向性 QA
- 理論的基盤・方法論・先行実証研究・レビュー論文のカテゴリ別提案
- 研究目的（理論構築/実務フレームワーク/仮説検証/事例研究）の推奨
- データアプローチ（定量/定性/混合/理論研究）の推奨
- 査読通過のための重要アドバイス・推奨ジャーナル
- **出力**: `02_references_direction.md`

### Stage 3: 章構成設計
- IMRaD形式準拠の査読耐性ある章構成
- 各章：タイトル（日英）・目的・主要内容・推定字数・査読基準対応
- **出力**: `03_chapter_structure.md` + `03_structure_diagram.xml`（Draw.io）

### Stage 4: 実験・研究方法の選択（条件付き）
- 定量・定性・混合研究の場合のみ実行（理論研究はスキップ）
- 3〜5種類の方法を詳細比較（コスト・期間・査読評価・一般化可能性）
- **出力**: `04_methodology.md` + `04_method_comparison.xml`（Draw.io）

### Stage 5: 日本語論文の生成
- 学術論文体（である調）、各章1500〜3000字
- アブストラクト400〜600字、参考文献20本以上
- ブラウザで直接編集可能なHTML形式
- 概念モデル・フレームワーク図をDraw.io XML形式で出力
- **出力**: `05_paper_japanese.html`（編集可能）+ `05_concept_model.xml`

### Stage 6: 英語翻訳・出力
- 国際ジャーナル投稿水準のAcademic English
- Abstract 200〜250 words（構造化形式）
- APA 7th Edition引用フォーマット
- ブラウザで直接編集可能なHTML形式
- **出力**: `06_paper_english.html`（編集可能）

---

## 出力ファイル構成

```
Research-Papers/
└── [RQ略称]/
    ├── 01_rq_evaluation.md
    ├── 02_references_direction.md
    ├── 03_chapter_structure.md
    ├── 03_structure_diagram.xml     ← Draw.ioで開く
    ├── 04_methodology.md            （データ研究の場合）
    ├── 04_method_comparison.xml     ← Draw.ioで開く（データ研究の場合）
    ├── 05_paper_japanese.html       ← ブラウザで直接編集
    ├── 05_concept_model.xml         ← Draw.ioで開く
    └── 06_paper_english.html        ← ブラウザで直接編集
```

---

## 使い方

### 全自動実行（推奨）

```
/research-paper-runner AIを活用したSIer企業のDevOps変革における組織的障壁とその克服プロセス
```

### 対話的に実行

```
/research-paper
```

その後、プロンプトに従ってRQを入力し、各ステージを確認しながら進める。

---

## Draw.io ファイルの使い方

`.xml` ファイルを図として編集する方法：
1. https://app.diagrams.net/ を開く
2. `File` → `Import from` → `Device` でXMLを選択
3. 図を編集・エクスポート（PNG / SVG / PDF）

生成される図の種類：
- **章構造図**: 論文の章フローを縦方向に可視化
- **概念モデル図**: 独立変数→媒介変数→従属変数の関係
- **研究方法比較表**: 各方法のコスト・査読評価・一般化可能性を比較

---

## HTML ファイルの使い方

`.html` ファイルをブラウザで開くと：
- **クリック**: テキストを直接編集（contenteditable属性）
- **Ctrl+A → Ctrl+C**: 全体コピー → Wordに貼り付け
- **Ctrl+P**: 印刷・PDF出力

---

## スキルのインストール方法

`.claude/commands/` フォルダに以下を配置してください：

```
obsidian-vault/
└── .claude/
    └── commands/
        ├── research-paper.md
        ├── research-paper-runner.md
        └── research-paper-templates.md
```

---

## 設計メモ

- 多段階エージェント構成（各ステージ独立したAgentとして実行）
- 査読チェックは**厳しめ**に設定（甘い評価は研究者のためにならないため）
- Draw.io XMLはapp.diagrams.netで直接開ける標準形式
- HTMLはcontenteditable属性により追加ツール不要で編集可能
- 日本語論文→英語論文の順で生成（翻訳の一貫性を担保）
