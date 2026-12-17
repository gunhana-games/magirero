# 音にまぎれろ

試験中、おならがしたい。せき・くしゃみ・電車・雷。物音にまぎれて、バレずに出しきれ。
がまんするほど音も点も大きくなる。がまんしすぎると暴発する。
ブラウザで遊べる無料ゲームです。

▶ **遊ぶ：https://gunhana.com/magirero/**

## 遊び方

- 画面を押している間、ガスがぬける。はなすと止まる（パソコンはマウスかスペースキー）。
- 出だしの音は小さく、押しつづけると約0.4秒で本来の大きさになる（本来の大きさは、たまっているほど大きい）。たくさんたまっていても、小さい物音の間に少しだけ逃がせる。
- ガスは自分の服に下からたまっていく（黄 → オレンジ → 赤く点滅）。右の柱が物音。黄色い線（今出る音の大きさ）が、右の青い柱の中にある間はバレない。はみ出すと線が赤くなる。
- 静かな時に出すと、約0.3秒でバレる。一瞬のはみ出しは、ふり向かれるだけ（黒板の目が開く）。3回ふり向かれたらおしまい。
- 試験官が見回りに来る。近いほど耳がよくなり、小さい物音ではかくれない（「物音」の柱が赤くけずれる）。途中で引き返すこともある。
- たまに、ほかの人が先におならをする。みんながその人を見てざわつく間は出し放題。静まる時に出しているとバレる。
- たまに、見回り中の試験官のスマホが鳴る。あわてている間は耳がきかない。1回止まって、また鳴る。
- ある程度ためてからかくすと、×2、×3… と倍率が上がる。ふり向かれると ×1 に戻る。
- かくした音が大きいほど、ためてから出すほど高得点。30秒たつとチャイムが鳴り、その間が最後のチャンス。
- 最後までバレないと、点数が高いほど、まわりの人がにおいでたおれる（13000点以上で試験官もたおれる）。
- バレた時は、音の大きさで絵が変わる（じとっと見られる → 全員がぎょっとする → 答案が飛んで窓にひびが入る）。
- ガスがたまっているのに、逃がせる物音がしばらく来ていない時は、次に必ず使える物音が来る（運だけで負けないように。`scenes.js` の `helpGas` など）。

## ファイル

- `index.html` … ゲーム本体（絵は全部コードで描いている）
- `scenes.js` … 数値（ガスのたまる速さ・物音の種類と大きさ・点数）と、称号・ことば
- `audio.js` … 効果音を埋めこんだもの（手では直さない）
- `font.js` … 使う文字だけを書体から取り出して埋めこんだもの（手では直さない）
- `assets/*OFL.txt` … 書体のライセンス文（書体といっしょに置く決まり）
- `tools/` … 音と書体を作り直す道具（**公開しない**）
- `素材_音/` … 効果音の元のファイル（**公開しない**）
- `ogp.png` / `icon.png` … SNSのカード画像とアイコン（`tools/build_images.py` で作る）

## 素材（すべて商用利用OK・作者名の表示は不要）

| 素材 | 作者 | ライセンス | 出どころ |
|---|---|---|---|
| 書体 Yusei Magic（黒板の手書き） | The Yusei Magic Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/yuseimagic |
| 書体 Shippori Mincho B1（結果のことば・ボタン） | The Shippori Mincho Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/shipporiminchob1 |
| 書体 Dela Gothic One（大きな数字・見出し） | The Dela Gothic Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/delagothicone |
| 会場の音・チャイム・電車・飛行機・足音・スマホのふるえる音と着信音・バレた時の音・会場のざわめき（examination1／school-chime1／train-pass1／airliner-pass1／walk-leather-shoes1／mobile-phone-vibration1／mobile-phone-ringtone1／shock1／stadium-buzz1） | 効果音ラボ | 効果音ラボの利用規約（商用OK・表示不要） | https://soundeffect-lab.info/ |
| おなら（長い） long_painful_fart.wav | Jeffro45 | CC0 | https://freesound.org/s/187621/ |
| おなら（出はじめ・小） Fart - Close recording | Sadiquecat | CC0 | https://freesound.org/s/874487/ |
| おなら（出はじめ・大） Fart 6 | Under7dude | CC0 | https://freesound.org/s/163386/ |
| おなら（暴発） Bad Chili Fart.wav | （退会したユーザー） | CC0 | https://freesound.org/s/94989/ |
| せき Strong Double Cough | qubodup | CC0 | https://freesound.org/s/743360/ |
| せきこむ cough.wav | ipe369 | CC0 | https://freesound.org/s/676991/ |
| くしゃみ Sneeze 01.aiff | SoundCollectah | CC0 | https://freesound.org/s/167642/ |
| いすを引く dragging chair on concrete floor, wide room 05 | funkysandwich | CC0 | https://freesound.org/s/871017/ |
| 鉛筆を落とす Pencil Drop | ervintracks | CC0 | https://freesound.org/s/567435/ |
| 雷 Thunder Clap | roboroo | CC0 | https://freesound.org/s/436790/ |
| 紙をめくる Turning page (heavy paper) | xkeril | CC0 | https://freesound.org/s/856497/ |
| どよめき CRWDReac_Crowd Gasping In Surprise, Voiced 01 | ShangusBurger | CC0 | https://freesound.org/s/763875/ |
| お腹が鳴る Stomach growling | Sadiquecat | CC0 | https://freesound.org/s/786693/ |

- ライセンスは 2026-12-15 に各ページで確認した（Freesound は、ページの「Creative Commons 0」の表示を1つずつ確かめた。使ったのは各ページの試聴用 mp3）。
- **作者名の表示が必要な素材（CC-BY など）は使っていない。** 書体だけ、ライセンス文（`assets/*OFL.txt`）をいっしょに置く決まりがある。作りかえた書体なので、名前は `MgChalk` / `MgMincho` / `MgDela` にしてある。

## 作り直し方

- 画面に出る文字を足した時：`PYTHONIOENCODING=utf-8 python tools/build_font.py <3つの書体を置いたフォルダ> .` → `index.html` の `font.js?v=` を1つ増やす。
- 効果音を入れかえる時：`tools/build_audio.py` の表を直して `PYTHONIOENCODING=utf-8 python -I tools/build_audio.py .` → `audio.js?v=` を1つ増やす。
- 絵を直した時：`PYTHONIOENCODING=utf-8 python tools/build_images.py .` で `ogp.png` と `icon.png` を作り直す。最後に保存先を付けると、結果の絵の一覧も出る。
- 物音の大きさ（`db`）を変えた時は、`vol`（スピーカーから出す大きさ）も直す。おならの音と同じものさしで決めてあるので、ずれると「聞こえる大きさ」と「かくれる大きさ」が合わなくなる。
- `scenes.js` を直した時：`index.html` の `scenes.js?v=` を1つ増やす（スマホに古い数値が残らないように）。

## 確認用

- `?seed=123` を付けると、毎回同じ展開になる。
- コンソールの `DBG`：`DBG.S`（状態）、`DBG.CFG`（数値）、`DBG.start()`、`DBG.press()` / `DBG.release()`、`DBG.auto = false` にして `DBG.update(1/60)` で時間を手で進められる。
