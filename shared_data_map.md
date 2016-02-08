# 各デバイス共有データマップ

## 各デバイス間同期方法

### wear <-> handheld
DataAPIによる同期。後述表のkeyとtypeを使用。

### handheld <-> server
Bluetoothにより通達。送信方法は通信フォーマットを参照。

## DataMap

 key      | type        | 備考              | format
----------|-------------|-------------------|-----------------------
scene     | string      | シーン情報         | "scene:ex"
ready     | boolean     | 準備完了状態       | 
vibrator  | integer     | バイブ時間         |