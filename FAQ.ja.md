# FAQ（日本語）

MaplatEditor に関するよくある質問。

## 目次

- [商用利用できますか?](#商用利用できますか)
- [MaplatEditor のバイナリはどこで手に入りますか?](#maplateditor-のバイナリはどこで手に入りますか)
- [対応OSは何ですか?](#対応osは何ですか)
- [MaplatEditor は npm にありますか?](#maplateditor-は-npm-にありますか)
- [本 Wiki に API-Reference ページがないのはなぜですか?](#本-wiki-に-api-reference-ページがないのはなぜですか)
- [関連項目](#関連項目)

---

## 商用利用できますか?

はい。MaplatEditor は **Apache License 2.0** の下で公開されており、商用利用・
改変・再配布が許可されています。詳細は [README](../blob/master/README.ja.md)
の License 節を参照してください。

## MaplatEditor のバイナリはどこで手に入りますか?

[GitHub Releases ページ](https://github.com/code4history/MaplatEditor/releases)
から取得できます。最新リリースは [README](../blob/master/README.ja.md) の
クイックスタート節へリンクされています。

## 対応OSは何ですか?

MaplatEditor は以下のインストーラーを提供しています:

- Windows (x64)
- macOS (Apple Silicon / arm64)
- macOS (Intel / x64)

Linux ビルドは開発者向けに `pnpm dist:linux` でビルド可能ですが、GitHub の
公式リリースとしては配布していません。ビルドターゲットの完全な一覧は
[ビルドスクリプト](../blob/master/package.json) を参照してください。

## MaplatEditor は npm にありますか?

いいえ。MaplatEditor の `package.json` は `"private": true` であり、npm へは
公開していません。デスクトップアプリとしてインストーラーバイナリを GitHub
Releases から配布しています。

MaplatEditor が内部で使用するライブラリ
（[`@maplat/core`](https://github.com/code4history/MaplatCore)・
[`@maplat/tin`](https://github.com/code4history/MaplatTin)・
[`@maplat/transform`](https://github.com/code4history/MaplatTransform)）は
それぞれ npm へ個別に公開されています。

## 本 Wiki に API-Reference ページがないのはなぜですか?

MaplatEditor は UI アプリであり、公開 API を持つライブラリではありません。
「API」は GUI そのものであり、プログラム的に呼び出すインターフェースはあり
ません。そのため Wiki では API-Reference ページを省略し、MaplatEditor が
データを作成する対象ライブラリの API は
[MaplatCore Wiki](https://github.com/code4history/MaplatCore/wiki) と
[MaplatTin Wiki](https://github.com/code4history/MaplatTin/wiki) へリンク
しています。

---

**[英語版はこちら / Read this page in English](FAQ)**

## 関連項目

- [Home](Home)
- [Concepts.ja](Concepts.ja) — MaplatEditor の役割とデータ形式
- [README](../blob/master/README.ja.md)
