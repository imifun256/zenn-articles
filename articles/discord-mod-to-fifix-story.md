---
title: "Discord MODを渡り歩いて、Fifixに落ち着いた話"
emoji: "🎨"
type: "tech"
topics: ["discord", "android", "fifix"]
published: true
---

# はじめに

ぼくはAndroidで使えるDiscord MODをいろいろ試してきたんだけど、最終的にFifixに落ち着いた。

理由はだいたいこの4つ。

テーマの機能が多い（最初から入ってるテーマも複数ある）、アイコンを変えられて、しかも最初から入ってるアイコンの種類が多い、好きなフォントが使える、元になってるDiscordのバージョンが新しめ。

この記事ではFifixのことを書く。ついでに、ここに来るまでに使ってきたMODのことも。

書いておくと、2026年12月9日の時点で、Fifixについてちゃんと書いた記事は英語でも日本語でも見つからなかった。ZennとかQiitaとかRedditとかYouTubeとか、一通り探した結果がこれ。情報はGitHubにしかない状態だったので、自分で調べたこともまとめてある。

数字は全部2026年12月9日時点のもの。Fifixは更新がとにかく速いので、読むころには変わってるかもしれない。

あと大事なこととして、Discord MODはDiscordのルール的にグレーなところがある。入れるなら自己責任で。

# 今まで使ってきたやつ

## Aliucord

長く続いてるMOD。ただ、元になってるDiscordが126.21で止まってる。2022年の、見た目が大きく変わる前の古いアプリだ。

新しい機能は、それを足すためのプラグインでなんとかする作りになってる。プラグインは280個以上、テーマは250個以上あるらしいけど、土台が古いままなのはどうしても気になった。

## RevengeとかKettuとか

Vendettaから分かれて、Bunnyになって、RevengeとかKettuとかになった流れのやつら。プラグインを入れて使うタイプ。

今のDiscordに合わせて更新してくれるのはよかった。でもプラグインは自分で探して、URLを貼って入れる形で、作ってる人ごとに置き場所がバラバラだったり、Discordが更新されると壊れて直るまで待ったり、そのへんが少しずつ面倒になっていった。

あと、このあたりは今ちょうど入れ替わりの時期っぽい。

Kettuは終わるって公式に言ったわけじゃないけど、本体の更新は2026年10月で止まってる。作ってた人はRainという新しいやつを始めてて（まだベータ版）、Valencedというやつの開発にも入ってる。ValencedはKettuから分かれたものと思われがちだけど、実際はRevengeの続きのやつ（Revenge Next）が名前を変えたもの。Revenge自体も、最後のリリースが2026年10月28日で止まってる。

## Bettercord

一番最近まで使ってたのがこれ。

機能が全部入りで、「これでいいじゃん！」と思ったやつ。その後にFifixが出てきた。

# Fifixって何か

DiscordのAndroid版にパッチを当てて使うやつ。改造されたアプリ自体が配られてるわけじゃなくて、公式のDiscordアプリにあとからパッチを当てる形。

公開されたのは2026年12月2日。出たばっかり。作ってるのはfyfixCOMという人で、一人でやってるみたいだ。

対応してるDiscordは355.10だけ。パッチの数は195個。ライセンスはGPL-3.0。

https://github.com/fyfixCOM/fifix

開発の速さがおかしくて、公開から7日で18回も新しいバージョンが出てる（v0.1.0からv0.1.17まで）。バグの報告がGitHubに上がると、次のバージョンでだいたい直ってた。

パッチを当てると、Discordの設定の中にFifix Hubという項目が増える。機能のオン・オフは全部ここ。アプリの中で切り替えられる機能は182個あって、ぼくは95個入れてる。

![Fifix Hub](/images/10-hub-c.jpg)
![Features一覧](/images/11-features-c.jpg)

プラグイン方式と一番違うのは、機能を自分で探して集めなくていいところ。全部入ってて、設定する場所も1か所だけ。これが楽だった！

# テーマが多い

![Extensions & Styling](/images/12-extensions-styling-c.jpg)

テーマは選べるものが多い。

最初から入ってるのが6つ。Catppuccin Mocha、Nord Frost、Tokyo Night、Rose Pine、Gruvbox Dark、Solarized Dark。有名な色の組み合わせを持ってきたやつらだ。

他にも、真っ黒にするAMOLEDテーマ、壁紙に合わせて色が変わるMaterial You、普通はNitroがいるグラデーションのテーマをそのまま使うやつ、とかがある。

![Custom themes](/images/13-custom-themes-c.jpg)

ぼくが一番うれしかったのは、RevengeとかVendettaとかBunnyで使われてたテーマ（JSONファイルのやつ）がそのまま読み込めること。前のMODで使ってたテーマを持ってこれるから、乗り換えるのが全然つらくなかった。

ちなみにぼくはTokyo Nightを使ってる。

# アイコンも多い

![Icon packs 1](/images/14-icon-packs-1-c.jpg)
![Icon packs 2](/images/15-icon-packs-2-c.jpg)

アプリの中のアイコンの見た目を変えるやつが、最初から10種類入ってる。Rosiecord、MD3、Solar、Deco、Material Two Tone、Iconsax Bulkあたり。

他にも、Themes+というプラグインで使われてたアイコンも使えるし、自分でリンクを貼って足すこともできる。ぼくはSolarにしてる。

ホーム画面に出るアプリアイコンの方も、色が16種類から選べたり、自分の画像に変えたりできる。これはあとで書く入れ方のところで出てくる。

# フォントが変えられる

![Font設定](/images/16-font-c.jpg)

フォントは、スマホ自体のフォントを使うか、手持ちのフォントファイルを読み込むか、どっちか選べる。ファイルはTTF、OTF、TTCで、32MBまで。絵文字だけ別のフォントにすることもできて、そっちは64MBまで。

ぼくはRounded M PLUS 2pを読み込ませてる。

# 元のDiscordが新しい

Aliucordの126.21と比べなくても、355.10は新しい方だと思う。

パッチ方式だと「合うバージョンのDiscordを用意する」という手間はあるけど、土台が今の世代なのは安心できる。

# 入れ方

やることは3つだけ。Fifixを追加する → 合うバージョンのDiscordを用意する → パッチを当てて入れる。

パッチを当てる作業はMorphe Managerというアプリでやる。Fifixはそのためのパッチ、という位置づけ。

## 1. Fifixを追加する

パッチの一覧のページでFifixを選ぶ。同じ画面にVenus（79個、351.11用）も並んでる。

![パッチ一覧](/images/01-install-bundle-list-c.jpg)

「Open in Morphe」を押すと、Morphe Managerに登録される。

![ソース追加](/images/02-install-add-source-c.jpg)
![ソース追加済み](/images/03-install-source-added-c.jpg)

## 2. Discordと、合うバージョンを用意する

ManagerのAppsの一覧からDiscordを選ぶ。

![Apps一覧](/images/04-install-manager-apps-c.jpg)

必要なのは355.10。スマホに入ってるDiscordがそれより新しい場合（ぼくの場合はv357.14のベータ版だった）も、この画面で探す手伝いをしてくれる。

![APKバージョン選択](/images/05-install-apk-version-c.jpg)

## 3. パッチを選ぶ

195個の中から使うものを選ぶ。ぼくは95個にした。

![パッチ選択](/images/06-install-patch-select-c.jpg)

ここで1つ注意。この一覧には「Account Risk」と書かれたパッチが6個ある。クエストを自動で終わらせる、バッジを自動で取る、消した跡が残らないように消す、編集した表示を消す、チャンネルを一気に消す、使ってる機種を偽る、といったもの。

説明文に、Discordのルールに触れるって自分で書いてあるものもある。ここは本当に自己責任のところなので、よく分からないものは入れない方がいいと思う。

## パッチは「Account Risk以外、全部入り」がおすすめ

ここ、大事なところ。

Morpheでチェックを入れるかどうかは、「その機能をアプリに入れるかどうか」の話。入れた機能は、後からFifix Hubの中でオン・オフを切り替えられる。

逆に、ここでチェックを外した機能はアプリに入らない。後から「やっぱり使いたい」となっても、もう一度パッチを当て直すしかない。

だからおすすめは、Account Riskの6個だけ外して、あとは全部チェックを入れておくこと。使わない機能はアプリの中で切ればいいだけなので、最初から全部入ってた方が楽。

ぼくは95個だけ選んで入れたけど、「これも入れておけばよかった」が後から出てくるたびにパッチし直すのは、地味に面倒だった。

## 4. 純正と並べて入れる（やらなくてもいい）

アプリの名前とパッケージ名を変えると、純正のDiscordと並べて入れられる。ぼくは名前を「Discord Fifix」にして、パッケージ名はcom.discord.fifixにした。アプリアイコンの色や画像もここで変えられる。

![Custom branding](/images/07-install-branding-c.jpg)
![Custom branding アイコン色](/images/08-install-branding-icons-c.jpg)

## 5. 入れる

パッチが終わるとこの画面になるので、「Install」を押して終わり。

![パッチ完了](/images/09-install-patched-c.jpg)

# 元をたどる話（Venus → Bettercord → Fifix）

ここから先は、気になる人だけ読めばいい話。

この手のパッチは、元をたどるとVenus-Patchesというやつに行き着く。2026年10月に出て、パッチは79個、対象は351.11。ただ、もう開発は終わってて、GitHubのページもアーカイブされてる。最後のバージョンは2026年11月3日のv1.21.1。

Bettercordは2026年11月27日に出たやつで、パッチは170個、対象は355.10。今も続いてる。実績（Achievements）とか、チャンネルの中身を書き出す機能とか、Fifixにはないものも持ってる。

Fifixはその次、2026年12月2日。パッチ195個。自分の説明文（NOTICE）の中に、Venusの流れをくむGPL-3.0の派生だとはっきり書いてある。

似てるかどうかも数字で見てみた。パッチの名前が重なってるのは、FifixとBettercordで170個中151個、FifixとVenusで79個中76個。中身のファイル（bootstrap.js）も比べてみたら、Fifix側の行の84.0%がBettercordと重なってた（同じ行を1回だけ数える方法で計算）。

だから「FifixはBettercordから分かれたんじゃないか」と思うのは自然なんだけど、作ってる人たちがお互いのことを公式に言ったことはない。はっきり言えるのは、FifixがVenusの流れだと自分で言ってる、というところまで。

ついでに小さい話をすると、Fifixの説明文には古いバージョン番号「352.17」のままのところが7か所残ってる。こういうところにも前の名残が見える。

あと、BettercordとFifixは同じ場所に同じやり方で手を入れるので、両方を同時には使えない。どっちか1つ。

# 気をつけること

Discordのルール的にグレーなところがあるので、アカウントに何かある可能性は常にある。特にAccount Riskのやつは、説明文自体が危ないと書いてある。

対応してるDiscordが355.10に決まってるので、Discordが新しくなってもそのままは使えない。合うバージョンを用意し直す必要がある。

あと、一人で作ってるものなので、ある日更新が止まることもあり得る。Venusが実際にそうなった。

それでも、今のところ一番使いやすいのはFifixだと思う。

# おわりに

Aliucordの古さで困って、プラグインを集めるタイプをいくつか使って、Bettercordまで来て、Fifixに落ち着いた。

残った理由は、テーマとアイコンとフォントが全部そろってて、前のMODで使ってたテーマも持ってこれたことと、元のDiscordが新しいことと、設定が1か所で終わること。この3つだったと思う。

Discord MODを探してるなら、今はFifixがおすすめ！

# 参考リンク

- Fifix: https://github.com/fyfixCOM/fifix
- Fifixのパッチ一覧: https://github.com/fyfixCOM/fifix/blob/main/PATCHES.md
- Bettercord: https://github.com/Kevz-ozz/Bettercord-Patches
- Venus-Patches（終わってる）: https://github.com/VenusIsJaded/Venus-Patches
- Aliucord: https://github.com/Aliucord/Aliucord
- Revenge: https://github.com/revenge-mod/revenge-bundle
- Valenced: https://github.com/Valenced/valenced
- Rain: https://codeberg.org/raincord/rain
