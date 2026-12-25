# sosho Bluetooth直接接続版

Prospectorドングル版はそのまま残し、同じキーマップでBluetooth直接接続版もビルドできるようにした構成です。

## ビルドされるもの

- Prospector版（従来どおり）
  - `sosho_dongle` + `prospector_adapter`
  - `sosho_L_trackball` / `sosho_L_trackpad`（Peripheral）
  - `sosho_R_trackball` / `sosho_R_trackpad`（Peripheral）
- Bluetooth直接接続版（追加）
  - `sosho_R_bt_central`：右手がCentral。PC/iPad等へ直接Bluetooth接続する
  - 左手は従来の `sosho_L_trackball`（Peripheral）をそのまま使う
- `settings_reset`：ペアリング設定リセット用

右手モジュールは従来どおり封印（SPI/PMW3610無効）のままです。ただし左手トラックボールの入力をCentralで処理するため、右手Centralビルドだけ `CONFIG_ZMK_POINTING=y` と `CONFIG_ZMK_MOUSE=y` を有効化しています。

## Bluetooth直接接続版への切り替え

1. 左手・右手の両方に `settings_reset.uf2` を書き込む
2. 左手に `sosho_L_trackball.uf2` を書き込む
3. 右手に `sosho_R_bt_central.uf2` を書き込む
4. 右手を先に起動して待ち受け状態にし、次に左手を起動して左右間ペアリングする
5. PC/iPadのBluetooth設定で `sosho` を選んでペアリングする
6. キーマップのBTプロファイル切替（BT_SEL 0〜4）で接続先を切り替える

## Prospector版へ戻す

1. 左手・右手・ドングルの設定をリセットする（`settings_reset.uf2`）
2. 左手に `sosho_L_trackball.uf2`、右手に `sosho_R_trackball.uf2` を書き込む
3. ドングルにProspector版ファームウェアを書き込む
4. ドングルを先に起動し、左右を起動してペアリングする

※ Centralがドングルから右手へ変わるため、切り替え時は左右の設定リセットが必要です。キーマップ自体は共通です。
