# DataMapper からの移行ガイド

Lokka を DataMapper (DM) ベースから ActiveRecord (AR) ベースに移行する手順です。

## 概要

Lokka は従来 DataMapper を ORM として使用していましたが、ActiveRecord に移行しました。既存の DM ベースの Lokka からデータを引き継ぐには、以下の2ステップで行います：

1. **Dump** — 旧環境で DM データベースを JSON にエクスポート
2. **Import** — 新環境で JSON からデータをインポート

## 移行手順

### Step 1: 旧環境でデータをダンプ

旧 Lokka 環境（DM ベース）で以下を実行します：

```bash
# SQLite の場合
rake db:dump_dm SOURCE=db/lokka.sqlite3

# PostgreSQL の場合
rake db:dump_dm SOURCE=postgres://user:pass@host/lokka_db

# MySQL の場合
rake db:dump_dm SOURCE=mysql://user:pass@host/lokka_db
```

`db/dm_dump.json` が生成されます。このファイルを新環境に持っていきます。

### Step 2: 新しい Lokka コードに更新

```bash
git checkout feature/activerecord-migration  # または最新の main
bundle install
```

### Step 3: 新データベースをセットアップ

```bash
rake db:setup
```

### Step 4: データをインポート

`db/dm_dump.json` を `db/` ディレクトリに配置して：

```bash
rake db:import_dm
```

## 対応テーブル一覧

| テーブル | 内容 |
|---|---|
| `sites` | サイト設定 |
| `users` | ユーザー |
| `categories` | カテゴリ |
| `entries` | 記事・ページ |
| `comments` | コメント |
| `snippets` | スニペット |
| `tags` | タグ |
| `taggings` | タグ付け（中間テーブル） |
| `field_names` | カスタムフィールド名 |
| `fields` | カスタムフィールド値 |
| `options` | オプション設定 |

### スキップされるカラム

- `sites.mobile_theme` — 新スキーマでは廃止

## トラブルシューティング

### 重複エラー (RecordNotUnique)

インポート時に重複データがある場合、自動的にスキップされます。ログに `⚠ Duplicate in ...` と表示されます。`db:setup` で作成された seed データと衝突する場合があります。

**対処法:** インポート前にデータベースをリセットしてからやり直す：

```bash
rake db:reset
rake db:import_dm
```

### テーブルが見つからない

`⚠ Table 'xxx' not found in source` — 旧 DB にそのテーブルが存在しません。プラグインなどで追加されたテーブルの場合は正常です。

`⚠ Target table 'xxx' doesn't exist` — 新 DB のマイグレーションが完了していません。`rake db:migrate` を先に実行してください。

### dm_dump.json が見つからない

`rake db:import_dm` 実行時に `db/dm_dump.json` が必要です。旧環境で `rake db:dump_dm` を実行して生成してください。

### PostgreSQL シーケンスのずれ

インポート後、PostgreSQL のシーケンスは自動的にリセットされます。手動で行う場合：

```sql
SELECT setval(pg_get_serial_sequence('entries', 'id'), (SELECT MAX(id) FROM entries));
```
