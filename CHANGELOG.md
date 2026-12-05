# 更新履歴 / Changelog

## v0.5.1（2026-12-05）
- 公開版のファイルから、開発用の隠し部分（表示されていない要素とそのコード）を実際に取り除きました。動作や機能の変更はありません
- Removed the development-only hidden parts (invisible elements and their code) from the public file for real. No changes to behavior or features

## v0.5.0（2026-12-05）
- 画面を一新しました（レイアウトと配色を整理し、少ないスクロールで使えるようにしました）
- 編集の仕組みを変更しました: 全ブロックのパラメーターと ON/OFF を編集でき、ブロックを切り替えても編集は保持されます
- SysEx は「各ブロックで今鳴っている Slot の変更分だけ」を生成するようにしました（Slot の切替は含みません）。上限は 128 バイトで、入れるブロックを番号ボタンで選べます
- リグ読み込み直後に、全ブロックの Slot を先読みするようにしました（読み込み直後は数秒だけ音がミュートされます）
- 本体のつまみで変えた値を、「本体の値を取得」で取り込めるようにしました
- エフェクトの変更、本体への保存、リグ設定と Rig Mode の変更は「準備中」とし、将来の機能拡張に回しました
- The UI has been redesigned (layout and colors reorganized; less scrolling)
- New editing model: parameters and ON/OFF can be edited on all blocks, and edits are kept when you switch blocks
- SysEx now contains just the changes in the Slot each block is playing now (no Slot switching). The limit is 128 bytes, and you pick the blocks with the numbered buttons
- All Slots are pre-read right after a rig loads (the sound mutes for a few seconds while this runs)
- Knob tweaks made on the unit can be pulled in with "Get values from unit"
- Changing effects, saving to the unit, rig settings and Rig Mode are marked "coming soon" and will arrive in a future update

## v0.4.3（2026-12-02）
※ v0.4.2 は公開せず、本版（v0.4.3）にまとめました。v0.4.1 からお使いの方は、本版にそのまま差し替えてください。
- プログラムを切り替えたあと、ブロックごとの Slot の基準が新しいプログラムに合わず、ブロックをクリックすると本体の Slot まで切り替わってしまう問題を修正しました
- 保存 Slot の読み取り位置が1ブロック分ずれていた問題を修正しました（ヘッダー g16〜g29）
- edit のクリアで、別の Slot が上書きされてしまう問題を修正しました（ホーム Slot にはホーム Slot 自身の取得値を書き、edit が入っていた Slot にはその Slot の取得値を書き戻します）
- Slot の取得中や送信中に状態の読み直しが割り込むと、一時的な Slot をホーム Slot と誤って記録してしまう問題を修正しました（取得中にプログラムが切り替わった場合は、取得を中止します）
- 初めて行くプログラムへ切り替えたときの復元は、状態を読み直してから送るようにしました
- edit 中に本体のフットスイッチでプログラムを切り替えると、edit の破棄と一緒に本体の音も ORIGINAL に戻すようになりました
- 本体のフットスイッチでのプログラム切り替えが、ツール側にも届くようになりました（接続時にセッション開始コマンドを送るようにしました）
- 接続ボタンの行の余白と「取得完了」表示の位置を整えました
- Note: v0.4.2 was never released; its changes are included in this version (v0.4.3). If you are using v0.4.1, please replace it with this version.
- Fixed the per-block baseline Slot not following program switches; clicking a block could switch the device's Slot to the previous program's value
- Fixed saved Slot values being read shifted by one block (header groups g16-g29)
- Fixed clearing an edit overwriting a different Slot (the home Slot now gets its own fetched values, and the Slot the edit lived in gets its own fetched values written back)
- Fixed a temporary Slot being misrecorded as the home Slot when a state re-read interrupted a Slot fetch or an in-flight send (a fetch is now aborted if the program changes mid-fetch)
- Restores for a first-visited program are now sent after the state has been re-read
- Switching programs with the device footswitch while editing now also returns the device sound to ORIGINAL as the edit is discarded
- Program switches made with the device footswitch now reach the tool as well (a session-start command is sent when connecting)
- Tidied the spacing of the connect button row and the position of the fetch-complete indicator

## v0.4.1（2026-12-02）
- edit のクリアで、表示だけでなく本体の音も読み込み時の状態（ORIGINAL）に戻るようにしました
- 試用レポートの送信結果が分かるようにしました（送信中はボタンを無効にし、失敗したときはその旨を表示します。本文は失敗しても残ります）
- 英語表示の残りを整えました（「開発中」タグ、ダウンロードエフェクトの選択肢、本体へ保存欄の見出しとラベル）
- リグ設定エリアの余白を詰めて、少しコンパクトにしました
- Clearing an edit panel now also returns the device sound to the loaded state (ORIGINAL), so the display and the sound agree
- Trial report now shows whether sending succeeded (the button is disabled while sending, failures are reported, and your text is kept on failure)
- Finished the remaining English labels (In development tags, the downloaded-effects option, and the Save to device section)
- Tightened the spacing of the Rig settings area

## v0.4.0（2026-12-02）
- ベータ版の編集モデルを整理: 1ブロックの音色比較と SysEx 書き出しに絞り、ブロックを切り替えると編集は破棄され、本体の音も読み込み時の状態に戻ります（本体を汚しません）
- ORIGINAL は常に ON で鳴るようにし、比較試聴で音が出ないことがないように。ORIGINAL の ON/OFF 表示は廃止
- edit のクリアボタンを両面に追加（その面だけを初期状態に戻します）
- 「元に戻す SysEx」は、変化側の SysEx と対になる内容だけを出すようにしました（変化がなければ空）
- ブロック ON/OFF の SysEx は、読み込んだ保存状態を基準に生成します
- 接続時に本体のモード（Bank）を確認します。確認のため一度リグを切り替えるので、接続前に確認ダイアログを出します。切替に失敗したときも案内を表示します
- 開発中の右 edit エリアは完全に操作不可にし、その SysEx も表示しません
- Beta editing model clarified: single-block tone comparison and SysEx export; switching blocks discards the edit and restores the device to the loaded state
- ORIGINAL now always plays with the block ON for reliable comparison listening; its ON/OFF readout was removed
- Per-face clear buttons, undo SysEx that mirrors the change SysEx, and ON/OFF SysEx generated against the loaded state
- Bank mode is verified on connect (with a confirmation dialog first, since the check switches the rig once); a failed rig switch also shows the guidance

## v0.3.8（2026-11-30）
- SW まわりを開発版に統一: リグ読み込み時に Foot Switch 機能も反映、Looper の SW カードは押せないように
- SW area aligned with the development build: Foot Switch functions now load from the device, and a Looper switch card cannot be pressed

## v0.3.7（2026-11-30）
- Foot Switch の機能プルダウンを SW カードの直下に移設（リグ設定からは削除）。位置で対応が分かるため SW 番号のラベルも廃止
- Foot Switch function dropdowns moved under each SW card (removed from Rig settings); the SW number labels are gone since position shows the pairing

## v0.3.6（2026-11-30）
- リグ設定の並びを開発版に合わせ、Rig Mode を先頭に移動
- Rig Mode moved to the top of Rig settings, matching the development build

## v0.3.5（2026-11-30）
- アクセスカウンタ（GoatCounter、クッキーなし）を追加。GitHub の Traffic はリポジトリへの訪問しか数えず、ツール本体の利用は分からなかったため
- Added a privacy-friendly access counter (GoatCounter, no cookies), since GitHub Traffic only counts repository visits

## v0.3.4（2026-11-30）
- 接続案内に「iPhone / iPad（iOS）では Chrome でも動作しません」を明記
- The connect note now states that it does not work on iPhone / iPad (iOS), even in Chrome

## v0.3.3（2026-11-30）
- 「このツールでできること」に、純正アプリ・本体にない利点（差分生成とバイト数メーター、全部が1画面で Rig Mode もその場で切替）を追記
- The "What this tool can do" box now highlights advantages over the official app/device (difference-only generation with a byte meter, everything on one screen including Rig Mode)

## v0.3.2（2026-11-30）
- Tap Tempo を直近4クリックの平均で計算するよう変更（従来は2クリックから送信）
- Tap Tempo now averages the last 4 taps (previously sent from 2 taps)

## v0.3.1（2026-11-30）
- リグ設定の配置を変更（Rig Volume と Tempo を同じ行に＋TAP ボタン追加、EXT Pedal と EXT Switch を横並びに）
- 接続ボタンの表記を「NEURIGと接続」に変更
- Rig settings layout updated (Rig Volume and Tempo on one row with a TAP button; EXT Pedal and EXT Switch side by side)
- Connect button renamed to "Connect to NEURIG"

## v0.3.0（2026-11-30）
- UI の英語対応（右上のプルダウンで日本語 / English を切替。ブラウザの言語で初期表示が決まります）
- English UI added (language switch at the top right; initial language follows your browser)

## v0.2.11（2026-11-30）
- リグ選択の連動（接続時に本体の現在リグを表示、変更で本体も切替、読み込み時の無駄な切替を省略）
- プレビュー切替でエフェクト削除が本体に反映されない問題を修正
- Rig selector now follows the device (shows the current rig on connect, switches the device when changed, skips redundant switching on load)
- Fixed effect deletion not being applied to the device when switching panels

## v0.2.10（2026-11-30）
- ダウンロードモデル2種（Ampeg B15 / EDEN WTDI）を公開版から除去（内蔵213種のみに）
- Removed 2 downloaded models from the public build (213 built-in effects)

## v0.2.9（2026-11-30）
- 応援ボタン・応援セクションに英語併記
- English text added to the support section

## v0.2.8（2026-11-30）
- 注意書き（非公式バナー／オートセーブ警告／ベータ案内／接続案内／免責）に英語併記
- English text added to the caution banners and disclaimer

## v0.2.7（2026-11-29）
- OGP 画像を変更
- Updated the OGP image

## v0.2.6（2026-11-29）
- OGP（SNS シェア用メタタグと画像）を追加
- Added OGP meta tags and image

## v0.2.5（2026-11-29）
- 接続の注意書きを見やすくボックス化
- Connection note restyled

## v0.2.4（2026-11-29）
- 「このツールでできること」の案内枠を追加
- Added the "What this tool can do" box

## v0.2.3（2026-11-29）
- リグ設定のストンプSW割り当てプルダウンを削除（SW割り当てボタンに一本化）
- Removed the stomp SW dropdowns (use the Assign SW button instead)

## v0.2.2（2026-11-29）
- ベータ案内バナーの文面を修正
- Beta banner wording fix

## v0.2.1（2026-11-29）
- 「開発を応援する」セクションを追加
- Added the support section

## v0.2.0（2026-11-29）
- 不具合レポートフォームを組み込み（版・ログが自動で添付されます）
- 編集まわりの最新改修を反映
- Built-in bug report form (version and log attached automatically)
- Latest editor improvements

## v0.1.0（2026-11-29）
- 初版公開。左パネルでの編集と SysEx 生成、右パネルは表示のみ
- First public beta. Editing and SysEx generation on the left panel; right panel is display-only
