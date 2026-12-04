# SysEx Builder for NEURIG

ZOOM NEURIG 用の SysEx ビルダー（非公式・個人制作）。NEURIG 本体からリグを読み込み、パラメーターを調整して、Mvave Chocolate Plus などの外部フットスイッチに仕込むための SysEx を生成するツールです。純正アプリではできない「SysEx の書き出し」ができます。

UI は日本語 / English の切替に対応しています（右上のプルダウン。ブラウザの言語で初期表示が決まります）。The UI is available in Japanese and English (dropdown at the top right).

## 使い方

1. Chrome / Edge でこのページを開く（Safari は SysEx 非対応のため使えません。iPhone / iPad（iOS）では Chrome でも動作しません）
2. PC と NEURIG を USB 接続し、純正アプリが Bluetooth でつながっている場合はアプリで切断する
3. [接続] → [リグ読み込み] → パラメーターを調整すると SysEx が生成される
4. 生成された SysEx をコピーして Chocolate Plus に貼り付ける

## できること

- リグの読み込みと、全ブロックのパラメーター・ON/OFF 編集（変更は本体へ即送信。ブロックを切り替えても編集は保持されます）
- 各ブロックで今鳴っている Slot の変更分だけの SysEx 生成（上限 128 バイト、Chocolate Plus に収まる形。入れるブロックを番号ボタンで選べます）
- 元に戻す SysEx の生成
- 本体のつまみで変えた値を「本体の値を取得」で取り込み
- SW バー（プログラム切替 / On/Off Control の再現）

## できないこと（ベータ版）

- 本体への保存（準備中。保存は本体側の操作が必要です）
- エフェクトの変更（準備中。将来の機能拡張で対応予定）
- リグ設定（音量・テンポ・EXT Pedal / Switch・フットスイッチ機能など）と Rig Mode の変更（準備中）
- ルーパーの操作
- Bluetooth 接続（USB のみ）

## 注意

- 本体のオートセーブは OFF にして使ってください。ON のままだと試聴や送信のたびに現在のリグが上書きされる危険があります
- リグ読み込み直後は数秒だけ音がミュートされます（全ブロックの Slot を先読みしている間です）
- 大切なデータは事前にバックアップしてください

## 免責

本ツールは個人が趣味で作った非公式のサードパーティ製ツールです。株式会社ズーム（ZOOM）およびその関連会社とは一切関係がなく、ZOOM の承認・推奨を受けたものではありません。「NEURIG」「ZOOM」は株式会社ズームの商標または登録商標です。本ツールに関する問い合わせを ZOOM に行わないでください。ZOOM は本ツールについて案内・サポートできません。本ツールの利用は自己責任でお願いします。本体データ（リグ等）の消失・変更について作者は責任を負いません。

## 応援

開発の応援はこちらから: [応援する](https://square.link/u/E52aGngs)

## バージョン

v0.5.0（ベータ版）

---

# SysEx Builder for NEURIG (English)

An unofficial, fan-made SysEx builder for the ZOOM NEURIG. It loads a rig from the unit, lets you tweak parameters, and generates SysEx you can paste into an external footswitch such as the Mvave Chocolate Plus — something the official app cannot do.

## Usage

1. Open this page in Chrome / Edge (Safari does not support SysEx; it does not work on iPhone / iPad (iOS), even in Chrome)
2. Connect the NEURIG to your PC via USB, and if the official app is connected over Bluetooth, disconnect it in the app
3. [Connect] → [Load Rig] → adjust parameters; SysEx is generated as you edit
4. Copy the generated SysEx into your Chocolate Plus

## What it can do

- Load a rig and edit parameters and ON/OFF on all blocks (changes are sent to the unit live; edits are kept when you switch blocks)
- Export edits as SysEx for an external footswitch — one-press multi-switching the official app cannot do
- SysEx of just the changes in the Slot each block is playing now (up to 128 bytes, sized for the Chocolate Plus; pick the blocks with the numbered buttons)
- "Undo SysEx" generation to return to the pre-edit state
- Pull in knob tweaks made on the unit with "Get values from unit"
- SW bar (program switching / On/Off Control)

## Not available (beta)

- Saving to the unit (coming soon; please save from the unit itself)
- Changing effects (coming in a future update)
- Rig settings (volume, tempo, EXT Pedal / Switch, footswitch functions) and Rig Mode (coming)
- Looper control
- Bluetooth connection (USB only)

## Notes

- Turn the unit's Auto Save OFF while using this tool. With Auto Save ON, every audition or edit may overwrite the current rig.
- Right after a rig loads, the sound mutes for a few seconds while every Slot is pre-read.
- Back up your data before use.

## Disclaimer

This is an unofficial third-party tool made by an individual as a hobby. It is not affiliated with, endorsed, or sponsored by Zoom Corporation. "NEURIG" and "ZOOM" are trademarks of Zoom Corporation. Please do not contact ZOOM about this tool. Use at your own risk; the author is not responsible for any loss or alteration of data on your unit.

*The UI is available in Japanese and English (switch at the top right).*
