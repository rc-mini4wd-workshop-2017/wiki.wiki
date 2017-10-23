## 事前準備

Arduino IDEをインストール済であること。
動作確認はLinuxで行ったが、Windows・MACでも動作可能なはず。

## ダウンロード

いくつかダウンロードできるWebを見つけたが、
ダウンロード元によって大きくバージョンが異なることが分かった。
そのため、githubからダウンロードすることをお勧めする。

|ダウンロード元                                                               |最新版    |
|:----------------------------------------------------------------------------|---------:|
|[ardublock.com](http://blog.ardublock.com/)                                  | 2013/7/12|
|[私家版 Ardublock](http://n.mtng.org/ele/arduino/ardublock.html)             | 2013/7/12|
|[github > taweili > ardublock](https://github.com/taweili/ardublock/releases)| 2017/4/14|

というわけで，以下Webから最新版を持ってくる。

- [github > taweili > ardublock](https://github.com/taweili/ardublock/releases)

2017/10/22時点では、beta-20170414が最新版だった。

ダウンロードしたardublock-all-master-beta-20170414.jarを[arduino]/tools/ArduBlockTool/toolに格納する。

([arduino]はArduino IDEのスケッチブックを保存するディレクトリ。環境変数で確認可能。)

![Arduino IDEにArduBlockが追加されている](wiki/images/arduino_menu_with_ardublock.png)

## ArduBlockの起動

Arduino IDEのツールバーから「ArduBlock」を選択する。

![Arduino IDEにArduBlockが追加されている](wiki/images/arduino_menu_with_ardublock.png)

## LEDチカチカ

こんなコードでLEDチカチカを実現できる。
なお、作ったソースコードは「Arduinoにアップロード」を選択することで転送できる。

![LEDチカチカ](ardublock/wiki/images/ardublock_led_blink.png)

## 赤外線を使えるようにする

1. [IRremote.zip](https://github.com/z3t0/Arduino-IRremote/releases)をダウンロード
1. 下記メニューからzipファイルを選択してインストール
    > スケッチ > ライブラリをインクルード > zip形式のライブラリをインストール
1. [arduino]/libraries/IRremote/ フォルダの「IRremote.h」を「IRremote00.h」にコピー
    ([arduino]はArduino IDEのスケッチブックを保存するディレクトリ。環境変数で確認可能。)

## Link

- [github > taweili > ardublock](https://github.com/taweili/ardublock)
- [ardublock.com](http://blog.ardublock.com/)
