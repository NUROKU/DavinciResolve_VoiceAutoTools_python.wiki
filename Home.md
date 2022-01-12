
## 概要

Davinci Resolveでソフトウェアトーク動画を作りやすくするためのスクリプト群

今できること：
・音声ファイルとの同期
・Text+の自動配備
・srtファイルの作成

今できないけどやりたいこと：
・fcpxmlファイルの作成
・設定やファイル作成のGUI化
・Reactorへの申請

***

## ざっくりとした流れ

* Compフォルダ配下のスクリプトからUsecase実行
* UsecaseでConfigの取得とDomain配下のスクリプト実行
* Domainはドメインモデルのようなもの、EntityとかValueObjectが混在してる。

***

## ざっくりとしたフォルダごとの説明

* Scripts/Comp

DavinciResolveから実行するスクリプト群、UIの実装とUsecaseのスクリプト実行はここから行う予定。

* Usecase

1ファイル1役割、あくまでConfigの取得とDomain配下のスクリプトの実行のみ。

* 

