# ArduBlockの準備

## 事前準備

Arduino IDEをインストール済であること。
動作確認はWindows/Linuxで行った。

## ダウンロード

以下Webから最新版を持ってくる。

- [github > taweili > ardublock](https://github.com/taweili/ardublock/releases)

2017/10/22時点では、beta-20170414が最新版だった。

ダウンロードしたardublock-all-master-beta-20170414.jarを[arduino]/tools/ArduBlockTool/toolに格納する。

([arduino]はArduino IDEのスケッチブックを保存するディレクトリ。環境変数で確認可能。)

![Arduino IDEにArduBlockが追加されている](images/ardublock/arduino_menu_with_ardublock.png)

## ArduBlockの起動

Arduino IDEのツールバーから「ArduBlock」を選択する。

![Arduino IDEにArduBlockが追加されている](images/ardublock/arduino_menu_with_ardublock.png)

## LEDチカチカ

こんなコードでLEDチカチカを実現できる。
なお、作ったソースコードは「Arduinoにアップロード」を選択することで転送できる。

![LEDチカチカ](images/ardublock/ardublock_led_blink.png)

## 赤外線を使えるようにする

1. [IRremote.zip](https://github.com/z3t0/Arduino-IRremote/releases)をダウンロード
1. 下記メニューからzipファイルを選択してインストール
    > スケッチ > ライブラリをインクルード > zip形式のライブラリをインストール
1. [arduino]/libraries/IRremote/ フォルダの「IRremote.h」を「IRremote00.h」にコピー
    ([arduino]はArduino IDEのスケッチブックを保存するディレクトリ。環境変数で確認可能。)

## RCミニ四駆のサンプル

以下のサンプルをご使用ください
[サンプル](https://github.com/rc-mini4wd-workshop-2017/ardublock_diag)

## Link

- [github > taweili > ardublock](https://github.com/taweili/ardublock)
- [ardublock.com](http://blog.ardublock.com/)
