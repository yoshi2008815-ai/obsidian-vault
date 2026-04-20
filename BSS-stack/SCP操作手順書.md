# SCP操作手順書

## 環境情報

| 項目 | 値 |
|---|---|
| サーバIPアドレス | 49.212.230.234 |
| サーバユーザー | ubuntu |
| サーバのプロジェクトパス | /home/ubuntu/bss-stack/ |
| Windowsのプロジェクトパス | C:\Users\user\Documents\bss-stack\ |

**操作はすべてWindowsのコマンドプロンプト（cmd）から実行すること。**
PowerShellや、VPSに接続中のターミナルからは実行しない。

---

## ローカル → サーバ（アップロード）

### プロジェクト全体を上書きアップロード

```cmd
scp -r C:\Users\user\Documents\bss-stack\. ubuntu@49.212.230.234:/home/ubuntu/bss-stack/
```

### 特定のファイル1つをアップロード

```cmd
scp C:\Users\user\Documents\bss-stack\CLAUDE.md ubuntu@49.212.230.234:/home/ubuntu/bss-stack/CLAUDE.md
```

### よく使うファイルのアップロード例

```cmd
:: CLAUDE.md
scp C:\Users\user\Documents\bss-stack\CLAUDE.md ubuntu@49.212.230.234:/home/ubuntu/bss-stack/CLAUDE.md

:: tasks.md
scp C:\Users\user\Documents\bss-stack\tasks.md ubuntu@49.212.230.234:/home/ubuntu/bss-stack/tasks.md

:: docker-compose.yml
scp C:\Users\user\Documents\bss-stack\docker-compose.yml ubuntu@49.212.230.234:/home/ubuntu/bss-stack/docker-compose.yml

:: main.py（APIのソースコード）
scp C:\Users\user\Documents\bss-stack\main.py ubuntu@49.212.230.234:/home/ubuntu/bss-stack/api/main.py

:: settings.local.json（Claude Code権限設定）
scp C:\Users\user\Documents\bss-stack\settings.local.json ubuntu@49.212.230.234:/home/ubuntu/bss-stack/.claude/settings.local.json

:: SQLファイル
scp C:\Users\user\Documents\bss-stack\01_schema.sql ubuntu@49.212.230.234:/home/ubuntu/bss-stack/init-db/01_schema.sql
scp C:\Users\user\Documents\bss-stack\02_sample_data.sql ubuntu@49.212.230.234:/home/ubuntu/bss-stack/init-db/02_sample_data.sql
```

---

## サーバ → ローカル（ダウンロード）

### プロジェクト全体をダウンロード

```cmd
scp -r ubuntu@49.212.230.234:/home/ubuntu/bss-stack/ C:\Users\user\Documents\bss-stack\
```

### 特定のファイル1つをダウンロード

```cmd
scp ubuntu@49.212.230.234:/home/ubuntu/bss-stack/CLAUDE.md C:\Users\user\Documents\bss-stack\CLAUDE.md
```

### よく使うファイルのダウンロード例

```cmd
:: CLAUDE.md
scp ubuntu@49.212.230.234:/home/ubuntu/bss-stack/CLAUDE.md C:\Users\user\Documents\bss-stack\CLAUDE.md

:: tasks.md（Claude Codeが更新した進捗を確認したいとき）
scp ubuntu@49.212.230.234:/home/ubuntu/bss-stack/tasks.md C:\Users\user\Documents\bss-stack\tasks.md

:: dev.log（自律開発ループのログを確認したいとき）
scp ubuntu@49.212.230.234:/home/ubuntu/bss-stack/dev.log C:\Users\user\Documents\bss-stack\dev.log

:: BSS_test.md（テスト結果を確認したいとき）
scp ubuntu@49.212.230.234:/home/ubuntu/bss-stack/BSS_test.md C:\Users\user\Documents\bss-stack\BSS_test.md

:: main.py（サーバ側で修正されたAPIコードを取得したいとき）
scp ubuntu@49.212.230.234:/home/ubuntu/bss-stack/api/main.py C:\Users\user\Documents\bss-stack\main.py

:: docker-compose.yml
scp ubuntu@49.212.230.234:/home/ubuntu/bss-stack/docker-compose.yml C:\Users\user\Documents\bss-stack\docker-compose.yml
```

---

## 注意事項

### Permission deniedのエラーが出るファイル

以下のファイルはサーバ側の権限の関係でSCPでは転送できない。無視してよい。

| ファイル | 理由 |
|---|---|
| `.codex` | サーバ側で権限が制限されている隠しファイル |
| `api/__pycache__/*.pyc` | Pythonが自動生成するキャッシュ。転送不要 |

全体アップロード時にこれらのエラーが出ても、他のファイルは正常に転送されている。

### ダウンロード先フォルダが存在しない場合

Windowsのcmdで事前にフォルダを作成する。

```cmd
mkdir C:\Users\user\Documents\bss-stack
```

### SCPを実行する場所

| 場所 | 実行できるか |
|---|---|
| Windowsのコマンドプロンプト（cmd） | OK |
| WindowsのPowerShell | 基本OK（ただしパスの解釈が違う場合あり） |
| VPSのターミナル（SSH接続中） | NG（サーバ側から自分自身には転送できない） |
