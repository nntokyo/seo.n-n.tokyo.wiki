# SEO Analyzer Wiki

**SEO Analyzer** は、SEO・AEO・AIO・LLMO・GEOを一体で診断する個人開発のオープンソースプロジェクトです。公開サイトは [seo.n-n.tokyo](https://seo.n-n.tokyo)、ソースコードは [nntokyo/seo.n-n.tokyo](https://github.com/nntokyo/seo.n-n.tokyo) で公開しています。

このWikiは、リポジトリの `docs/` と `README.md` にある設計・運用資料を読みやすく整理したものです。APIキー、OAuthクライアントシークレット、パスワードなどの実値は掲載しません。

## はじめに

- [[Getting Started|Getting-Started]]
- [[プロジェクト概要|Overview]]
- [[プロジェクトの背景|Project-Background]]
- [[OSS支援制度と申請準備|OSS-Support-Programs]]

## システム設計

- [[システム基本設計|Basic-Design]]
- [[SEO評価エンジン|SEO-Analysis-Engine]]
- [[データベース設計|Database-Design]]
- [[API仕様|API-Specification]]
- [[UI・UX設計|UI-UX-Design]]

## 分析・Google連携

- [[AI・GEO最適化|AI-GEO-Optimization]]
- [[Google公式API連携|Google-Official-APIs]]
- [[メタ情報不具合検知|Meta-Defect-Detection]]
- [[クローラー・スクレイピング|Crawler-and-Scraping-Engine]]

## 運用

- [[運用・インフラ・セキュリティ|Operations-and-Security]]
- [[Google AdSense・広告表示・プライバシー運用|AdSense-and-Privacy]]
- [[GitHub Webhook設定|GitHub-Webhook-Setup]]

## 公開リポジトリの取り扱い

- シークレットは本番サーバーの環境変数で管理します。
- `.env`、APIキー、OAuthクライアントシークレット、サービスアカウントJSONはコミットしません。
- Wikiには再現可能な設定手順と環境変数名だけを記載します。
- 本番環境はVercelではなく、セルフホストのPM2・Caddy・PostgreSQLで運用します。
