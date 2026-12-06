> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pgaudit` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pgaudit/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pgAudit — Windows x64 バイナリ

[English](README.md) | 日本語

[pgAudit](https://github.com/pgaudit/pgaudit)の**非公式Windows x64バイナリ**です。PostgreSQLのセッション監査とオブジェクト監査のログを記録します。

## ダウンロードと対応環境

[最新の公開Release](https://github.com/pgextwin/pgaudit/releases/latest)から、利用中のPostgreSQLメジャーバージョン向けのZIPを選んでください。[過去のReleases](https://github.com/pgextwin/pgaudit/releases)も確認できます。PostgreSQL **14〜18**向けの公開状況は[pgextwinカタログ](https://pgextwin.github.io/website/ja/)を参照してください。PostgreSQL 14のコミュニティサポートは2026年11月12日に終了します。

## インストール

1. バックアップを取り、[上流ドキュメント](https://github.com/pgaudit/pgaudit)で導入要件を確認します。
2. 既存ファイルを置き換える前にPostgreSQLを停止します。対応するZIP内のlib/とshare/extension/のファイルを、PostgreSQLの同名ディレクトリへ配置します。
3. pgAuditはPostgreSQLメジャーバージョンごとに上流のバージョンが異なります。`postgresql.conf`の`shared_preload_libraries`にpgauditを追加します。
4. 設定を反映してPostgreSQLを起動し、検証環境で動作を確認してください。オブジェクト監査などで必要な場合は、上流の手順に従って`CREATE EXTENSION pgaudit;`を実行してください。

ZIPの整合性は、Releaseに掲載された`SHA256SUMS.txt`で確認できます。SPDX形式のSBOM、脆弱性レポート、署名付き証明の有無もReleaseで確認できます。

## ライセンス

機能、設定、制限事項は[上流のpgAudit](https://github.com/pgaudit/pgaudit)を参照してください。本配布は上流公式のWindows版ではありません。ライセンスは同梱の表記に従います。
