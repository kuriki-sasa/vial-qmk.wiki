# Introduction
MCU-BTモジュール間はUART上のATコマンドで通信している。  
ATコマンドはMCUから各種モジュールのBTやWifiを制御するために使用されるプロトコルだが、"+"以降の拡張コマンドは各社様々なのでモジュールごとにサポートしているコマンドが異なる。  
TPS40が搭載しているBTモジュールがサポートしている拡張コマンドの仕様書は発見できなかった。  
そのため実機の通信からプロトコルを解析する必要がある。

# コマンド一覧
| Command          | Payload               | Sender | Description                                             |
| ---------------- | --------------------- | ------ | ------------------------------------------------------- |
| OK               | -                     | 両方    | 共通の成功応答コマンド。                                      |
| AT               | -                     | MCU    | ATコマンドに対応しているかどうかを確認する。応答はOK。               |
| AT+UART=         | ボーレート               | MCU    | UARTのボーレートを設定する。 応答はOK。                         |
| AT+UART?         | -                     | MCU    | UARTのボーレートを問い合せる。 応答はボーレート通知の後にOK。         |
| +UART:           | ボーレート               | Module | 設定されたボーレートを通知する。                                |
| AT+VERSION?      | -                     | MCU    | バージョンを問い合せる。応答はバージョン通知の後にOK。                |
| +VERSION:        | バージョン文字列          | Module | バージョンを通知する。                                        |
| AT+NAME=         | デバイス名               | MCU    | デバイス名を設定する。応答はOK。                               |
| AT+NAME?         | -                     | MCU    | デバイス名を問い合わせる。応答はデバイス名通知の後にOK。              |
| +NAME:           | デバイス名               | Module | デバイス名を通知する。                                       |
| AT+AUTOIDLE=     | DISABLE(ENABLEもある？) | MCU    | IDLEモード設定？ 実機では無効にしている。応答はOK。                |
| AT+IDLETIMES=    | 時間（秒？）             | MCU    | IDLE時間設定？ 実機では600を指定している。応答はOK。               |
| AT+AUTOIDLE?     | -                     | MCU    | IDLEモード設定を問い合わせる。応答はIDLEモード通知の後にOK。         |
| +AUTOIDLE:       | IDLEモード設定？         | Module | IDLEモード設定を通知する。実機ではAUTO600が通知される。            |
| AT+VIDPID=       | VIDとPID              | MCU    | VIDとPIDを設定する。応答はOK。                                |
| AT+VIDPID?       | -                     | MCU    | VIDとPIDを問い合わせる。応答はVID/PID通知の後にOK。              |
| +VIDPID:         | VIDとPID              | Module | VIDとPIDを通知する。                                        |
| AT+EVENT=        | 通知するイベントの設定？    | MCU    | 詳細不明。他のコマンドからすると設定系なので、通知するイベントの設定か？ 応答はOK。 |
| AT+AUTOEVENT=    | ENABLE(DISABLEもある？) | MCU    | 通知自体の有効無効設定？ 実機ではENABLEを送信している。応答はOK。     |
| AT+HID=          | キーコード              | MCU    | 入力キーを送信する。キーコード？ HIDスキャンコード？ 内容については別途まとめる。        |
| AT+KEYBOARD=     | BTスロット番号(1-3)      | MCU    | 接続先を切り替える。応答はOK。 |
| AT+DISCOVER=     | BTスロット番号(1-3)      | MCU    | ペアリング開始を要求する。応答はOK。 |