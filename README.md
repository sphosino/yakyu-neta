# プロ野球 ネタ九回勝負

あだ名の由来、名場面、球場や応援のウラ話を当てる、一人用のプロ野球ネタゲームです。点数よりも「誰かに話したくなるネタ」を拾うことが目的です。

**ここで遊べます → https://sphosino.github.io/yakyu-neta/**

`index.html` をダウンロードしてブラウザで開いても、そのまま遊べます。

## 遊び方

1. ホーム画面で遊び方を選ぶ
   - **いまの話**：最近の話題（毎週月曜に更新）から試合開始
   - **今日は何の日**：今日の日付（なければ一番近い日付）に起きた出来事から試合開始
   - **ごちゃまぜ**：全ネタからランダムに9つ
   - **つながりモード**：同じ人物・球場・球団でつながるネタを、芋づる式にたどる
   - **相手に合わせる**：話す相手の好きな球団と世代を選ぶと、刺さりそうなネタを優先して出す
   - **ジャンルで選ぶ**：あだ名／名場面／球場・応援／助っ人・球団・ウラ話
   - **きほんの9問**：野球をあまり知らない人向け。セ・リーグとパ・リーグ、球団の本拠地、DH、ドラフトなどの基本を問題で覚える
2. 1イニングにつき1ネタ。「誰？」「どれ？」「ホント？ウソ？」のどれかに答える。正解で1点
3. 答えると、由来の話・「話のタネ」・そのまま使える「切り出し方」の一言が出る。知らなかったら「へぇ〜」を押す
4. 9回が終わると、スコアと「今日の話のタネ帳」が出る。タネ帳はコピーして LINE などに貼れる

右上の「**はじめての人へ**」を押すと、セ・パ12球団と本拠地、プロ野球の1年の流れ、試合の基本が1ページで読めます。

一度出会ったネタは**ネタ図鑑**（右上）に集まります。選手や監督の名前（実線の下線）をタップすると**人物カード**が開き、プロフィールと、このゲームに出てくるその人の話が見られます。記録はそのブラウザに保存されます。点線の付いた言葉はタップすると意味が出て、「用語集」からも引けます。

## 中身

- `index.html`：ゲーム本体
- `neta.js`：ネタ（134個。名場面53・あだ名24・球場/応援18・ウラ話15・球団/背番号13・助っ人11。うち78個が日付つきで、1〜12月すべてに出来事がある）
- `ima.js`：いまの話（最近の話題）。毎週月曜に更新する。`asof`（いつ時点の情報か）と `until`（いまの話として出す最終日）を持ち、`until` を過ぎると自動で「あのころの話」になって図鑑に残る
- `people.js`：人物カード（選手・監督106人）。`aka` に呼び方（「ノムさん」「マー君」など）を入れておくと、その呼び方でもタップできる
- `kihon.js`：「はじめての人へ」のページ（12球団と本拠地、1年の流れ、試合の基本）と、きほんの9問の問題（12問。図鑑には入らない）
- `gloss.js`：用語集（252語）。ここに足した言葉は、本文に出てきたときに自動でタップできるようになる

### ネタの足し方

`neta.js` の配列 `NETA` に1件足すだけです。

```js
{"id":"gita",              // 図鑑の記録に使う、ほかと重ならない英数字
 "g":"あだ名",              // ジャンル
 "nick":"ギータ",           // 見出し
 "name":"柳田悠岐",          // 誰・いつ・どこ
 "y":2011,                  // 年（「相手に合わせる」の世代判定に使う）
 "date":"10-12",            // 出来事の月日（任意。「今日は何の日」に使う）
 "teams":["H"],             // 関係する球団（下の記号）
 "tags":["柳田悠岐","川崎宗則"], // 人物・球場など。同じタグのネタが「つながり」になる
 "f":"origin",              // who＝誰？ / origin＝どれ？ / tf＝ホント？ウソ？
 "q":"問題文",
 "opts":["正解","ハズレ","ハズレ"], "ans":0,   // tf のときは代わりに "tf":true か false
 "story":"由来の話",
 "tane":"話のタネ（一言）",
 "open":"話の切り出し方（話し言葉の一言目）"}
```

球団の記号：G巨人 T阪神 D中日 C広島 Sヤクルト DB横浜DeNA H福岡ソフトバンク L埼玉西武 Bsオリックス Mロッテ F日本ハム E楽天（前身の球団も同じ記号。近鉄はBs、南海・ダイエーはH）

## 出典

由来や経緯は、報道や資料で確認できたものだけを入れています。主な出典は次のとおりです。

- 各選手・出来事の Wikipedia 日本語版（佐々木主浩、宮田征典、中村剛也、小川泰弘、三浦大輔、内藤尚行、城之内邦雄、黒木知宏、T-岡田、パンチ佐藤、大久保博元、村田兆治、金本知憲、カーネル・サンダースの呪い、バックスクリーン3連発、10.19、10.8決戦、ジェット風船、江川事件、ラッキーセブン、ビールかけ）
- [松井秀喜さんがゴジラと呼ばれた日](http://www.henshin-hero.com/archives/25357775.html)
- [G.G.佐藤、“G.G.”の由来明かす（マイナビ）](https://news.mynavi.jp/article/20240326-2914042/)
- [ノムさん名言「月見草」誕生秘話（野球太郎）](https://yakyutaro.jp/r.php?hash=2K0e5)
- [「ギータ」誕生の瞬間（週刊ベースボール）](https://column.sp.baseball.findfriends.jp/?id=046-20200210-02&pid=column_detail)
- [「神様、仏様、稲尾様」に新説（西スポWEB OTTO!）](https://nishispo.nishinippon.co.jp/article/787291)
- [川上哲治は赤バットを戦前から使っていた（週刊ベースボール）](https://column.sp.baseball.findfriends.jp/?pid=column_detail&id=097-20180603-10)
- [斎藤佑樹「ハンカチ王子と呼ばれるのは好きではなかった」（Sportiva）](https://sportiva.shueisha.co.jp/clm/baseball/npb/2022/09/18/post_228/)
- [流行語大賞「村神様」の元祖とは（二宮清純コラム）](https://www2.myjcom.jp/npb/column/20221209.shtml)
- [衣笠祥雄、壮絶なる“鉄人伝説”（二宮清純コラム）](https://www2.myjcom.jp/npb/column/20250228.shtml)
- [新庄剛志氏が「宇宙人の名付け親」野村克也氏に感謝（Full-Count）](https://full-count.jp/2020/02/11/post686607/)
- [検疫で海に捨てられた聖地の土（沖縄タイムス）](https://www.okinawatimes.co.jp/articles/-/1655632) / [首里高校に甲子園の小石を届けたCA（QAB）](https://www.qab.co.jp/news/20221031157329.html)
- [巨人・闘魂こめて！阪神・六甲おろし！共に古関裕而の名曲（福島民友）](https://www.minyu-net.com/serial/koseki/FM20200622-509537.php)
- [天覧試合に始まった阪神・村山実の反骨（週刊ベースボール）](https://column.sp.baseball.findfriends.jp/?pid=column_detail&id=097-20200407-10)
- [新庄氏 伝説の敬遠球サヨナラ打を振り返る（デイリー）](https://www.daily.co.jp/tigers/2020/04/10/0013260926.shtml)
- [東京ドームの屋根は空気で支えられている?（建設技術図鑑）](https://kensetsu.profile-partner.info/guide/tokyo-dome-air-supported-membrane.html)
- [荒川博氏逝去 王貞治の一本足を作り上げた異常な練習（デイリー新潮）](https://www.dailyshincho.jp/article/2016/12160557/?all=1)
- [8球団が競合した野茂英雄（週刊ベースボール）](https://column.sp.baseball.findfriends.jp/?pid=column_detail&id=097-20221019-10)
- [古田敦也が明かす「代打、オレ」秘話（アサ芸）](https://www.asagei.com/excerpt/331734)
- [甲子園秘話（阪神甲子園球場公式）](https://koshien.hanshin.co.jp/history/trivia.html)
- [我が巨人軍は永久に不滅です（ピクシブ百科事典）](https://dic.pixiv.net/a/%E6%88%91%E3%81%8C%E5%B7%A8%E4%BA%BA%E8%BB%8D%E3%81%AF%E6%B0%B8%E4%B9%85%E3%81%AB%E4%B8%8D%E6%BB%85%E3%81%A7%E3%81%99)
- [明徳義塾対星稜 松井秀喜5打席連続敬遠／沢村栄治／江夏の21球／黒沢俊夫／ラッキーゾーン／中日ドラゴンズ／広島東洋カープ／ラルフ・ブライアント／ロベルト・ペタジーニ／ボブ・ホーナー／タフィ・ローズ／アレックス・ラミレス／江夏豊（Wikipedia 日本語版）](https://ja.wikipedia.org/)
- [球界再編とストライキ（Number）](https://number.bunshun.jp/articles/-/866391)
- [1996年オールスター、投手イチロー（BASEBALL KING）](https://baseballking.jp/ns/column/152233)
- [松坂大輔とイチローの初対決（Number）](https://number.bunshun.jp/articles/-/848907) / [「自信が確信に」（Number）](https://number.bunshun.jp/articles/-/839928)
- [延長17回、250球（Sportiva）](https://sportiva.shueisha.co.jp/clm/baseball/hs_other/2018/06/17/pl17_split/)
- [憧れるのをやめましょう（現代ビジネス）](https://gendai.media/articles/-/107921)
- [ホームラン記念日](https://bestcalendar.jp/dates/kinenbi/3618) / [国民栄誉賞の始まり（Forbes JAPAN）](https://forbesjapan.com/articles/detail/50095)
- [西武ライオンズのレオと手塚治虫（BASEBALL KING）](https://baseballking.jp/ns/572581/)
- [東京音頭は丸の内音頭だった（HugKum）](https://hugkum.sho.jp/609664) / [ヤクルト傘応援の岡田正泰さん（文春オンライン）](https://bunshun.jp/articles/-/54724)
- [野茂英雄／落合博満／黒田博樹／大谷翔平／佐々木朗希／槙原寛己／村上雅則／第88回全国高等学校野球選手権大会（Wikipedia 日本語版）](https://ja.wikipedia.org/)
- [プロ野球誕生の日](https://bestcalendar.jp/dates/kinenbi/5134) / [プロ野球の日](https://bestcalendar.jp/dates/kinenbi/1142)
- [2月1日キャンプインの理由（J-CAST）](https://www.j-cast.com/2019/02/01349485.html?p=all)
- [黒田博樹の広島復帰（現代ビジネス）](https://gendai.media/articles/-/41816)
- [がんばろうKOBEとオリックス（文春オンライン）](https://bunshun.jp/articles/-/5891)
- [2006年WBC決勝（NPB）](https://npb.jp/wbc/2006/score_fn.html) / [第1回WBCプレーバック（SPREAD）](https://spread-sports.jp/archives/177290/2)
- [2009年WBC決勝（AFPBB）](https://www.afpbb.com/articles/-/2585675) / [イチローの決勝打（ベースボールチャンネル）](https://www.baseballchannel.jp/wbc/28447/9/)
- [イチロー引退会見（文春オンライン）](https://bunshun.jp/articles/-/11164)
- [早実−駒大苫小牧 決勝再試合（ベースボールチャンネル）](https://www.baseballchannel.jp/etc/285064/)
- [ライオンと野球（ライオン株式会社）](https://www.lion.co.jp/ja/company/history/museum/05/01.php)
- [小林繁、移籍1年目の巨人戦8勝0敗（デイリー）](https://www.daily.co.jp/tigers/2020/04/25/0013296155.shtml) / [村上宗隆、ホワイトソックスと契約（デイリー）](https://www.daily.co.jp/mlb/2025/12/22/0019840087.shtml) / [田中将大、巨人入団（デイリー）](https://www.daily.co.jp/baseball/2024/12/25/0018482074.shtml)
- [2007年・2013年・2024年の日本シリーズ／1959年の日本シリーズ／金本知憲／衣笠祥雄／川上哲治／村山実／村田兆治／トリプルスリー／新庄剛志／古田敦也／藤村富美男／小川泰弘／稲尾和久／田淵幸一（Wikipedia 日本語版）](https://ja.wikipedia.org/)
- [北川博敏／黒木知宏／星野仙一／岩瀬仁紀／中村剛也／掛布雅之／小林繁／2015年の日本シリーズ（Wikipedia 日本語版）](https://ja.wikipedia.org/)
- 球跡巡り（NPB）：[序章・公式戦開催全球場データ](https://npb.jp/news/detail/20180420_01.html) / [洲崎球場](https://npb.jp/news/detail/20210129_01.html) / [戸塚球場](https://npb.jp/news/detail/20200612_02.html) / [大竹警察学校](https://npb.jp/news/detail/20210625_01.html) / [大牟田延命球場（旧）](https://npb.jp/news/detail/20260828_01.html)
- 球跡巡り（NPB）：[平和台野球場](https://npb.jp/news/detail/20181019_04.html) / [藤井寺球場](https://npb.jp/news/detail/20240906_02.html) / [大阪スタヂアム](https://npb.jp/news/detail/20210924_04.html) / [東京スタジアム](https://npb.jp/news/detail/20190129_02.html)
- [藤井寺球場／平和台野球場／大阪スタヂアム／川崎球場（Wikipedia 日本語版）](https://ja.wikipedia.org/)
- [洲崎球場跡（江東区）](https://www.city.koto.lg.jp/103020/bunkasports/bunka/bunkazaisiseki/shiseki/17024.html) / [洲崎球場・広瀬叔功（Wikipedia 日本語版）](https://ja.wikipedia.org/)
- いまの話（2026年10月11日更新）：[阪神の連覇（エイトアンド）](https://8and.jp/2026/10/03/%E9%98%AA%E7%A5%9E%E3%81%8C%E7%90%83%E5%9B%A3%E5%8F%B2%E4%B8%8A%E5%88%9D%E3%81%AE%E3%82%BB%E3%83%BB%E3%83%AA%E3%83%BC%E3%82%B0%E9%80%A3%E8%A6%87%E3%80%802%E4%BD%8D%E5%B7%A8%E4%BA%BA%E3%81%AE%E6%95%97/) / [CS第1戦（デイリー）](https://www.daily.co.jp/baseball/2026/10/10/0020914625.shtml) / [ドラフト日程（NPB）](https://npb.jp/news/detail/20260930_01.html) / [石川雅規の引退](https://note.com/mmiyauchi/n/n62c7b52c0d4f) / [栗山巧の引退試合（デイリー）](https://www.daily.co.jp/baseball/2026/06/29/0020531435.shtml) / [平野佳寿の引退（高校野球ドットコム）](https://www.hb-nippon.com/articles/16040) / [村上宗隆1年目35本塁打（スポーツ報知）](https://news.yahoo.co.jp/articles/3e6942a849fc176224baf7530f51423091664471) / [ドジャース地区シリーズ（ベースボールチャンネル）](https://www.baseballchannel.jp/mlb/293265/)
- いまの話（2026年10月11日更新・第2便）：[DeNAファイナル進出（神奈川新聞）](https://www.kanaloco.jp/sports/baseball/baystars/article-1311634.html) / [CS第2戦（NHK）](https://news.web.nhk/newsweb/na/nd-20261011de57945) / [巨人、DeNAとのCS4度いずれも敗退（スポニチ）](https://news.yahoo.co.jp/articles/b540449c8770b5eef3bf7abfdf9d2b662c3e2c38) / [日本ハム逆王手（デイリー）](https://www.daily.co.jp/baseball/2026/10/11/0020917533.shtml) / [山本由伸、第2戦先発（デイリー）](https://www.daily.co.jp/mlb/2026/10/10/0020912951.shtml) / [ホワイトソックス地区シリーズ敗退（NHK）](https://news.web.nhk/newsweb/na/nd-20261011de57843) / [角中勝也が引退表明（デイリー）](https://www.daily.co.jp/baseball/2026/07/20/0020612248.shtml) / [角中の引退スピーチ（デイリー）](https://www.daily.co.jp/baseball/2026/10/02/0020886233.shtml) / [角中、独立L出身初の首位打者（熊本日日新聞）](https://kumanichi.com/articles/2015622) / [西勇輝の引退会見（デイリー）](https://www.daily.co.jp/tigers/2026/09/30/0020875419.shtml) / [西勇輝、通算127勝（熊本日日新聞）](https://kumanichi.com/articles/2040829)
- はじめての人へ：[12球団本拠地球場（NPB）](https://npb.jp/stadium/franchise.html) / [セ・リーグ、2027年からDH制導入（デイリー）](https://www.daily.co.jp/baseball/2025/08/04/0019310879.shtml)
- 助っ人・球団名のネタ：[歴代の三冠王（nippon.com）](https://www.nippon.com/ja/japan-data/h01460/) / [ブーマーの思い出（Sportiva）](https://sportiva.shueisha.co.jp/clm/baseball/npb/2023/08/03/post_209/) / [バレンティン60本（Sportiva）](https://sportiva.shueisha.co.jp/clm/baseball/npb/2013/12/30/201310/) / [マートンの214安打（文春オンライン）](https://bunshun.jp/articles/-/12505) / [シーズン最多安打（NPB）](https://npb.jp/bis/history/ssb_h.html) / [球団名の由来（ねとらぼ）](https://nlab.itmedia.co.jp/research/articles/1752578/amp/) / [千葉ロッテマリーンズ（コトバンク）](https://kotobank.jp/word/%E5%8D%83%E8%91%89%E3%82%8D%E3%81%A4%E3%81%A6%E3%81%BE%E3%82%8A%E3%83%BC%E3%82%93%E3%81%9A-3158982) / [長嶋茂雄の背番号3（東京ドーム）](https://www.tokyo-dome.co.jp/dome/baseball/fan_information/nagashima_graph/)
- いまの話（2026年10月18日更新）：[DeNA、9回2死から逆転で日本シリーズへ（Full-Count）](https://full-count.jp/2026/10/17/post2032362/) / [DeNA、2年ぶり日本シリーズ（NHK）](https://news.web.nhk/newsweb/na/nd-20261017de60916) / [ソフトバンク、3年連続日本シリーズ（デイリー）](https://www.daily.co.jp/baseball/2026/10/16/0020936345.shtml) / [CSファイナルの新ルール（デイリー）](https://www.daily.co.jp/baseball/2026/03/19/0020142464.shtml) / [2勝アドバンテージの適用（ベースボールチャンネル）](https://www.baseballchannel.jp/npb/294388/) / [CS結果一覧（ベースボールチャンネル）](https://www.baseballchannel.jp/npb/294485/) / [日本シリーズの組み合わせ、2年ぶり3度目（日刊スポーツ）](https://news.yahoo.co.jp/articles/501969bef41ac10208aefb185ee7832e3e0f3748) / [日本シリーズ日程（トゥモブル）](https://tmubl.jp/column/japan-series-broadcast/) / [三森大貴のトレード（デイリー）](https://www.daily.co.jp/baseball/2024/12/23/0018475344.shtml) / [三森大貴（NPB）](https://npb.jp/bis/players/33135134.html) / [ブルワーズ、1982年以来のワールドシリーズ（AP/ABC News）](https://abcnews.com/Sports/wireStory/brewers-sweep-dodgers-nlcs-reach-world-series-time-137309462) / [ブルワーズ44年ぶりWS進出（SPREAD）](https://spread-sports.jp/archives/400621) / [ドジャース3連覇ならず（NHK）](https://news.web.nhk/newsweb/na/nd-20261015de60061) / [ドジャース敗退（AFPBB）](https://www.afpbb.com/articles/-/3658081) / [工藤公康監督就任会見（中日ドラゴンズ公式）](https://dragons.jp/news/2026/26101501.php) / [中日の新監督に工藤公康氏（NHK）](https://news.web.nhk/newsweb/na/nd-20261008de56275) / [工藤新監督、背番号81（スポーツ報知）](https://news.yahoo.co.jp/articles/e85a85f0181177ec5ef90c1a32fa3426d573f586)
- いまの話（2026年10月25日更新）：[松井秀喜、巨人監督に就任（NHK）](https://news.web.nhk/newsweb/na/nd-20261023de64015) / [背番号90の理由（オリコン／東奥日報）](https://www.toonippo.co.jp/articles/-/2389028) / [織田翔希がアメリカ挑戦を表明（デイリー）](https://www.daily.co.jp/baseball/2026/10/15/0020930034.shtml) / [巨人が織田翔希を強行1位指名（日刊ゲンダイ）](https://www.nikkan-gendai.com/articles/view/sports/394661) / [ドラフト会議2026 12球団指名結果（東スポ）](https://www.tokyo-sports.co.jp/articles/-/407457) / [2026年ドラフト指名選手一覧（プロ野球データFreak）](https://baseball-data.jp/draft/2026) / [日本シリーズ第1戦、庄子が決勝打（NHK）](https://news.web.nhk/newsweb/na/nd-20261024de64830) / [庄子雄大、地元・横浜で決勝打（中日スポーツ）](https://www.chunichi.co.jp/article/1329920) / [庄子雄大のプロフィール（BASEBALL KING）](https://baseballking.jp/player/%E5%BA%84%E5%AD%90%E3%80%80%E9%9B%84%E5%A4%A7/) / [日本シリーズ第2戦 試合速報（ベースボールチャンネル）](https://www.baseballchannel.jp/npb/298162/) / [川村友斗、シーズン0本の男が決勝弾（中日スポーツ）](https://www.chunichi.co.jp/article/1330256) / [川村の日本シリーズ初打席本塁打は史上17人目（中日スポーツ）](https://www.chunichi.co.jp/article/1330282) / [ワールドシリーズ日程・結果（CBS Sports）](https://www.cbssports.com/mlb/news/2026-mlb-playoff-bracket-schedule-scores-results-how-to-watch/) / [どちらが勝っても初優勝（AP/OPB）](https://www.opb.org/article/2026/10/20/rays-will-face-brewers-in-world-series-to-produce-a-first-time-champion/)
- いまの話（2026年11月1日更新）：[ソフトバンクが2年連続日本一、MVPは正木智也（NHK）](https://news.web.nhk/newsweb/na/nd-20261028de67008) / [日本シリーズ第3戦 デイリーレポート（NPB）](https://npb.jp/nippons/2026/dailyreport_1027.html) / [日本シリーズ第4戦 デイリーレポート（NPB）](https://npb.jp/nippons/2026/dailyreport_1028.html) / [第4戦、4連勝で日本一（ベースボールチャンネル）](https://www.baseballchannel.jp/npb/299051/) / [シリーズMVP・優秀選手（ベースボールチャンネル）](https://www.baseballchannel.jp/npb/299063/) / [山本祐大、古巣との日本シリーズ（Sportiva）](https://sportiva.shueisha.co.jp/clm/baseball/npb/2026/10/29/post_245/?page=2) / [山本祐大のトレード（デイリー）](https://www.daily.co.jp/baseball/2026/05/12/0020345094.shtml) / [山本祐大の経歴（NPB）](https://npb.jp/bis/players/23125136.html) / [ブルワーズが球団初の世界一（MLB.com）](https://www.mlb.com/news/brewers-beat-rays-game-5-win-2026-world-series) / [ワールドシリーズ日程・結果（CBS Sports）](https://www.cbssports.com/mlb/news/2026-mlb-playoff-bracket-schedule-scores-results-how-to-watch/) / [佐藤輝明、バース以来の三冠王（デイリー）](https://www.daily.co.jp/tigers/2026/10/10/0020912252.shtml) / [阪神が佐藤輝明のポスティング容認（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2048220) / [容認の理由と過去の事例（デイリー）](https://www.daily.co.jp/tigers/2026/10/19/0020945650.shtml) / [平良海馬をポスティングへ（AP／ESPN）](https://www.espn.com/mlb/story/_/id/50335110/japanese-rhp-kaima-taira-posted-seibu-lions-move-mlb) / [平良海馬が最優秀防御率（NHK）](https://news.web.nhk/newsweb/na/nd-20261020de62380) / [平良、メジャーでは先発希望（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2048559) / [平野佳寿が二軍監督に（BASEBALL KING）](https://baseballking.jp/ns/711458/) / [平野佳寿の引退試合（BASEBALL KING）](https://baseballking.jp/ns/707601/) / [正木智也の経歴（ニコニコ大百科）](https://dic.nicovideo.jp/a/%E6%AD%A3%E6%9C%A8%E6%99%BA%E4%B9%9F)
- いまの話（2026年11月8日更新）：[新庄監督、試合中のあいさつに提言（デイリー）](https://www.daily.co.jp/baseball/2026/11/09/0021014747.shtml) / [広島、球団史上初の同一年3人FA行使（デイリー）](https://www.daily.co.jp/baseball/carp/2026/11/06/0021006038.shtml) / [森下・坂倉・床田の表明日（ベースボールチャンネル）](https://www.baseballchannel.jp/npb/300410/) / [東浜巨が広島へ無償トレード（Full-Count）](https://full-count.jp/2026/11/06/post2041596/) / [伊藤大海のポスティング容認（NHK）](https://news.web.nhk/newsweb/na/nd-20261101de69210) / [ロックアウトで交渉期限前倒しの可能性（マイナビニュース／ベースボールキング）](https://news.mynavi.jp/article/20261102-5246368/) / [大谷翔平、MVP最終候補・6年連続トップ3（デイリー）](https://www.daily.co.jp/mlb/2026/11/03/0020996183.shtml) / [鈴木誠也、ゴールドグラブ賞逃す（Full-Count）](https://full-count.jp/2026/11/02/post2039741/)
- いまの話（2026年11月15日更新）：[2026年MVP投票結果、大谷はナ・リーグ2位（MLB.com）](https://mlb.com/ja/news/2026-mlb-mvp-award-voting-results) / [大谷、4年連続5回目のMVP受賞ならず（NHK）](https://news.web.nhk/newsweb/na/nd-20261113de75152) / [クロウアームストロングの40-40と村上の日本人新人記録（デイリー）](https://www.daily.co.jp/mlb/2026/10/29/0020978965.shtml) / [新人王はマクゴニグルとスチュワート、村上4位・岡本7位（デイリー）](https://www.daily.co.jp/mlb/2026/11/10/0021018592.shtml) / [米大リーグ新人王（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2056084) / [マーフィー監督が3年連続最優秀監督賞（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2056548) / [ベナブル監督が最優秀監督賞（BASEBALL KING）](https://baseballking.jp/ns/712236/) / [2026年三井ゴールデン・グラブ賞（NPB）](https://npb.jp/award/2026/glove.html) / [ゴールデン・グラブ賞受賞者（マイナビニュース／ベースボールキング）](https://news.mynavi.jp/article/20261111-5301854/) / [巨人が織田翔希に指名あいさつ（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2056162) / [FA宣言10人を公示、うち5人が96年世代（BASEBALL KING）](https://baseballking.jp/ns/712193/) / [FA宣言は10人に（NHK）](https://news.web.nhk/newsweb/na/nd-20261110de73678)
- いまの話（2026年11月23日更新）：[宗佑磨、FA組の移籍決定第1号（マイナビニュース／ベースボールキング）](https://news.mynavi.jp/article/20261121-5374061) / [DeNA、宗佑磨をFAで獲得（神奈川新聞）](https://www.kanaloco.jp/sports/baseball/baystars/article-1322659.html) / [DeNAが宗佑磨の獲得を正式発表（Full-Count）](https://full-count.jp/2026/11/21/post2048208/) / [ロッテ、ファン感謝デーで「ますだのマーチ」配布（パ・リーグ.com）](https://pacificleague.com/news/2026/11/10056901) / [正力賞は全会一致で小久保監督（デイリー）](https://www.daily.co.jp/baseball/2026/11/04/0020999896.shtml) / [小久保監督のコメント全文（TNC）](https://news.tnc.co.jp/news/articles/NID2026110432712) / [第57回明治神宮大会 高校の部（高校野球ドットコム）](https://www.hb-nippon.com/tournaments/2051)
- いまの話（2026年11月30日更新）：[佐藤輝明、カブスと6年契約・日本人野手初の1億ドル超（デイリー）](https://www.daily.co.jp/mlb/2026/11/28/0021081724.shtml) / [NPB AWARDS 2026（NPB）](https://npb.jp/news/detail/20261125_02.html) / [2026年度MVP・新人王・ベストナイン（NPB）](https://npb.jp/news/detail/20261125_01.html) / [前田悠伍、12勝1敗（BASEBALL KING）](https://baseballking.jp/ns/711408/) / [前田悠伍、6年ぶりの開幕11連勝（高校野球ドットコム）](https://www.hb-nippon.com/articles/16720) / [森下暢仁、ソフトバンクと入団合意（NHK）](https://news.web.nhk/newsweb/na/nd-20261129de83247) / [森下暢仁、ソフトバンクに移籍へ（NHK）](https://news.web.nhk/newsweb/na/nd-20261129de83268) / [中川圭太が阪神移籍を決断、上林誠知に続くFA補強第2弾（スポーツ報知／パ・リーグ.com）](https://pacificleague.com/news/2026/11/10057473) / [上林誠知の経歴（週刊女性PRIME）](https://www.jprime.jp/articles/-/44599) / [高橋光成、ダイヤモンドバックスと1年契約で合意（NHK）](https://news.web.nhk/newsweb/na/nd-20261128de82839) / [高橋光成、西武と契約合意（高校野球ドットコム）](https://www.hb-nippon.com/articles/10721) / [横浜が2年ぶり神宮大会優勝（神奈川新聞）](https://www.kanaloco.jp/sports/baseball/hsbaseball/article-1323417.html) / [栗原陵矢（ニコニコ大百科）](https://dic.nicovideo.jp/a/%E6%A0%97%E5%8E%9F%E9%99%B5%E7%9F%A2)
- いまの話（2026年12月7日更新）：[平良海馬、ブルージェイズと5年契約（BASEBALL KING）](https://baseballking.jp/ns/713570/) / [ブルージェイズが平良獲得を発表（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2062788) / [カブスが伊藤大海と1年契約を発表（NHK）](https://news.web.nhk/newsweb/na/nd-20261202de85277) / [伊藤大海の契約内容（MLB.com）](https://www.mlb.com/news/hiromi-itoh-deal-cubs) / [伊藤は単年11億円（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2064165) / [鈴木誠也と今永昇太の入団会見（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2064143) / [パドレスが鈴木誠也と5年契約（MLB.com）](https://www.mlb.com/news/padres-sign-suzuki) / [鈴木誠也パドレス、今永レンジャーズ（BASEBALL KING）](https://baseballking.jp/ns/714109/) / [大リーグ、ロックアウト突入（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2064197) / [ロックアウト前の駆け込み契約（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2065080) / [残留の床田「仲間が好き」（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2065109) / [床田、残留の決め手（BASEBALL KING）](https://baseballking.jp/ns/714485/) / [球団初のFA残留・床田は4年12億円（日刊スポーツ／Head Topics）](https://jp.headtopics.com/news/296992224321021895671-90465174) / [ロッテに坂倉将吾の入団決定（NHK）](https://news.web.nhk/newsweb/na/nd-20261130de83506) / [坂倉、ロッテにFA移籍（BASEBALL KING）](https://baseballking.jp/ns/714099/) / [阪神、小島和哉を獲得（BASEBALL KING）](https://baseballking.jp/ns/714020/) / [小島和哉のロッテ最後の1年（BASEBALL KING）](https://baseballking.jp/ns/714025/)
- 雑学ネタ（2026年12月追加）：[真中監督の“くじ間違え”（テレビ東京）](https://www.tv-tokyo.co.jp/sports/articles/2020/10/014622.html) / [2015年ドラフトの真中監督（Sportiva）](https://sportiva.shueisha.co.jp/clm/baseball/npb/2020/06/04/post_9/) / [長嶋茂雄のベース踏み忘れ（Sportiva）](https://sportiva.shueisha.co.jp/clm/baseball/npb/2015/09/03/post_611/?page=3) / [ラミレス、外国人初の2000安打（The Japan Times）](https://japantimes.co.jp/sports/2013/04/07/baseball/japanese-baseball/ramirez-becomes-first-foreigner-to-reach-2000-hit-milestone-in-japanese-baseball) / [中日応援団が「サウスポー」を自粛（J-CAST）](https://www.j-cast.com/2019/07/01361514.html) / [「お前」騒動（BASEBALL KING）](https://baseballking.jp/ns/194995/) / [イチロー、米殿堂入り得票率99.7%（デイリー）](https://www.daily.co.jp/mlb/2025/01/22/0018566876.shtml) / [イチロー氏が米野球殿堂入り（CNN）](https://www.cnn.co.jp/showbiz/35228584.html) / [平和台野球場と西鉄ライオンズ（NPB 球跡巡り）](https://npb.jp/news/detail/20181019_04.html) / [西鉄から西武へ（文春オンライン）](https://bunshun.jp/articles/-/13167) / [阪神の長期ロード（SPAIA）](https://spaia.jp/column/baseball/npb/22886) / [死のロードと京セラドーム（Sportiva）](https://sportiva.shueisha.co.jp/clm/baseball/npb/2013/08/02/post_271/)
- いまの話（2026年12月14日更新）：[新ルールでも現役ドラフト2巡目は不成立（高校野球ドットコム）](https://www.hb-nippon.com/articles/19557) / [現役ドラフト2026、12人が移籍（トレマガ）](https://news.toremaga.com/sports/pro/4401663.html) / [現役ドラフト2026の結果（STADIUM NEWS）](https://stadium-news.com/npb-active-player-draft-2026-results/) / [1年で戦力外になった現役ドラフト組は？（BASEBALL KING）](https://baseballking.jp/ns/715002/) / [小森航大郎、現役ドラフトで巨人へ（高校野球ドットコム）](https://www.hb-nippon.com/articles/19558) / [楽天、茂木の人的補償で小森を獲得（BASEBALL KING）](https://baseballking.jp/ns/714936/) / [巨人、織田翔希に背番号55を提示（Full-Count）](https://full-count.jp/2026/11/26/post2050761/) / [織田翔希、年内に進路決断へ（デイリー）](https://www.daily.co.jp/mlb/2026/12/09/0021117818.shtml) / [ソフトバンク、森下獲得を発表・背番号18（共同通信／熊本日日新聞）](https://kumanichi.com/articles/2066292) / [森下暢仁の入団会見（NHK）](https://news.web.nhk/newsweb/na/nd-20261208de88477) / [森下、広島で背番号18を継承（デイリー）](https://www.daily.co.jp/baseball/carp/2019/12/10/0012947138.shtml) / [石川雅規氏が球団アドバイザーに（BASEBALL KING）](https://baseballking.jp/ns/714883/) / [東克樹、4年契約（NHK）](https://news.web.nhk/newsweb/na/nd-20261210de89806) / [東克樹、4億円でサイン（高校野球ドットコム）](https://www.hb-nippon.com/articles/19604) / [センバツ21世紀枠の推薦校一覧（ベースボールチャンネル）](https://www.baseballchannel.jp/etc/305776/) / [21世紀枠候補9校（高校野球ドットコム）](https://www.hb-nippon.com/articles/19612)
