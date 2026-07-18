# PDF Desktop for Android

PDF Desktop Android版の署名済み配布ファイルです。

このリポジトリには、Android向けAPKとアプリ内更新用の`feed.json`だけを置いています。元のソースコード、Git履歴、署名鍵、認証情報、ユーザー文書は含まれていません。

## 最新版

- バージョン: 0.1.0（versionCode 1000）
- APK: [pdf-desktop-android-0.1.0.apk](https://raw.githubusercontent.com/sakayori-dental/pdf-desktop-android-updates/main/pdf-desktop-android-0.1.0.apk)
- APK SHA-256: `ca4c424dfa076c5bc74e5335dd9e2adae0e02de67348221c26be421cca0af291`
- 署名証明書 SHA-256: `f34d679957a7af935f5b4dc4832f62c5fa2ba0020ea1ed46058162c0c14d13c1`
- パッケージ名: `com.sakayoridental.pdfdesktop`

## インストール

1. Android端末で上のAPKをダウンロードします。
2. Androidの案内に従い、この配布元からのアプリのインストールを一時的に許可します。
3. APKを開いてインストールします。
4. PDFを開く際に「PDF Desktop」を選びます。必要なら「常時」を選択すると既定のPDFアプリになります。

## アップデート

アプリは起動時に`feed.json`を確認します。新しい版がある場合は、アプリ内の「アップデート」ボタンからダウンロードできます。APKのサイズ、SHA-256、パッケージ名、versionCode、署名証明書が検証され、最後のインストール確認はAndroidが表示します。

## 公開範囲

APKはAndroidの実行形式であり、第三者が逆コンパイルして処理や画面素材をある程度解析することは可能です。ただし、元の非公開ソースリポジトリとそのGit履歴はこのリポジトリへコピーしていません。
