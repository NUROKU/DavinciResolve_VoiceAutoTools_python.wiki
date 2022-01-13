
## 概要

Davinci Resolveでソフトウェアトーク動画を作りやすくするためのスクリプト群

今できること：
* 音声ファイルとの同期
* Text+の自動配備
* srtファイルの作成

今できないけどやりたいこと：
* fcpxmlファイルの作成
* 設定やファイル作成のGUI化
* Reactorへの申請

***

## スクリプトのざっくりとした流れ

1. Compフォルダ配下のスクリプトからUsecase実行
1. UsecaseでConfigの取得とDomain配下のスクリプト実行

***

## ざっくりとしたフォルダの説明

* Scripts/Comp

DavinciResolveから実行するスクリプト群、UIの実装とUsecaseのスクリプト実行はここから行う予定。

* Usecase

1ファイル1役割、あくまで役割はConfigの取得とDomain配下のスクリプトの実行のみ。

* Domain

ドメインモデル、いろいろ混在してるからいつか整理したい

* Config

設定周りはここで管理、UIで設定を変更するとここのConfig.iniが更新される仕組みにしたい


***

連絡先Twitter：@nu_ro_ku