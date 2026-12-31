# Chro-NOS

> CLIP STUDIO PAINT の `.clip` を保存するたびに自動コミットし、いつでも過去の状態に戻せるデスクトップアプリです。

[![Latest Release](https://img.shields.io/github/v/release/COHI3rd/chronos_public?display_name=tag&sort=semver)](https://github.com/COHI3rd/chronos_public/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-4F46E5)](https://github.com/COHI3rd/chronos_public/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-4F46E5)](#ライセンス)

公式サイト: <https://www.cohistudio-lab.com/chronos>

**お知らせ（2027-01-01）**: 正式版 1.0.0 から、[ライセンス](https://www.cohistudio-lab.com/chronos/license-1.0.0.txt)が MIT License から Chro-NOS の使用許諾に変わります。2027 年 1 月 31 日からは、無料で戻せる範囲と[利用規約](https://www.cohistudio-lab.com/chronos/terms-2027-01-31.html)も変わります。これまでに配布したバージョンは、MIT License のままです。くわしくは[お知らせの全文](https://www.cohistudio-lab.com/chronos/changelog.html#notice-2027-01-01)をご覧ください。

**Notice (2027-01-01)**: Starting with version 1.0.0, the [license](https://www.cohistudio-lab.com/chronos/license-1.0.0.txt) changes from the MIT License to the Chro-NOS License. The free restore range and the [Terms of Service](https://www.cohistudio-lab.com/chronos/terms-2027-01-31.html) (Japanese only) change on January 31, 2027. Versions released before 1.0.0 remain under the MIT License. See the [full notice](https://www.cohistudio-lab.com/chronos/changelog.html#notice-2027-01-01).

**お知らせ（2026-12-29）**: [利用規約](https://www.cohistudio-lab.com/chronos/terms.html)と[プライバシーポリシー](https://www.cohistudio-lab.com/chronos/privacy.html)を改定します。クラウドに、作品のほか、画像などのファイルも保存できるようになるため、その扱いを書き足しました。新しい規約は 2026 年 12 月 30 日から適用します。

**お知らせ（2026-12-28）**: [プライバシーポリシー](https://www.cohistudio-lab.com/chronos/privacy.html)、[利用規約](https://www.cohistudio-lab.com/chronos/terms.html)、[特定商取引法に基づく表記](https://www.cohistudio-lab.com/chronos/tokushoho.html)を改定します。有料プランの料金、お支払い、解約の方法と、手続きの時やお問い合わせの時に受け取る情報について書き足しました。新しい規約は 2026 年 12 月 29 日から適用します。

---

## ダウンロード

最新版は GitHub Release からダウンロードできます。

→ <https://github.com/COHI3rd/chronos_public/releases/latest>

| OS | ファイル名 | 備考 |
| --- | --- | --- |
| Windows 10 / 11 (64bit) | `Chro-NOS-x.y.z-win-x64.exe` | NSIS インストーラ |
| macOS 12 以降 (Apple Silicon) | `Chro-NOS-x.y.z-mac-arm64.dmg` | M1 / M2 / M3 / M4 など |
| macOS 12 以降 (Intel) | `Chro-NOS-x.y.z-mac-x64.dmg` | Intel Mac |

> `x.y.z` の部分は配布時点のバージョン番号（例: `0.2.0`）に置き換わります。

---

## Chro-NOS とは

Chro-NOS（クロ・ノス）は、CLIP STUDIO PAINT で `.clip` を **保存するたびに自動でその時点を記録** してくれるデスクトップアプリです。

イラスト・マンガ制作では、こんな経験はありませんか。

- 上書き保存を続けたら、数時間前の状態に戻したくても戻せない
- 「下書きに戻したい」「配色を別案に差し替えたい」と思ったときに過去のファイルが残っていない
- ファイルが壊れた / 別名保存を忘れて消えてしまった

Chro-NOS は CSP の外側で `.clip` ファイルを監視し、**保存のたびに自動でその時点をコミットとして記録** します。あとから「3 時間前のあの状態に戻したい」「下書きの段階を見たい」と思ったときに、ボタン 1 つで過去のどの時点にも戻せます。

CSP の動作を書き換えるプラグインではなく、**ファイルシステム上で `.clip` を監視するだけの完全な外部ツール** ですので、CSP のバージョンを問わず利用できます。

### 主な機能

- **自動コミット** — `.clip` を保存するたびに自動で履歴を記録（連続保存はまとめられます）
- **タイムトラベル復元** — 過去のどのコミットにも `.clip` を戻せます。戻り先より後の履歴は「別の歴史」として自動退避されます
- **ダッシュボード** — 累計作業時間 / レイヤー構成 / コミット時系列を俯瞰できる解析画面
- **CSP 作業時間の記録** — `.clip` 内の作業時間を読み取り、コミットごとに「どれくらい描いた時間か」を表示
- **マルチプロジェクト** — 最大 10 プロジェクトを同時に管理。CSP で `.clip` を開くと自動で検知して受け取ります
- **差分圧縮ストレージ（CAS）** — 保存時の容量を実測 73.5% 削減。連続コミットでもディスクを圧迫しません
- **多言語対応 11 言語** — 日本語 / English / 繁體中文 / 简体中文 / 한국어 / Español / Português / Français / Deutsch / Bahasa Indonesia / ไทย
- **常駐モード** — タスクバー / メニューバーから常駐稼働。CSP 起動中もバックグラウンドで監視

### こんなことはできません

期待値のすり合わせとして、現バージョンでできないこともご案内しておきます。

- CSP の挙動を書き換える機能はありません（プラグインではなくファイル監視ツールです）
- リアルタイム共同編集機能はありません
- レイヤー単位の差分マージはできません（コミット単位のロールバック / 別ブランチ保存になります）
- 公開中の版には、クラウドの機能は入っていません（パソコンの中のファイルだけで動作します）

---

## 動作環境

| 項目 | 要件 |
| --- | --- |
| OS | Windows 10 / 11、macOS 12 以降 |
| CLIP STUDIO PAINT | バージョン不問 |
| ストレージ | コミットごとに最大で `.clip` 1 ファイル分の容量を消費（差分圧縮で実測 73.5% 削減） |

---

## インストール

### Windows

1. Releases から `Chro-NOS-x.y.z-win-x64.exe` をダウンロード
2. ダブルクリックしてインストーラを起動（NSIS 形式）
3. 画面の案内に従ってインストールを完了
4. デスクトップショートカット、またはスタートメニューから起動

> Chro-NOS は Windows コード署名に対応していないため、初回起動時に SmartScreen の警告が表示される場合があります。**「詳細情報」→「実行」** からインストールを続行してください。

### macOS

1. お使いの Mac に合った `.dmg` をダウンロード
   - Apple Silicon（M1 / M2 / M3 / M4）の方は `arm64`
   - Intel Mac の方は `x64`
2. ダブルクリックしてマウント
3. `Chro-NOS.app` を `Applications` フォルダにドラッグ
4. **初回起動時のみ**、Finder から `Chro-NOS.app` を **右クリック → 開く** を選択し、確認ダイアログで「開く」をクリック

> Chro-NOS は Apple Notarization に対応していないため、初回起動時のみこの手順が必要になります。2 回目以降の起動は通常通りダブルクリックで開けます。

---

## 使い方（3 ステップ）

### 1. `.clip` を登録する

Chro-NOS を起動して、ホーム画面から登録します。経路は 2 つあります。

- **ホーム画面の「.clip を追加」** から対象ファイルを選択
- **CSP で `.clip` を開く** → 未管理ファイルを Chro-NOS が自動検知し、「管理を開始しますか？」ポップアップが表示されます

「管理を開始」を選ぶと最初のコミットが作られ、以降の保存が自動で履歴に積まれます。

### 2. CSP でいつも通り作業する

CSP で `.clip` を開いて、普段通り作業 → 保存（`Ctrl+S` / `Cmd+S`）するだけです。

- 連続保存は既定 3 秒間まとめられ、1 コミットになります
- コミットされると画面下部にトーストが表示されます
- アプリの操作は不要です

### 3. 過去の状態に戻す

アプリの **Log** タブから戻したいコミットを選び、「このコミットに戻す」を押します。

- **CSP で `.clip` を開いている場合は、必ず先に閉じてください**（CSP がファイルをロックするため）
- 戻り先より後の履歴は「別の歴史」として自動保存されるので、過去に戻った後でも元の状態に戻れます

詳しい操作方法は公式サイトのガイドをご覧ください。

→ <https://www.cohistudio-lab.com/chronos>

---

## フィードバック・お問い合わせ

Chro-NOS は β 版として公開中です。皆さまのフィードバックを歓迎しております。

- **アプリ内フィードバックフォーム（標準窓口）** — サイドバーの **ヘルプ** タブから、カテゴリ（バグ / 機能要望 / その他）を選んで送信できます。匿名で開発元に届きます
- **ユーザーアンケート** — 初回 14 日後 / 1 ヶ月後 / 以降半年ごとにホーム画面にバナーが表示されます。ご回答いただけると今後の改善に活かされます
- **アプリをインストールせずにお問い合わせいただきたい場合**、または上記以外のご連絡は、公式サイトのコンタクトフォームをご利用ください
  → <https://www.cohistudio-lab.com/contact>

> アプリ内フィードバックは「利用状況データ収集」の設定とは独立して送信されます（個別の意思表示として扱います）。

---

## ライセンス

MIT License. © 2026 COHI Studio

---

## このリポジトリについて

このリポジトリは **Chro-NOS のリリース成果物（インストーラ）配布専用** です。

- ソースコード・開発履歴・内部設計書は本リポジトリには含まれていません
- バグ報告やご要望は、**アプリ内フィードバックフォーム** が標準窓口です。アプリをインストールできない / されたくない場合は <https://www.cohistudio-lab.com/contact> をご利用ください

公式サイト: <https://www.cohistudio-lab.com/chronos>
