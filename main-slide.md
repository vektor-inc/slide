---
marp: true
---
<!-- 
theme: vk-slide
size: 16:9
paginate: true
style: |
_paginate: false 
-->
<link href="./themes/vk-slide/fontawesome-free/css/all.css" rel="stylesheet">

# Aみんなどうしてる？<br> WordPress での AI 活用

VWSオンライン勉強会 #54

石川栄和@Vektor,Inc.

<!-- https://vektor.connpass.com/event/405149/ -->

<!-- _class: title -->
![bg](themes/vk-slide/images/vws_title_01_red.svg)

---

<!-- _class: title-chapter  -->
<!-- _paginate: false  -->
![bg](themes/vk-slide/images/vws_title_01_lightgray.svg)

# ようこそ！はじめに

---

## この勉強会について

運営 : 株式会社ベクトル

WordPressやウェブ制作にまつわる様々なテーマをとりあげて開催しているオンライン勉強会。

ご興味がある方であれば、経験や技術レベルに関係なく、どなたでもご参加いただけます。

<!--
また、ベクトル製品のアップデート情報・カスタマイズ・運用方法についてもご案内しています。
-->
---

この勉強会は無料ですが...

知見をシェアします！

というような崇高な精神ではやっていません。

---

<div style="font-size:3rem;margin-bottom:3rem;text-align:center">
＿人人人人人人人人人人人人人人人人＿<br>
＞　全ては自社製品PRのためです！！　＜<br>
￣Y^Y^Y^Y^Y^Y^Y^Y^Y^Y^Y^Y^Y^Y￣
</div>

---

## 宣伝

■ WordPress 用予約管理プラグイン
https://vk-booking-manager.com/

* ヘアサロン/ 整体 / セミナー / ツアーガイド / 宿泊 / 
レッスン<span style="color:#f00; ">(new!!)</span> など幅広く対応

* 買い切り & インストール数無制限
  → **自分で AI で作るより安い！**

---

## 宣伝 その2

■ WordPress テーマ Lightning / X-T9 （無料）

■ コピペで簡単にページが作れる VK Pattern Library
https://patterns.vektor-inc.co.jp/

■ 数クリックでデモサイトをまるごとインポート
https://vk-fullsite-installer.com/

無料版もあるけど... 

---

■ Vektor Passport

https://vws.vektor-inc.co.jp/vektor-passport

* ブロックエディタの機能を大幅に拡張するプラグイン
* スマポンシブの WordPress テーマ / ブロックブラグイン
* AB テストプラグイン
* 高速化プラグイン
* WordPress 一括管理プラグイン

などいろいろ使えます！

<!--

---

<h2 style="position:absolute;">メディアスポンサー</h2>


![75%](images/sakura-logo.png)

---

### さくらのレンタルサーバー

<div class="row" style="margin-bottom:30px;">  <div class="col-6"><img src="images/staging-sakura.png" alt="" style="max-width:100%" /></div>  <div class="col-6"></div></div>

ディレクトリ単位や簡単インストールでインストールした
WordPressを指定してステージング環境の作成や
スケジュールバックアップができます

---

<div class="row">  <div class="col-6"><img src="images/sakura-side.png" alt="" style="max-width:100%" /></div><div class="col-6"><img src="images/sakura-fsi.png" alt="" style="max-width:100%" /><br><br>ベクトル製品 2,000円OFF クーポン付き</div></div>

-->

---

## 勉強会中のコメント

勉強会中のコメントは YouTube の方によろしくお願いします。
なるべく拾っていきたいとは思っています。

#### 歓迎されること

* __チャットでわいわい__ コメントしてください。
* ぜひSNSにも投稿して盛り上げてください <strong>#wpvektor</strong>
* __やさしい言葉使い__ を心がけて、誰にとっても快適な勉強会となるようにご協力ください。

---

## 本日の内容

* ご挨拶・その他お知らせ（約10分）
* 本編（約40分）
* 質疑応答（〜20分程度）

<!-- * 懇親会・ユーザーフィードバック会 -->
---

## セッションの内容は後から振り返りできます

URLリンク情報などはコメント欄や  
X のアカウントから投稿します。

https://x.com/vektor_inc

フォローよろしくお願いいたします。



<!-- 動画もシェアされますので安心してゆっくり見てください。 -->

---

<!-- _class: title-chapter  -->
<!-- _paginate: false  -->
![bg](themes/vk-slide/images/vws_title_01_lightgray.svg)

# それでは本編スタート

---

## 今日の内容

主に AI を使った WordPress での編集やコンテンツ制作って、
個人的にどんな感じにしているのか、どんな活用方法があるのかを、実際に操作しながら紹介します。

みなさんがどんな感じに活用してるのかも是非コメントで教えてください！

---
<!-- _class: title-chapter  -->
<!-- _paginate: false  -->
![bg](themes/vk-slide/images/vws_title_01_lightgray.svg)

# ブラウザ操作

---

## AI のアプリ内ブラウザ

ChatGPT や Claude などのデスクトップアプリ内のブラウザをAIに操作させる

#### メリット

* 何も準備しなくても操作できる

#### デメリット

* 設定で許可しないと操作できない場合がある

---

## Chrome などのブラウザ拡張

ChatGPT や Claude などの公式のブラウザ拡張をインストールする

---

## ブラウザ操作のメリット・デメリット

#### メリット

* AI が直接ブラウザを操作するので、サイト側がAI対応していなくても人間が操作できる変種は全部操作可能
  → テーマのインストール等も可能

#### デメリット

* 遅い...
* ブラウザ閉じると操作できない

---

<!-- _class: title-chapter  -->
<!-- _paginate: false  -->
![bg](themes/vk-slide/images/vws_title_01_lightgray.svg)


## WordPress 公式の AI 連携

---

## MCP Adapter

https://ja.wordpress.org/plugins/mcp-adapter/

まぁ開発者向けというか、これをインストールしても一般人が気軽に使えるものではない

---

## WordPress Studio

WordPress 公式のデスクトップアプリ

* ChatGPT や Claude などのサブスクリプションと接続できる
* アプリ内から自然言語で指示

便利なんですけど...年明けの勉強会の題材なので詳細はその時に

https://vektor.connpass.com/event/417019/

---

<!-- _class: title-chapter  -->
<!-- _paginate: false  -->
![bg](themes/vk-slide/images/vws_title_01_lightgray.svg)

# ベクトルでの AI 活用

---

## VK AI Edit Mate<span style="font-size:32px;">（2025年3月頃リリース）</span>

https://www.vektor-inc.co.jp/service/wordpress-plugins/vk-ai-editmate/

* 管理画面から編集するスタイル
* APIキーが必要

でも...

---

## 個人的に API キー嫌い

* 一般のエンドユーザーには敷居が高い
* 都度追加課金が必要になる

---

<div style="font-size:54px;font-weight:bold;text-align:center;" >と思ってるそこのあなた！
</div>


<div class="bg-kao" style="bottom:20px;font-size:130px !important;">
m9っ・ｗ・）b
</div>


---

そんなあなたも...

<div style="font-size:60px;font-weight:bold;" >お手元のちゃっぴーさんでも<br>更新できるわよ！
</div>


<div class="bg-kao" style="bottom:20px;font-size:130px !important;">
m9っ・ｗ・）b
</div>

---

<center>
<img src="images/logo-set_ai-connector.svg" alt="" style="width:80%;margin-top:90px;margin-bottom:40px;" /></center>

<p class="text-center"><a href="https://github.com/vektor-inc/vk-ai-connector/">https://github.com/vektor-inc/vk-ai-connector/</a></p>

<div style="font-size:48px;font-weight:bold;text-align:center;" >＿人人人人人人人＿<br />
＞　爆誕（無料）　＜<br />
￣Y^Y^Y^Y^Y￣
</div>

---

## VK AI Connector<span style="font-size:32px;">（無料）</span>

https://www.vektor-inc.co.jp/service/wordpress-plugins/vk-ai-connector/

* ChatGPT / Claude の無料版やサブスクに繋げる！
<span style="font-size:21px">※ 無料版は ChatGPT 側は公式にはサポートされてなかったり、Claude は 1URL までなど制限あり
* お手元の ChatGPT / Claude から自然言語で更新可能！

---

### こんな事できます

* ダミー記事の投稿
* メニューの変更
* アイキャッチ画像の生成・適用
* 画像の alt 作成
* ユーザー毎に操作できる項目設定

クライアントさんに渡して
「チャッピーからも編集できますよ！」って言えます。

---

### 弱点というか各々頑張りポイント

#### シャレたレイアウトは難しい
  * ここは有料版で鋭意開発中
  * 各自でいい感じにページ生成するスキル作ればええんやで

#### カスタムフィールドは別途検討
* 全部操作できるとサニタイズの問題や保存形式などいろいろ問題になるので迂闊に全部対応できない
* 現状では個別に触れるように追加実装が必要

---

### デメリット

* 権限与えすぎるともし第三者がそのAIのアカウント操作できると書き換え放題になるよ！

---

<!-- _class: title-chapter  -->
<!-- _paginate: false  -->

# MCP接続を使ったカスタマイズ例

---

プラグイン固有のカスタムフィールドの編集を
できるようにしてる例

* VK Booking Manager Pro でメニューを追加する
* VK AB Testing で テストアイテムを追加する

現状は各プラグイン側で、MCPで扱えるカスタムフィールドを指定する必要があります。

---

例えば VK AI Connector で対応してないカスタムフィールドを操作対象にしたい場合...

■ VK AI Connector の権限設定UIなどを流用して追加する場合

以下みたいな感じで AI に投げれば...

「github.com/vektor-inc/vk-ai-connector の案内を読んで
◯◯を扱う WordPress プラグインを作って」と頼むだけ


---

開発中のものを少し...

---

<!-- _paginate: false -->

## 質疑応答

* みんなどんな感じで活用してるの？

なんでもどうぞ。

<div class="bg-kao bg-kao--right" style="bottom:20px;font-size:130px !important;">
（・ｗ・？
</div>


---

## フォローしてね

不定期で勉強会開催してます
https://vektor.connpass.com/

YouTube（アーカイブなどはこちら）
https://www.youtube.com/@VektorInc

X
https://x.com/kurudrive
https://x.com/vektor_inc

---

<!-- _paginate: false  -->

<center>

<p class="mt-48">ありがとうございました</p>


<!-- _class: title-chapter  -->
<!-- _paginate: false  -->
![bg](themes/vk-slide/images/vws_title_01_lightgray.svg)
