# Chro-NOS

> CLIP STUDIO PAINT で保存するたびに、その時の絵を自動で記録するアプリです。
> An app that records your picture for you, every time you save in CLIP STUDIO PAINT.

[![Latest Release](https://img.shields.io/github/v/release/COHI3rd/chronos_public?display_name=tag&sort=semver)](https://github.com/COHI3rd/chronos_public/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-4F46E5)](https://github.com/COHI3rd/chronos_public/releases/latest)
[![License](https://img.shields.io/badge/license-Chro--NOS%20License-4F46E5)](#ライセンス)

公式サイト / Official site: <https://www.cohistudio-lab.com/chronos/>

[日本語](#日本語) ・ [English](#english)

**お知らせ（2027-01-01）**: 作品をリンクで渡す機能と、客先に提出して返事をもらう機能を、準備ができ次第、ベータで先に使えるようにします。Pro プランの機能です。利用規約とプライバシーポリシーは、2027 年 1 月 2 日から変えます。[新しい利用規約](https://www.cohistudio-lab.com/chronos/terms-2027-01-02.html)・[お知らせの全文](https://www.cohistudio-lab.com/chronos/changelog.html#notice-share-2027-01-01)

**Notice (2027-01-01)**: As soon as it is ready, you will be able to share works with a link, and submit them to clients and get replies in the beta. This is a Pro feature. The Terms of Service and Privacy Policy (both in Japanese) change on January 2, 2027. [New Terms of Service](https://www.cohistudio-lab.com/chronos/terms-2027-01-02.html) (Japanese only) ・ [Full notice](https://www.cohistudio-lab.com/chronos/changelog.html#notice-share-2027-01-01)

**お知らせ（2027-01-01）**: 正式版 1.0.0 から、[ライセンス](https://www.cohistudio-lab.com/chronos/license-1.0.0.txt)が MIT License から Chro-NOS の使用許諾に変わります。2027 年 1 月 31 日からは、無料で戻せる範囲と[利用規約](https://www.cohistudio-lab.com/chronos/terms-2027-01-31.html)も変わります。これまでに配布したバージョンは、MIT License のままです。くわしくは[お知らせの全文](https://www.cohistudio-lab.com/chronos/changelog.html#notice-2027-01-01)をご覧ください。

**Notice (2027-01-01)**: Starting with version 1.0.0, the [license](https://www.cohistudio-lab.com/chronos/license-1.0.0.txt) changes from the MIT License to the Chro-NOS License. The free restore range and the [Terms of Service](https://www.cohistudio-lab.com/chronos/terms-2027-01-31.html) (Japanese only) change on January 31, 2027. Versions released before 1.0.0 remain under the MIT License. See the [full notice](https://www.cohistudio-lab.com/chronos/changelog.html#notice-2027-01-01).

---

## 日本語

### ダウンロード

[公式サイト](https://www.cohistudio-lab.com/chronos/download.html)か、[GitHub Releases](https://github.com/COHI3rd/chronos_public/releases/latest) からダウンロードできます。

| OS | ファイル |
| --- | --- |
| Windows 10 / 11（64 ビット） | `Chro-NOS-x.y.z-win-x64.exe` |
| macOS 12 以降（M1 以降） | `Chro-NOS-x.y.z-mac-arm64.dmg` |
| macOS 12 以降（Intel） | `Chro-NOS-x.y.z-mac-x64.dmg` |

`x.y.z` はバージョンの番号です。`.zip`・`.blockmap`・`.yml` は自動更新が使う物なので、ダウンロードは要りません。

- **Windows**: 「Windows によって PC が保護されました」と出たら、「詳細情報」→「実行」の順に押します。コード署名（配布元を証明する仕組み）に対応していないため、この表示が出ます
- **Mac**: 開いた画面で、Chro-NOS のアイコンを「アプリケーション」フォルダへドラッグします。最初の 1 回だけ確認が出るので、「開く」を押します。Apple の公証（配布前の確認）を受けています

### できること

- **保存するたびに自動で記録**: 選んだフォルダの中の作品を自動で見つけ、保存するたびに記録します。1 つずつ登録しなくても始まります
- **前の絵と見くらべる・戻す**: 2 つの時点の絵を並べたり重ねたりして見くらべ、過去の絵に戻せます。戻す前の絵も「ブランチ」として残ります
- **`.clip`・`.psd`・`.cmc` に対応**: 複数ページの漫画（`.cmc`）は、1 冊にまとまって並びます。レイヤーの差分と作業時間が出るのは `.clip` だけです
- **クラウドに残す（Pro）**: 作品と履歴をインターネット上にも残し、パソコンが壊れた時や、ほかのパソコンで描く時に取り出せます
- **11 の言語で表示**

CLIP STUDIO PAINT の外から作品のファイルを見て記録する、独立したツールです。株式会社セルシスとは関係ありません。

Chro-NOS は、作品を必ず元に戻せるとお約束するものではありません。大切な作品は、別の場所にも控えを取ってください。

### 料金

パソコンの中だけで使う分は、無料です。アカウントも要りません。

無料では、過去 30 日のコミット（記録の 1 つ）と、最新のコミットに戻せます。タグを付けたコミットには、30 日を過ぎた後も戻せます。記録の数に上限はなく、30 日を過ぎたコミットも消えません。見ることと比べることは、いつでも無料です。漫画全体を 1 回で戻す操作は、Pro の機能です。この範囲は、2027 年 1 月 31 日からです。

有料の Pro プランは、月 $10、年払いなら $100 です。クラウドを 50 GB まで使え、あとから容量を足せます。くわしくは[料金プラン](https://www.cohistudio-lab.com/chronos/download.html#pricing)をご覧ください。

### 使い方と問い合わせ

- [使い方](https://www.cohistudio-lab.com/chronos/guide.html)（0.6 から更新する方は[こちら](https://www.cohistudio-lab.com/chronos/guide.html#update)）
- [よくある質問](https://www.cohistudio-lab.com/chronos/faq.html)
- [更新履歴](https://www.cohistudio-lab.com/chronos/changelog.html)
- 不具合や要望は、アプリの設定の「ヘルプとアプリについて」にある「問い合わせと要望」から送れます。[お問い合わせフォーム](https://www.cohistudio-lab.com/contact)もお使いいただけます

### ライセンス

© 2026 COHI Studio。使える条件は [LICENSE](LICENSE) をご覧ください。

- 個人でも仕事でも、無料でお使いいただけます
- 描いた作品の権利は、すべてあなたのものです
- アプリの再配布・販売・改変した物の配布はできません。紹介する時は、公式サイトかこのページのリンクをお使いください
- 1.0.0 より前に配布したバージョン（ベータ版を含む）は、これからも [MIT License](LICENSE-MIT.txt) のままです

[利用規約](https://www.cohistudio-lab.com/chronos/terms.html) ・ [プライバシーポリシー](https://www.cohistudio-lab.com/chronos/privacy.html) ・ [特定商取引法に基づく表記](https://www.cohistudio-lab.com/chronos/tokushoho.html)

このリポジトリは、アプリのインストーラを置くための場所です。ソースコードは公開していません。

---

## English

### Download

Get the app from the [official site](https://www.cohistudio-lab.com/chronos/download.html) or [GitHub Releases](https://github.com/COHI3rd/chronos_public/releases/latest).

| OS | File |
| --- | --- |
| Windows 10 / 11 (64-bit) | `Chro-NOS-x.y.z-win-x64.exe` |
| macOS 12 or later (M1 or later) | `Chro-NOS-x.y.z-mac-arm64.dmg` |
| macOS 12 or later (Intel) | `Chro-NOS-x.y.z-mac-x64.dmg` |

`x.y.z` is the version number. The `.zip`, `.blockmap` and `.yml` files are for automatic updates; you do not need them.

- **Windows**: if you see “Windows protected your PC”, press “More info”, then “Run anyway”. This appears because the app is not code-signed
- **Mac**: drag the Chro-NOS icon into the Applications folder in the window that opens. The first time only, macOS asks if you want to open the app. Press “Open”. The app is notarized by Apple

### What it does

- **Records automatically**: works in the folder you choose are found for you and recorded every time you save. You do not need to register them one by one
- **Compare and go back**: see two points side by side or overlaid, and go back to earlier pictures. The picture you leave is kept as a branch
- **Works with `.clip`, `.psd` and `.cmc`**: a multi-page comic (`.cmc`) appears as one item. Layer differences and work time are shown for `.clip` only
- **Keep it in the cloud (Pro)**: your works and history are also kept online, so you can get them back if your computer breaks or when you draw on another one
- **Available in 11 languages**

Chro-NOS is an independent tool that watches your work files from outside CLIP STUDIO PAINT. It is not affiliated with CELSYS, Inc.

Chro-NOS cannot promise that your work can always be recovered. Please keep another backup of important work.

### Pricing

Using Chro-NOS on your computer alone is free, and you don't need an account.

On the free plan, you can restore commits (recorded saves) from the past 30 days and the latest commit. Tagged commits can be restored after that, too. There is no limit on how much is recorded, and commits older than 30 days are not deleted. You can always view and compare them for free. Restoring a whole comic in one step is a Pro feature. This applies from January 31, 2027.

The paid Pro plan is $10 a month, or $100 a year. It includes 50 GB of cloud storage, and you can add more. See [Plans](https://www.cohistudio-lab.com/chronos/download.html#pricing).

### Guide and contact

- [Guide](https://www.cohistudio-lab.com/chronos/guide.html) ([updating from 0.6](https://www.cohistudio-lab.com/chronos/guide.html#update))
- [FAQ](https://www.cohistudio-lab.com/chronos/faq.html)
- [Changelog](https://www.cohistudio-lab.com/chronos/changelog.html)
- To send a bug report or a request, open Settings in the app, go to “Help and about”, and write under “Contact and requests”. You can also use the [contact form](https://www.cohistudio-lab.com/contact)

### License

© 2026 COHI Studio. See [LICENSE](LICENSE) for the full terms.

- Free for personal and commercial use
- Everything you create is yours
- You may not redistribute or sell the app, or distribute modified versions of it. To share it, please use a link to the official site or this page
- Versions before 1.0.0, including betas, remain under the [MIT License](LICENSE-MIT.txt)

[Terms of Service](https://www.cohistudio-lab.com/chronos/terms.html) ・ [Privacy Policy](https://www.cohistudio-lab.com/chronos/privacy.html) ・ [Legal notice](https://www.cohistudio-lab.com/chronos/tokushoho.html) (Japanese only)

This repository only hosts the installers. The source code is not published.
