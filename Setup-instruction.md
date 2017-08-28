MaplatEditorは[Electron](https://electron.atom.io/)アプリケーションですので、WindowsのEXEやMacのappファイルにできますが、現在のところ開発中途レベルのクオリティのため公式のバイナリファイルは配布しておりません。  
そのため、利用者はご自身でElectron環境を準備いただく必要があります。

## Node,Electronのインストール
前提となる[Node](https://nodejs.org/)、[Electron](https://electron.atom.io/)などをセットアップします。  
[こちらのページ](http://qiita.com/tashxii/items/0d0de88249bde75ac802)などが参考になります。

## リポジトリのクローン
本リポジトリの[git URL](https://github.com/code4nara/MaplatEditor.git)から、masterブランチをcloneします。

## Submoduleのスリム化
本リポジトリは、[Maplat](https://github.com/code4nara/Maplat/)をサブモジュールとして参照しています。  
そのままでも問題なく動きますが、特にバイナリパッケージングなどを行う場合、全Maplatリポジトリ内のファイルをパッケージングすると、サイズが肥大します。  
そのため、gitのsparse-checkoutという機能を用いて、サブモジュールの一部のみを参照する処理を行います。  
リポジトリ中のメモ[submodule_memo](https://github.com/code4nara/MaplatEditor/blob/master/submodule_memo)にも示しておりますが、その中の項目3.以降の手順
```
$ cd common
$ git config core.sparsecheckout true
$ echo js/ > ../../.git/modules/common/info/sparse-checkout
$ echo css/ >> ../../.git/modules/common/info/sparse-checkout
$ echo tools/ >> ../../.git/modules/common/info/sparse-checkout
$ git read-tree -mu HEAD
```
をクローンしたフォルダで実行してください（Unix系マシンを想定しています、Windowsではechoは同様の処理を手動で行ってください）。  
これで、必要なファイルのみがSubmoduleに残ります。

## 必要npmモジュールのインストール
クローンしたフォルダ直下で、`npm install`を実行してください。  
必要なnpmモジュールがインストールされます。