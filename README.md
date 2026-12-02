# SysEx Builder for NEURIG

ZOOM NEURIG 用の SysEx ビルダー（非公式・個人制作）。NEURIG 本体からリグを読み込み、パラメーターを調整して、Mvave Chocolate Plus などの外部フットスイッチに仕込むための SysEx を生成するツールです。純正アプリではできない「SysEx の書き出し」ができます。

UI は日本語 / English の切替に対応しています（右上のプルダウン。ブラウザの言語で初期表示が決まります）。The UI is available in Japanese and English (dropdown at the top right).

## 使い方

1. Chrome / Edge でこのページを開く（Safari は SysEx 非対応のため使えません。iPhone / iPad（iOS）では Chrome でも動作しません）
2. PC と NEURIG を USB 接続し、NEURIG 本体の Bluetooth（アプリ接続）を切る
3. [接続] → [リグ読み込み] → パラメーターを調整すると SysEx が生成される
4. 生成された SysEx をコピーして Chocolate Plus に貼り付ける

## できること

- リグの読み込みとパラメーター編集（変更は本体へ即送信）
- 差分のみの SysEx 生成（バイト数メーター付き、Chocolate Plus のバイト予算に収まる形）
- 元に戻す SysEx の生成
- SW バー（プログラム切替 / On/Off Control の再現）
- リグ設定の変更（音量・テンポ・EXT Pedal / Switch・フットスイッチ機能など）
- 全部が1画面（本体では奥のメニューにある Rig Mode の切替も、ページを潜らずその場でできます）

## できないこと（ベータ版）

- 本体への保存（保存は本体側の操作が必要です）
- ルーパーの操作
- Bluetooth 接続（USB のみ）

## 注意

- 本体のオートセーブは OFF にして使ってください。ON のままだと試聴や送信のたびに現在のリグが上書きされる危険があります
- 大切なデータは事前にバックアップしてください

## 免責

本ツールは個人が趣味で作った非公式のサードパーティ製ツールです。株式会社ズーム（ZOOM）およびその関連会社とは一切関係がなく、ZOOM の承認・推奨を受けたものではありません。「NEURIG」「ZOOM」は株式会社ズームの商標または登録商標です。本ツールに関する問い合わせを ZOOM に行わないでください。ZOOM は本ツールについて案内・サポートできません。本ツールの利用は自己責任でお願いします。本体データ（リグ等）の消失・変更について作者は責任を負いません。

## 応援

開発の応援はこちらから: [応援する](https://square.link/u/E52aGngs)

## バージョン

v0.4.3（ベータ版）

---

# SysEx Builder for NEURIG (English)

An unofficial, fan-made SysEx builder for the ZOOM NEURIG. It loads a rig from the unit, lets you tweak parameters, and generates SysEx you can paste into an external footswitch such as the Mvave Chocolate Plus — something the official app cannot do.

## Usage

1. Open this page in Chrome / Edge (Safari does not support SysEx; it does not work on iPhone / iPad (iOS), even in Chrome)
2. Connect the NEURIG to your PC via USB, and turn off the unit's Bluetooth (app connection)
3. [Connect] → [Load Rig] → adjust parameters; SysEx is generated as you edit
4. Copy the generated SysEx into your Chocolate Plus

## What it can do

- Load a rig and edit parameters (changes are sent to the unit live)
- Export edits as SysEx for an external footswitch — one-press multi-switching the official app cannot do
- Difference-only SysEx generation with a byte meter, sized for the Chocolate Plus budget
- "Undo SysEx" generation to return to the pre-edit state
- SW bar (program switching / On/Off Control)
- Rig settings (volume, tempo, EXT Pedal / Switch, footswitch functions)
- Everything on one screen — even Rig Mode, buried deep in the unit's menus, is right there

## Notes

- Turn the unit's Auto Save OFF while using this tool. With Auto Save ON, every audition or edit may overwrite the current rig.
- Back up your data before use.

## Disclaimer

This is an unofficial third-party tool made by an individual as a hobby. It is not affiliated with, endorsed, or sponsored by Zoom Corporation. "NEURIG" and "ZOOM" are trademarks of Zoom Corporation. Please do not contact ZOOM about this tool. Use at your own risk; the author is not responsible for any loss or alteration of data on your unit.

*The UI is available in Japanese and English (switch at the top right).*
