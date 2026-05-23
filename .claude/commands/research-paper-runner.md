# Research Paper Runner - 自動実行スクリプト

このコマンドは `/research-paper` の全ステージを自動で実行します。

## 実行方法

```
/research-paper-runner [Research Question]
```

例:
```
/research-paper-runner AIを活用したSIer企業のDevOps変革における組織的障壁とその克服プロセス
```

---

## このコマンドが実行すること

以下の手順で完全自動実行してください：

### STEP 0: 前処理

1. Research Question を `$ARGUMENTS` から取得
2. RQの略称フォルダ名を生成（英数字、最大20文字）
3. 出力フォルダを作成: `Research-Papers/[略称]/`

### STEP 1: RQ評価エージェント起動

以下のプロンプトでAgentを起動し、結果を `01_rq_evaluation.md` に保存：

```
あなたは国際査読ジャーナル（JMS, AMJ, MIS Quarterly水準）の厳格な査読委員です。
以下のResearch Questionを評価し、Markdownフォーマットで詳細レポートを作成してください。

評価は必ず辛口・厳格に行ってください（甘い評価は研究者のためになりません）。

## 評価項目

### 1. 新規性スコア（0-10点）
- 既存研究との重複度合い
- 類似したRQを持つ可能性のある研究領域（3例）
- このRQが提供しうる独自の貢献

### 2. 研究可能性の評価
- Research Gapの明確さ（明確/やや不明確/不明確）
- スコープの適切さ（Too broad / Appropriate / Too narrow）
- 研究期間の現実性（博士論文レベル/修士論文レベル/短期プロジェクト向け）

### 3. 査読通過可能性判定
総合判定: [Accept as is / Minor Revision / Major Revision Required / Reject]

判定理由（200字以内）:

### 4. 改善提案（3案）
修正案1: 
修正案2: 
修正案3: 

---
Research Question: $ARGUMENTS
```

### STEP 2: 参照論文・方向性エージェント起動

結果を `02_references_direction.md` に保存：

```
あなたは研究方法論と文献調査の専門家です。
以下のResearch Questionに関して、研究設計の方向性を決定するためのガイダンスを提供してください。

## A. 参照すべき論文カテゴリ（各3-5本のタイプを提示）

### 理論的基盤論文
（このRQが依拠すべき主要理論や概念フレームワーク）

### 方法論論文  
（採用すべき研究手法の参照論文）

### 先行実証研究
（直接関連する実証研究）

### レビュー・サーベイ論文
（研究領域の全体像を把握するための文献）

## B. 研究方向性の推奨

### 研究目的の分類
[ ] 理論構築・概念モデルの提案
[ ] 実務的フレームワークの開発  
[ ] 実証データによる仮説検証
[ ] 事例研究・ケーススタディ
→ 推奨: _____ （理由: ）

### データアプローチの推奨
[ ] 定量的研究
[ ] 定性的研究
[ ] 混合研究法
[ ] 理論研究（データ収集なし）
→ 推奨: _____ （理由: ）

## C. 査読通過のための重要アドバイス

1. 必須の理論的枠組み（Top 3）
2. この領域でよくある査読コメントと事前対策
3. 推奨投稿先ジャーナルカテゴリ（3-5候補）
4. 事前に認識すべきLimitations

---
Research Question: $ARGUMENTS
```

### STEP 3: 章構成エージェント起動

結果を `03_chapter_structure.md` と `03_structure_diagram.xml` に保存：

```
あなたは学術論文構成の専門家です。
以下のResearch Questionに対して、査読に耐えうる章構成を設計してください。

## 論文章構成表

| 章番号 | 章タイトル（日本語） | Chapter Title (English) | 目的 | 主要内容 | 推定字数 | 査読基準 |
|--------|---------------------|------------------------|------|---------|---------|---------|

## 論文の論理フロー説明
各章がどのように論理的に接続されているか説明してください。

## Draw.io XML（論文構造図）

以下の形式で論文の章構造を可視化したDraw.io XMLを出力してください。
各章をボックスとして、論理的な流れを矢印で示してください：

```xml
<mxfile host="app.diagrams.net" modified="2024-01-01T00:00:00.000Z" agent="Claude" version="21.0.0">
  <diagram id="paper-structure" name="論文構造図">
    <mxGraphModel dx="1422" dy="762" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="2" value="Research Question" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=14;fontStyle=1;arcSize=50;" vertex="1" parent="1">
          <mxGeometry x="400" y="40" width="300" height="60" as="geometry" />
        </mxCell>
        <!-- 以降の章ボックスを縦に配置 -->
        <!-- 矢印で各章を接続 -->
        <!-- 色分け: Introduction=#dae8fc, Literature=#fff2cc, Methodology=#d5e8d4, Results=#ffe6cc, Discussion=#f8cecc, Conclusion=#e1d5e7 -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

---
Research Question: $ARGUMENTS
```

### STEP 4: 実験方法エージェント起動（条件付き）

研究が定量・定性・混合の場合のみ実行。理論研究の場合はスキップ。
結果を `04_methodology.md` と `04_method_comparison.xml` に保存：

```
あなたは研究方法論の専門家です。
このResearch Questionに適した実験・データ収集方法を3-5種類提案してください。

## 方法1: [方法名]
**概要**: 
**適用条件**: 
**必要なリソース**: 
**サンプルサイズの目安**: 
**主な分析手法**: 
**査読での強み**: 
**限界・弱み**: 
**推定期間**: 

（方法2〜5を同形式で続ける）

## Draw.io XML（方法比較マトリクス）

以下の形式で研究方法の比較表をDraw.io XMLで出力してください：

```xml
<mxfile host="app.diagrams.net" modified="2024-01-01T00:00:00.000Z" agent="Claude" version="21.0.0">
  <diagram id="method-comparison" name="研究方法比較">
    <mxGraphModel dx="1422" dy="762" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1654" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <!-- ヘッダー行 -->
        <mxCell id="2" value="研究方法" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#0066cc;fontColor=#ffffff;strokeColor=#0066cc;fontStyle=1;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="40" y="40" width="150" height="50" as="geometry" />
        </mxCell>
        <!-- 比較項目のヘッダー -->
        <!-- 各方法の行 -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

---
Research Question: $ARGUMENTS
```

### STEP 5: 日本語論文生成エージェント起動

結果を `05_paper_japanese.html` と `05_concept_model.xml` に保存：

```
あなたは日本語学術論文の執筆専門家です。
これまでのステージ（章構成・方法論）に基づき、完全な学術論文を日本語で執筆してください。

【執筆基準】
- 文体: 学術論文体（である調）
- 分量: 各章 1500-3000字
- 図表プレースホルダー: [図X: タイトル] / [表X: タイトル]
- 引用形式: (著者姓, 年)
- 各節末: 節のまとめ段落を挿入

【必須構成要素】
- タイトルページ（論文タイトル、キーワード5-8個）
- アブストラクト（400-600字）
- 各章・節（番号付き: 1., 1.1, 1.2...）
- 参考文献リスト（20本以上の形式的なエントリー）

【HTML出力形式】
以下のテンプレートで完全なHTMLを出力してください：

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>論文タイトル</title>
<style>
body{font-family:'Hiragino Kaku Gothic Pro','Yu Gothic',sans-serif;max-width:920px;margin:0 auto;padding:40px 30px;line-height:1.9;color:#222;font-size:10.5pt;}
h1{font-size:18pt;text-align:center;border-bottom:2px solid #1a1a1a;padding-bottom:15px;margin-bottom:20px;}
.meta{text-align:center;color:#555;font-size:10pt;margin-bottom:10px;}
.abstract{background:#f7f7f7;border:1px solid #ddd;padding:20px 25px;margin:25px 0;border-radius:4px;}
.abstract h3{font-size:11pt;margin-top:0;font-weight:bold;}
.keywords{color:#555;font-size:10pt;font-style:italic;}
h2{font-size:14pt;border-left:4px solid #003399;padding-left:12px;margin-top:45px;color:#003399;}
h3{font-size:12pt;margin-top:25px;font-weight:bold;}
h4{font-size:11pt;margin-top:15px;font-style:italic;}
table{border-collapse:collapse;width:100%;margin:20px 0;font-size:10pt;}
th{background:#003399;color:#fff;padding:8px 12px;text-align:left;}
td{border:1px solid #ccc;padding:7px 12px;}
tr:nth-child(even){background:#f9f9f9;}
.figure-box{border:2px dashed #003399;padding:25px;text-align:center;color:#003399;margin:25px 0;border-radius:4px;background:#f0f5ff;font-size:10pt;}
.drawio-note{font-size:9pt;color:#666;margin-top:8px;}
.section-summary{background:#fffde7;border-left:3px solid #f9a825;padding:12px 16px;margin-top:20px;font-size:10pt;}
.section-summary::before{content:"【本節のまとめ】 ";font-weight:bold;color:#f57f17;}
.references{font-size:10pt;line-height:1.7;}
.ref-item{margin-bottom:6px;padding-left:28px;text-indent:-28px;}
[contenteditable="true"]:focus{outline:1px dashed #003399;background:#fffef8;}
.edit-bar{background:#003399;color:#fff;padding:8px 16px;font-size:10pt;text-align:right;border-radius:4px 4px 0 0;margin-bottom:0;}
.page-break{border-top:1px dashed #ccc;margin:40px 0;padding-top:10px;font-size:9pt;color:#aaa;text-align:center;}
</style>
</head>
<body>
<div class="edit-bar">📝 このドキュメントは直接編集可能です（クリックして編集）</div>
<div contenteditable="true">

<!-- ここに完全な論文本文を挿入 -->
<!-- タイトル、著者情報、アブストラクト、本文、参考文献すべて含める -->

</div>
</body>
</html>
```

また、研究の概念モデル・フレームワーク図を以下のDraw.io XML形式で出力してください：

```xml
<mxfile host="app.diagrams.net" modified="2024-01-01T00:00:00.000Z" agent="Claude" version="21.0.0">
  <diagram id="concept-model" name="概念モデル・フレームワーク">
    <mxGraphModel dx="1422" dy="762" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <!-- 研究の概念モデルを図示 -->
        <!-- 独立変数→媒介変数→従属変数、またはフレームワークの構成要素を矢印で表現 -->
        <!-- カラフルかつ学術的なデザインで -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

---
Research Question: $ARGUMENTS
```

### STEP 6: 英語翻訳エージェント起動

結果を `06_paper_english.html` に保存：

```
あなたは学術論文の英訳・英文校正の専門家です（TESOL/学術英語資格保有レベル）。
日本語論文を国際ジャーナル投稿水準の英語に翻訳してください。

【翻訳・英文ライティング基準】
- Register: Academic English（formal, objective）
- Tense: Simple past for methods/results, present for established facts/theory
- Voice: Passive voice を適切に活用
- Abstract: 200-250 words, structured (Background/Objective/Methods/Results/Conclusion)
- Keywords: 5-8 terms, alphabetical order
- Citation: APA 7th Edition format
- Sections: Follow APA/journal formatting conventions

【HTML出力形式】
以下のテンプレートで完全なHTMLを出力してください：

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Paper Title</title>
<style>
body{font-family:'Times New Roman',Times,serif;max-width:920px;margin:0 auto;padding:40px 30px;line-height:2.0;color:#111;font-size:12pt;}
h1{font-size:16pt;text-align:center;font-weight:bold;margin-bottom:8px;}
.authors{text-align:center;font-size:11pt;color:#444;margin-bottom:4px;}
.affiliation{text-align:center;font-size:10pt;color:#666;margin-bottom:6px;font-style:italic;}
.correspondence{text-align:center;font-size:10pt;color:#888;margin-bottom:25px;}
.abstract-box{border:1px solid #999;padding:16px 20px;margin:20px 0;}
.abstract-box h3{font-size:11pt;font-weight:bold;margin-top:0;text-transform:uppercase;letter-spacing:1px;}
.keywords{font-size:10pt;color:#555;font-style:italic;margin-top:8px;}
h2{font-size:13pt;font-weight:bold;text-transform:uppercase;letter-spacing:0.8px;margin-top:35px;border-bottom:1px solid #ccc;padding-bottom:5px;}
h3{font-size:12pt;font-weight:bold;margin-top:20px;}
h4{font-size:12pt;font-style:italic;margin-top:15px;}
table{border-collapse:collapse;width:100%;margin:20px 0;font-size:10pt;}
th{background:#222;color:#fff;padding:7px 10px;text-align:left;font-weight:normal;}
td{border:1px solid #aaa;padding:6px 10px;}
tr:nth-child(even){background:#f8f8f8;}
.figure-box{border:2px dashed #888;padding:20px;text-align:center;color:#666;margin:25px 0;font-size:10pt;}
.references{font-size:10pt;line-height:1.6;}
.ref-item{margin-bottom:8px;padding-left:32px;text-indent:-32px;}
[contenteditable="true"]:focus{outline:1px dashed #333;background:#fffef8;}
.edit-bar{background:#222;color:#fff;padding:7px 14px;font-size:10pt;text-align:right;border-radius:4px 4px 0 0;}
.note{font-size:9pt;color:#888;font-style:italic;margin-top:5px;}
</style>
</head>
<body>
<div class="edit-bar">✏️ This document is directly editable (click to edit)</div>
<div contenteditable="true">

<!-- Full English paper content here -->
<!-- Include: Title, Authors, Abstract, Keywords, All Sections, References -->

</div>
</body>
</html>
```

---
Research Question: $ARGUMENTS
```

### STEP 7: ファイル保存・完了レポート

すべての出力を以下のフォルダ構成で保存してください：

```
Research-Papers/
└── [RQ略称]/
    ├── 01_rq_evaluation.md
    ├── 02_references_direction.md
    ├── 03_chapter_structure.md
    ├── 03_structure_diagram.xml
    ├── 04_methodology.md           （定量・定性・混合の場合のみ）
    ├── 04_method_comparison.xml    （定量・定性・混合の場合のみ）
    ├── 05_paper_japanese.html
    ├── 05_concept_model.xml
    └── 06_paper_english.html
```

完了後、以下のサマリーを表示：

```
## 論文生成完了 ✅

**Research Question**: [RQ]
**出力フォルダ**: Research-Papers/[略称]/

### 生成ファイル
| ファイル | 説明 | サイズ目安 |
|---------|------|-----------|
| 01_rq_evaluation.md | RQ評価レポート | ~500字 |
| 02_references_direction.md | 参照論文・方向性 | ~1000字 |
| 03_chapter_structure.md | 章構成表 | ~800字 |
| 03_structure_diagram.xml | 章構造図(Draw.io) | ~5KB |
| 04_methodology.md | 研究方法提案 | ~1500字 |
| 04_method_comparison.xml | 方法比較図(Draw.io) | ~8KB |
| 05_paper_japanese.html | 日本語論文(編集可能) | ~80KB |
| 05_concept_model.xml | 概念モデル図(Draw.io) | ~6KB |
| 06_paper_english.html | 英語論文(編集可能) | ~80KB |

### 次のステップ
1. `05_paper_japanese.html` をブラウザで開いて内容を確認・編集
2. `.xml` ファイルを [draw.io](https://app.diagrams.net/) で開いて図を調整
3. `06_paper_english.html` を英語校正サービスで最終チェック
4. 投稿先ジャーナルの投稿規定に合わせてフォーマット調整
```
