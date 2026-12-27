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

* ヘアサロン/ 整体 / セミナー / ツアーガイド / 宿泊 / レッスン など幅広く対応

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

GitHub、名前はよく聞くけれど...

<div class="list-icon">

<i class="fa-regular fa-circle-question"></i> そもそも何をするサービスなの？
<i class="fa-regular fa-circle-question"></i> Git とは何が違うの？
<i class="fa-regular fa-circle-question"></i> エンジニアじゃなくても使えるの？
<i class="fa-regular fa-circle-question"></i> リポジトリ、コミット、プルリクエスト……言葉が難しい

</div>

という方に向けて、実際に操作しながら基本を紹介します。

---

<!-- _paginate: false -->

## 今日のゴール

<p style="font-size:44px;font-weight:bold;line-height:1.6;margin-top:1em;">
GitHub で何ができるのかがわかる<br>
自分の案件での活用方法がわかる
</p>

<div class="bg-kao bg-kao--right" style="bottom:30px;font-size:130px !important;">
（・ｗ・
</div>

---


---

## 今日やらないこと

<div class="alert alert-warning">

* 難しい Git コマンドを覚える
* 複雑なブランチ操作の話
* CI/CD や自動デプロイの話

</div>

<i class="fa-sharp fa-solid fa-arrow-right"></i> 今日は<b class="text-danger">ブラウザと VS Code だけ</b>で進めます。

---

※ はじめに

本日は「普段コードを書かないウェブ制作者」を想定して、  
かなりざっくりした説明をします。

厳密には違う表現も出てくると思いますが、  
まずは全体像をつかんでもらうことを優先します。  
あらかじめご了承ください。

<div class="bg-kao bg-kao--left" style="bottom:1em;">
|・ｗ・）.oO（ ざっくり ）
</div>

---

## 本日の流れ

<div style="font-size:30px;line-height:1.7">

1. Git / GitHub って何？


</div>

---

<!-- _class: title-chapter  -->
<!-- _paginate: false  -->
![bg](themes/vk-slide/images/vws_title_01_lightgray.svg)

# 1. ****

---

<!-- _paginate: false -->

# みなさん、<br>制作データどう管理してます？

<div class="bg-kao bg-kao--right" style="bottom:30px;font-size:150px !important;">
（・ｗ・？
</div>

---

---

<!-- _paginate: false -->

## 質疑応答

* GitHub についてわからないこと
* 実際のウェブ制作での使い方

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

### <center>ありがとうございました
