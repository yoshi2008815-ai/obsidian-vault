# 【保存版】Claudeを最強化するMCPサーバー30選（全リンク付き）

> 出典：[@ClaudeCode_love](https://x.com/ClaudeCode_love/status/2045806325263966557)（2026年4月19日）

---

## MCPサーバーとは何か？

**MCP（Model Context Protocol）** は、Claudeを外部のツールやサービスに接続するためのオープン規格です。  
データベース、API、SaaSプラットフォーム、ローカルファイル、ブラウザ、クラウドインフラ──これらすべてを統一的なインターフェースでClaudeにつなげます。

| | 状態 |
|---|---|
| **MCPなし** | データをコピーしてClaudeに貼り、回答をまたコピーしてツールに戻す。あなた自身が「中継役」 |
| **MCPあり** | ClaudeがDBを直接読み、GitHubのIssueを開き、Slackにメッセージを送り、ログを検索。あなたは「やりたいこと」を伝えるだけ |

---

## MCPサーバーとスキルの違い

| | 役割 | 例え |
|---|---|---|
| **スキル（Skills）** | Claudeに「考え方」を教える | SKILL.mdでTDD・PRD・コードレビューの手順を定義 |
| **MCPサーバー** | Claudeに「アクセス先」を与える | DB、GitHub、Slackなど実際のシステムへの接続 |

- スキルだけ入れてMCPなし → 優秀だけど社内ツールに一切アクセスできない社員
- MCPだけ入れてスキルなし → 全ツールにアクセスできるけど業務マニュアルがない社員

**両方必要です。スキルを20個入れて満足しているなら、まだ半分しか完成していません。**

---

## MCPサーバーはどこで見つけるか

エコシステムは急成長中で、公開サーバーは **10,000以上**、SDK月間ダウンロード数は **9,700万回** に達しています。

1. **公式MCPサーバーリポジトリ**  
   <https://github.com/modelcontextprotocol/servers>  
   filesystem、git、memory、fetch、sequential thinkingなど基本サーバーがここにあります。まずここから。

2. **公式MCPレジストリ**  
   <https://registry.modelcontextprotocol.io>  
   MCPの「アプリストア」。500以上のサーバーがインデックスされ、検索API付き。Anthropic、GitHub、Microsoftが支援。

3. **awesome-mcp-servers（コミュニティリスト）**  
   <https://github.com/wong2/awesome-mcp-servers>  
   最も包括的なコミュニティキュレーションリスト。カテゴリ別に整理され、定期的に更新。

> 自分でMCPサーバーを作る前に、まずこれらのレジストリを検索してください。必要なものの90%はすでに存在しています。

---

## 開発・コード系（5個）

### 1. GitHub MCP Server ⭐ イチオシ
<https://github.com/github/github-mcp-server>

現存するMCPサーバーの中で最も人気。GitHubスター28,000以上、ツール51個。  
Claudeがリポジトリ作成、PR作成、コードレビュー、Issue管理、ワークフロー実行、組織全体のナビゲーションをこなします。  
**1つだけ入れるならこれ。**

### 2. Playwright MCP
<https://github.com/microsoft/playwright-mcp>

Microsoft製のブラウザ自動化サーバー。UIテスト実行、ファネルのウォークスルー、スクリーンショット撮影、フロントエンドの動作確認が可能。QAプロセスの半分を置き換えられます。

### 3. Sentry MCP
<https://github.com/getsentry/sentry-mcp>

エラートラッキングとの接続。クラッシュレポートの読み取り、スタックトレース分析、パターン検出、本番エラーに基づく修正提案。Sentryのリンクをチャットに貼る作業が不要になります。

### 4. Semgrep MCP
<https://github.com/semgrep/mcp>

静的解析とセキュリティスキャン。コードの脆弱性監査、ルール適用、リリース前のバグ検出。24時間休まないセキュリティレビュアーです。

### 5. CircleCI MCP
<https://github.com/circleci/mcp-server-circleci>

CI/CDパイプラインの読み取り、失敗ビルドのデバッグ、深夜2時にデプロイが壊れた原因の特定。GitHubサーバーとの組み合わせが強力です。

---

## データベース・データ系（5個）

### 6. PostgreSQL / Neon MCP
<https://github.com/neondatabase/mcp-server-neon>

ClaudeがPostgreSQLに直接話しかけます。クエリ実行、スキーマ確認、データ分析、ブランチ作成。Neonのサーバーレスpostgresならゼロコンフィグで開始。

### 7. Supabase MCP
<https://github.com/supabase-community/supabase-mcp>

Supabaseの全機能にアクセス。データベース、認証、ストレージ、Edge Functions。Claudeでバックエンド全体を管理できる、最も完成度の高いMCP統合のひとつです。

### 8. Neo4j MCP
<https://github.com/neo4j/neo4j-mcp>

グラフデータベースへのアクセス。Cypherクエリ実行、リレーション探索、複雑なデータモデルのナビゲーション。ナレッジグラフ、レコメンドエンジン、ソーシャルネットワークに最適。

### 9. Qdrant MCP
<https://github.com/qdrant/mcp-server-qdrant>

ベクトル検索とセマンティックメモリ。エンベディングの保存・検索、RAGパイプラインの構築、長期記憶レイヤーの作成。AIネイティブなアプリ開発には必須です。

### 10. ClickHouse / Tinybird MCP
<https://github.com/tinybirdco/mcp-tinybird>

リアルタイム分析。Claudeが数十億行をクエリし、ダッシュボードを構築し、イベントデータを分析。SQLを1行も書かずにできます。

---

## クラウド・インフラ系（5個）

### 11. AWS MCP Server群
<https://github.com/awslabs/mcp>

1つではなくフルスイート。CDKアドバイス、コスト分析、ドキュメント検索、Bedrock AI、Nova画像生成。AWSユーザーなら必須です。

### 12. Cloudflare MCP
<https://github.com/cloudflare/mcp-server-cloudflare>

16の専門サーバー。Workers、R2ストレージ、D1データベース、ブラウザレンダリング、DNS、KVストア。チャットメッセージからEdge Functionsをデプロイできます。

### 13. Grafana MCP
<https://github.com/grafana/mcp-grafana>

ダッシュボード検索、データソースクエリ、インシデント調査、メトリクス取得。47個のGrafanaパネルを手動でクリックする作業が、自然言語での質問に変わります。

### 14. Railway MCP
<https://github.com/nichochar/railway-mcp>

Railwayプロジェクトのデプロイと管理。サービス起動、ログ確認、データベース管理、デプロイ監視。「これデプロイして」が1行の指示で完了します。

### 15. Render MCP
<https://github.com/render-oss/render-mcp-server>

Renderスタックの管理。サービス起動、データベースクエリ、スタック全体の操作。インフラを会話で管理するもうひとつの選択肢です。

---

## 生産性・ビジネス系（6個）

### 16. Notion MCP
<https://github.com/makenotion/notion-mcp-server>

Notion公式サーバー。ページ、データベース、ブロックの読み取り・作成・更新。ナレッジベース全体がClaudeから検索・編集可能になります。

### 17. Slack MCP
<https://github.com/anthropics/slack-mcp>

チャンネル読み取り、メッセージ検索、投稿、スレッド管理。「今週チームがローンチについて話した内容をまとめて」と聞くだけで、実際の回答が返ってきます。

### 18. Gmail MCP
検索先：<https://github.com/wong2/awesome-mcp-servers>

メールの読み取り、検索、下書き作成、整理。Slack MCPと組み合わせれば、実際に状況を把握しているコミュニケーションアシスタントが完成します。

### 19. Jira / Asana MCP
<https://registry.modelcontextprotocol.io>

チケット作成、ステータス更新、タスク割当、スプリント進捗レポート。PMツールとチームの間の「人間ミドルウェア」を卒業できます。

### 20. Stripe MCP
<https://github.com/stripe/agent-toolkit>

決済、サブスクリプション、請求書、Webhook。取引状況の確認、決済フローのデバッグ、新商品のセットアップ。Stripe公式のエージェントツールキットです。

### 21. HubSpot MCP
<https://registry.modelcontextprotocol.io>

CRMアクセス。コンタクトデータの取得、案件追跡、パイプライン更新、レポート生成。営業チームがまだ知らない最強ツールになります。

---

## Webスクレイピング・データ抽出系（4個）

### 22. Firecrawl MCP
<https://github.com/mendableai/firecrawl>

複雑なWebサイトから構造化データを抽出。JavaScript描画、ボット対策バイパス、クリーンなMarkdown出力。通常のfetchでは取れないサイトに対応します。

### 23. Browserbase MCP
<https://github.com/browserbase/mcp-server-browserbase>

クラウドホスト型ブラウザ自動化。Webサイトの操作、フォーム入力、データ抽出、複雑なフローのナビゲーション。オンデマンドのヘッドレスChrome。

### 24. Bright Data MCP
<https://registry.modelcontextprotocol.io>

大規模リアルタイムWebデータアクセス。プロキシネットワーク、SERPデータ、ECスクレイピング。エンタープライズグレードのデータ抽出。

### 25. Apify MCP
<https://github.com/apify/actors-mcp-server>

3,000以上の構築済みスクレイパーと自動化ツール。Apifyの既存アクターライブラリを使って、ほぼあらゆるWebサイトからデータを抽出。スクレイパーを自作する必要はありません。

---

## AI・ナレッジ・メモリ系（3個）

### 26. Memory MCP（公式）
<https://github.com/modelcontextprotocol/servers/tree/main/src/memory>

ナレッジグラフベースの永続メモリ。Claudeがセッションをまたいで事実、関係性、コンテキストを記憶します。Claudeにリセットされない「脳」を持たせる、最も近い方法。

### 27. Sequential Thinking MCP（公式）
<https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking>

Claudeに構造化された段階的推論を強制します。動的な思考修正、分岐パス。パターンマッチングではなく、本気で考えさせるためのサーバーです。

### 28. Context7 MCP
<https://github.com/upstash/context7>

あらゆるライブラリ・フレームワーク・ツールの最新ドキュメントを提供。Claudeが古いAPIを幻覚（ハルシネーション）で返す問題が解消され、最新のドキュメントを参照するようになります。**デフォルトで入れておくべきサーバーです。**

---

## メディア・デザイン系（2個）

### 29. Figma MCP
<https://github.com/nichochar/figma-mcp>

デザインからコードへの橋渡し。Figmaファイルの読み取り、コンポーネント仕様の取得、スタイル抽出、デザイン通りのコード生成。Figmaを見ながらパディング値を推測する作業から解放されます。

### 30. ElevenLabs MCP
<https://github.com/elevenlabs/elevenlabs-mcp>

テキスト読み上げと音声生成。ナレーション、ボイスオーバー、オーディオコンテンツの作成。コンテンツワークフローと組み合わせれば、ポッドキャスト制作の自動化も可能です。

---

## 導入の順番──いきなり30個入れないこと

30個を一気にインストールするのではなく、段階的に入れていくのが正解です。

**Step 1：基盤を入れる**  
filesystem、git、memory、sequential thinking。無料で、公式で、他のすべてのサーバーの効果を高めます。

**Step 2：自分のスタックに合わせる**  
PostgreSQLを使っているならPostgreSQL MCP。GitHubならGitHub MCP。AWSならAWSスイート。使っているツールと対応させます。

**Step 3：生産性ツールを追加**  
Notion、Slack、Gmailを接続すれば、Claudeがコミュニケーションハブになります。

**Step 4：データアクセスは最後**  
Firecrawl、Browserbase、Apifyは強力ですが使う場面が限定的。必要になったタイミングで入れましょう。

> 基盤 → 自分のスタック → 生産性 → データの順番です。

---

同じ月額$20のClaudeでも、MCPサーバーを入れているかどうかで「チャットボット」と「何でもできるAI」くらいの差が出ます。  
まだコピペで使っているなら、まずは **GitHub MCPの1つから** 始めてみてください。
