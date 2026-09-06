<div align="center">

# Dinh Phong Nguyen

**ベトナム国家大学ホーチミン校 情報技術大学（UIT）・情報技術専攻**  
Webアプリケーション開発 · ブラウザ拡張機能 · AI活用

[English](./README.md) · [日本語](./README.ja.md)

</div>

---

## 自己紹介

ベトナム国家大学ホーチミン校 情報技術大学（UIT）で情報技術を学んでいる大学生です。**2028年卒業予定**です。

個人開発を中心に、WebアプリケーションやChrome拡張機能を開発しています。現在は特に以下の分野に取り組んでいます。

- **TypeScript / React / Next.js** を用いたWebアプリケーション開発
- **PostgreSQL / MongoDB / libSQL / IndexedDB** を活用したデータ設計
- 外部APIやAI機能を組み込んだユーザー向けサービス
- パフォーマンス、アクセシビリティ、プライバシー、障害時の継続性を意識した実装
- 将来日本でソフトウェアエンジニアとして働くための日本語学習

> 課題を理解し、適切な技術を選び、実際に使える形まで作り切ることを大切にしています。

## 主な成果物

### YomuJi（読む字）— 日越辞典・日本語学習プラットフォーム

辞書検索、漢字学習、読解支援、文法機能、AI解説を一つにまとめた日本語学習Webアプリケーションです。

**主なポイント**
- **196,583語の語彙、10,355字の漢字、31,571件の例文**を収録
- 漢字・かな・ローマ字・ベトナム語訳を横断する統合検索
- PostgreSQL / libSQLによるサーバー検索と**IndexedDBによるオフラインフォールバック**
- 漢字筆順アニメーション、読解支援、音声機能
- AIを用いた文脈付き漢字解説

**技術:** Next.js · React · TypeScript · Tailwind CSS · PostgreSQL / Supabase · Turso / libSQL · IndexedDB · AI API

**Repository:** https://github.com/epauengi/YomuJi

---

### Giáo xứ Hội An — カトリック信徒・訪問者向けWebポータル

ホイアンのカトリック信徒や訪問者が、ミサ時間、記事、各種案内などを確認できるWebポータルです。

**主なポイント**
- 次回ミサ時間のリアルタイム計算
- 保護された管理画面と記事管理機能
- 認証と多層的なアクセス制御
- 検索・絞り込み、ベトナム語スラッグ生成、コンテンツキャッシュ
- 読みやすさとアクセシビリティを意識したレスポンシブUI

**技術:** Next.js · React · TypeScript · Tailwind CSS · MongoDB · Mongoose · Auth.js · Zod

**Repository:** https://github.com/epauengi/giaoxuhoian  
**Live:** https://giaoxuhoian.vercel.app

---

### DocUnchain — Chromeドキュメント出力拡張機能

**公開されている、または利用許可のある**WebドキュメントをローカルでPDF/PPTXとして出力するChrome Manifest V3拡張機能です。

**主なポイント**
- 複数のWebドキュメント閲覧サービスに対応
- ブラウザ内でPDF/PPTXをローカル生成
- DocUnchain独自のアップロードサーバーを持たないプライバシー重視の設計
- background / content / popupを分離したChrome拡張機能アーキテクチャ

**技術:** JavaScript · Chrome Extension API · Manifest V3 · jsPDF · PptxGenJS

**Repository:** https://github.com/epauengi/DocUnchain

---

### FuuCine — 映画ディスカバリーUI

ビジュアル表現、API連携、アクセシビリティ、パフォーマンスを重視して開発したReactベースの映画Webアプリケーションです。

**主なポイント**
- ネイティブ **WebGL / GLSL** によるプロジェクター演出
- IMDb評価取得の多段フォールバックとキャッシュ
- キーボード操作・フォーカス管理を考慮したモーダルUI
- レスポンシブな検索・絞り込み・作品閲覧体験

**技術:** React · TypeScript · Vite · Tailwind CSS · SWR · Framer Motion · WebGL / GLSL

**Repository:** https://github.com/epauengi/fuucine  
**Live:** https://fuucine.vercel.app

## 技術スタック

| 分野 | 技術 |
| --- | --- |
| **言語・Web** | TypeScript, JavaScript, HTML, CSS |
| **フロントエンド** | React, Next.js, Tailwind CSS, Vite, Motion / Framer Motion |
| **データ** | PostgreSQL / Supabase, MongoDB / Mongoose, Turso / libSQL, IndexedDB |
| **ブラウザ・グラフィックス** | Chrome Extension API, Web APIs, WebGL / GLSL |
| **テスト・品質** | Node.js Test Runner, Playwright, アクセシビリティを意識したUI実装 |
| **ツール・デプロイ** | Git, GitHub, Vercel |

## その他のプロジェクト

- **ColorGrab** — WCAGコントラスト計算やモダンな色形式変換に対応した、プライバシー重視のChrome向けCSSインスペクター。
- **FuuManga** — 複数API、クライアント側の読書履歴保存、アクセシビリティ、自動テストに対応したレスポンシブ漫画リーダー。
- **Portfolio** — Next.js / TypeScriptで構築した個人ポートフォリオ。

## 現在取り組んでいること

- フルスタックWebアプリケーションの設計・バックエンド基礎の強化
- クラウドインフラとアプリケーションセキュリティの学習
- 信頼性・保守性・ユーザー体験を意識したプロダクト開発
- **JLPT N3取得を目標とした日本語学習**

## ポートフォリオ

**Personal Portfolio:** https://epauengi.github.io/  
**GitHub:** https://github.com/epauengi

---

<div align="center">

**2028年卒のWeb・アプリケーション開発職を志望しています。**

</div>
