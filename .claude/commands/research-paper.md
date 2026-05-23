# Research Paper Generator (ProMac Academic Workflow)

多段階エージェントによる学術論文生成スキル。Research Questionを入力すると査読可能な論文を自動生成します。

## 使い方

```
/research-paper
```

その後プロンプトに従ってResearch Questionを入力してください。

---

## 実行手順（このスキルが行うこと）

以下の6ステージを順番に実行してください。各ステージはAgentツールで独立して実行します。

---

### STAGE 1: Research Question 評価・重複チェック

ユーザーにResearch Questionを入力してもらい、以下を実施：

```
あなたは厳格な査読委員（学術ジャーナル向け）です。
以下のResearch Questionを評価してください。

評価項目：
1. **新規性チェック**（0-10点）
   - 既存研究との重複可能性（高/中/低）
   - 類似RQの例を3つ挙げてください
   - 差別化ポイントがあるか

2. **査読通過可能性**（厳しめに評価）
   - 研究の貢献度（理論的/実務的）
   - 研究ギャップの明確さ
   - Scope（Too broad / Too narrow / Appropriate）

3. **改善提案**
   - RQをより査読耐性の高い形に修正する3案を提示

4. **総合判定**
   - Accept / Major Revision Required / Reject の3段階で判定
   - 判定理由を200字以内で説明

Research Question: $ARGUMENTS
```

---

### STAGE 2: 参照論文・研究方向性 QA

Stage 1の結果を受けて、以下のQAを実施：

```
あなたは研究方法論の専門家です。
承認されたResearch Questionに基づき、以下を提示してください。

【A. 推奨参照論文カテゴリ】
以下のカテゴリで各3-5本の参照すべき論文タイプを提案：
- 理論的基盤論文（Foundational theories）
- 方法論論文（Methodology papers）
- 先行実証研究（Prior empirical studies）
- レビュー・サーベイ論文（Review papers）

【B. 研究方向性の決定（QA形式）】
以下の質問に答えてください：

Q1: この研究は主に何を目的としますか？
   A) 理論構築・概念モデルの提案
   B) 実務的フレームワークの開発
   C) 実証データによる仮説検証
   D) 事例研究・ケーススタディ

Q2: データアプローチは？
   A) 定量的（サーベイ、実験、数値データ）
   B) 定性的（インタビュー、観察、テキスト分析）
   C) 混合研究法（定量＋定性）
   D) 理論研究（データ収集なし）

Q3: 研究対象・スコープは？
   A) 単一組織・ケース
   B) 複数組織・業界横断
   C) 国際比較
   D) 概念・文献レビュー

【C. 査読通過のための重要アドバイス】
1. 必ず含めるべき理論的枠組み（Top 3）
2. この研究領域でよくある査読コメントと対策
3. 投稿先として適切なジャーナルカテゴリ（3-5候補）
4. 研究の限界（Limitations）として事前に認識すべき点

Research Question: $ARGUMENTS
```

---

### STAGE 3: 章構成設計

```
あなたは学術論文の構成専門家です。
以下の条件に基づき、査読に耐えうる章構成を設計してください。

【章構成の要件】
- 国際査読ジャーナル水準（IMRaD形式またはそれに準じた構成）
- 各章のタイトル、目的、主な内容、推定字数を明示
- 各章がどの査読基準（新規性/方法論の厳密性/貢献度）に対応するか示す

【出力フォーマット】

## 章構成案

| 章番号 | 章タイトル | 目的 | 主な内容 | 推定字数 | 査読基準との対応 |
|--------|-----------|------|---------|---------|----------------|
| 1 | Introduction | ... | ... | ... | 新規性・研究ギャップ |
| ... | ... | ... | ... | ... | ... |

## 論文の全体的な論理フロー図（Draw.io XML）

以下のDraw.io XML形式で論文構造図を出力してください：

```xml
<mxfile>
  <diagram name="論文構造">
    <mxGraphModel>
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        <!-- 各章をボックスで表現し、矢印で論理的流れを示す -->
        <!-- Introduction → Literature Review → Methodology → Results → Discussion → Conclusion -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

Research Question: $ARGUMENTS
```

---

### STAGE 4: 実験・研究方法の選択（データが必要な場合）

```
あなたは研究方法論の専門家です。
研究方向性に基づき、適切な実験・データ収集方法を複数提案してください。

【提案する方法（各方法に以下を記載）】

#### 方法X: [方法名]
- **概要**: 何をするか
- **適用条件**: どんな場合に有効か
- **必要なリソース**: 時間・費用・技術
- **サンプルサイズの目安**: 
- **分析手法**: （回帰分析、SEM、テーマ分析など）
- **強み**: 査読評価の観点から
- **弱み/限界**: 
- **推定実施期間**: 

【比較表（Draw.io XML）】

以下のDraw.io XML形式で方法比較表を出力してください：

```xml
<mxfile>
  <diagram name="研究方法比較">
    <mxGraphModel>
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        <!-- 方法比較の表を描画 -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

Research Question: $ARGUMENTS
```

---

### STAGE 5: 日本語論文の生成

```
あなたは日本語学術論文の執筆専門家です。
以下の章構成と研究設計に基づき、完全な学術論文を日本語で執筆してください。

【執筆ルール】
- 学術的文体（です・ます調ではなく、である調）
- 各章に節番号を付与（例: 1.1, 1.2...）
- 図表は [図X: タイトル] / [表X: タイトル] のプレースホルダーで示す
- 引用は (著者名, 年) 形式
- 各章末に章のまとめを1段落

【出力形式: HTML（編集可能）】

以下のHTML形式で出力してください（スタイル込み）：

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[論文タイトル]</title>
<style>
  body { font-family: 'Hiragino Kaku Gothic Pro', 'Yu Gothic', sans-serif; max-width: 900px; margin: 0 auto; padding: 40px 20px; line-height: 1.8; color: #333; }
  h1 { font-size: 24px; text-align: center; border-bottom: 2px solid #333; padding-bottom: 10px; }
  h2 { font-size: 20px; border-left: 4px solid #0066cc; padding-left: 10px; margin-top: 40px; }
  h3 { font-size: 16px; margin-top: 20px; }
  .abstract { background: #f5f5f5; padding: 20px; border-radius: 5px; margin: 20px 0; }
  .keywords { font-style: italic; color: #666; }
  table { border-collapse: collapse; width: 100%; margin: 20px 0; }
  th, td { border: 1px solid #ccc; padding: 8px 12px; text-align: left; }
  th { background: #0066cc; color: white; }
  .figure-placeholder { border: 2px dashed #0066cc; padding: 20px; text-align: center; color: #0066cc; margin: 20px 0; border-radius: 5px; background: #f0f8ff; }
  .drawio-embed { border: 1px solid #ccc; padding: 10px; margin: 20px 0; }
  .references { font-size: 14px; }
  .section-summary { background: #fffde7; padding: 15px; border-left: 3px solid #ffc107; margin-top: 20px; }
  [contenteditable] { outline: none; }
  [contenteditable]:focus { background: #fffef0; }
  .edit-hint { font-size: 11px; color: #999; text-align: right; }
</style>
</head>
<body contenteditable="true">
<p class="edit-hint">※ このドキュメントは直接編集可能です</p>

<!-- 論文本文をここに挿入 -->

</body>
</html>
```

Research Question: $ARGUMENTS
```

また、以下のDraw.io XMLで論文の概念モデル図を生成してください（図として論文中に埋め込む想定）：

```xml
<!-- 概念モデル / フレームワーク図 -->
<mxfile>
  <diagram name="概念モデル">
    <mxGraphModel dx="1422" dy="762" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        <!-- 研究の概念モデルをここに描画 -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

---

### STAGE 6: 英語翻訳・出力

```
あなたは学術論文の英訳専門家です。
日本語論文を国際ジャーナル投稿水準の英語に翻訳してください。

【翻訳ルール】
- Academic English（受動態を適度に使用、過去形で研究記述）
- Abstract は150-250 words
- Keywords は5-8個
- 章タイトルは英語学術慣行に従って命名
- 引用フォーマットはAPA 7th Edition

【出力形式: HTML（編集可能）】

以下のHTML形式で出力してください：

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[Paper Title in English]</title>
<style>
  body { font-family: 'Times New Roman', Times, serif; max-width: 900px; margin: 0 auto; padding: 40px 20px; line-height: 2.0; color: #333; font-size: 12pt; }
  h1 { font-size: 18pt; text-align: center; margin-bottom: 10px; }
  .authors { text-align: center; font-size: 11pt; color: #666; }
  .affiliation { text-align: center; font-size: 10pt; color: #888; margin-bottom: 20px; }
  h2 { font-size: 13pt; font-weight: bold; margin-top: 30px; text-transform: uppercase; letter-spacing: 0.5px; }
  h3 { font-size: 12pt; font-weight: bold; margin-top: 15px; }
  .abstract-section { margin: 20px 0; padding: 15px; border: 1px solid #ccc; }
  .abstract-title { font-weight: bold; font-size: 11pt; margin-bottom: 10px; }
  .keywords { font-style: italic; font-size: 10pt; color: #555; margin-top: 10px; }
  table { border-collapse: collapse; width: 100%; margin: 20px 0; font-size: 10pt; }
  th, td { border: 1px solid #666; padding: 6px 10px; }
  th { background: #333; color: white; }
  .figure-placeholder { border: 2px dashed #999; padding: 20px; text-align: center; color: #666; margin: 20px 0; }
  .references { font-size: 10pt; line-height: 1.6; }
  .ref-item { margin-bottom: 8px; padding-left: 30px; text-indent: -30px; }
  [contenteditable]:focus { background: #fffef0; outline: none; }
  .edit-hint { font-size: 10px; color: #aaa; text-align: right; }
</style>
</head>
<body contenteditable="true">
<p class="edit-hint">※ This document is directly editable</p>

<!-- English paper content here -->

</body>
</html>
```

Research Question: $ARGUMENTS
```

---

## 出力ファイル構成

スキル完了後、以下のファイルを生成・保存します：

```
[Research Question略称]/
├── 01_rq_evaluation.md          # Stage 1: RQ評価レポート
├── 02_references_direction.md   # Stage 2: 参照論文・方向性
├── 03_chapter_structure.md      # Stage 3: 章構成
├── 03_structure_diagram.xml     # Stage 3: 章構造 Draw.io XML
├── 04_methodology.md            # Stage 4: 実験方法
├── 04_method_comparison.xml     # Stage 4: 方法比較 Draw.io XML
├── 05_paper_japanese.html       # Stage 5: 日本語論文 (編集可能HTML)
├── 05_concept_model.xml         # Stage 5: 概念モデル Draw.io XML
└── 06_paper_english.html        # Stage 6: 英語論文 (編集可能HTML)
```

## Draw.io ファイルの使い方

`.xml` ファイルは [draw.io](https://app.diagrams.net/) で開けます：
1. draw.io を開く
2. File > Import from > Device でXMLファイルを選択
3. 図を編集・エクスポート（PNG/SVG/PDF）

## HTML ファイルの使い方

`.html` ファイルはブラウザで開くと直接テキスト編集できます：
- クリックした箇所を直接タイピングで編集
- Ctrl+A → Ctrl+C でコピーしてWordなどに貼り付け可能
- 印刷は Ctrl+P（学術論文レイアウト）
