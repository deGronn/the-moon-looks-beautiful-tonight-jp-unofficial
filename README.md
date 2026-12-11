# The Moon Looks Beautiful Tonight: Definitive Edition 日本語化MOD（非公式）

『The Moon Looks Beautiful Tonight: Definitive Edition』を日本語で遊ぶための、有志による非公式の翻訳MODです。

---

## はじめにお読みください

**これは有志が個人的に作成した非公式MODです。**

- ゲームの開発元（Team Cetacity / mokadevs）とは**一切関係がありません**。公認・許諾を受けたものでもありません。
- **このMODに関する問い合わせを開発元へ送らないでください。** 不具合の報告はこのページへお願いします。
- MODを導入した状態で発生した不具合は、開発元のサポート対象外です。
- **自己責任でご利用ください。** 導入によって生じたいかなる損害についても、作者は責任を負いません。
- セーブデータが破損する可能性は否定できません。大切なセーブデータは事前にバックアップしてください。
- ゲーム本体のアップデート後は正常に動作しなくなる場合があります。
- 権利者の方から要請があった場合は、すみやかに公開を停止します。

遊ぶには Steam 版のゲーム本体（無料）が必要です。本MODにゲーム本体のデータは含まれていません。

---

## 言語の切り替え

設定画面の「言語 / Language」で、日本語と English をいつでも切り替えられます。導入後の最初の起動は日本語になります。

---

## 自動アップデート

ゲームの起動時に、GitHub に新しいバージョンがあるかを確認し、あればタイトル画面でお知らせします。
「更新する」を選ぶとゲームが終了し、更新が終わると自動でゲームが起動し直します（Windows のみ）。

- お知らせはタイトル画面でだけ表示します。物語の途中で割り込むことはありません。
- ダウンロードしたファイルは、作者の署名と SHA-256 を確かめてから適用します。
- 通信する先は GitHub だけです。ゲームや利用者の情報は送信しません。
- オフラインのときは何もせずに起動します。

自動アップデートを使わない場合は、ゲームフォルダの `game` フォルダから `zz_jp_updater.rpy` と `zz_jp_updater.rpyc` を削除してください（翻訳はそのまま使えます）。

---

## ダウンロード

### [最新版をダウンロード](../../releases/latest/download/TheMoonLooksBeautifulTonightJP.zip)

リンクをクリックすると、そのままダウンロードが始まります。

バージョンや更新内容を確認してから選びたい場合は、[最新のリリースページ](../../releases/latest)を開いてください。
過去のバージョンは [Releases](../../releases) の一覧から取得できます。

### ダウンロードしたファイルの検証（任意）

[`.sha256`](../../releases/latest/download/TheMoonLooksBeautifulTonightJP.zip.sha256) ファイルを併せて配布しています。PowerShell で確認できます。

```powershell
Get-FileHash .\TheMoonLooksBeautifulTonightJP.zip -Algorithm SHA256
```

表示された値が `.sha256` の中身と一致すれば、ファイルは破損・改竄されていません。

---

## 導入方法

zip を解凍し、次のどれか1つを実行してください。どれを選んでも結果は同じです。

### 方法1: `インストール.bat`（おすすめ）

ダブルクリックするだけです。Steam の登録情報からゲームの場所を自動で探すので、
表示された場所で合っていれば、何も入力せずに Enter を押してください。

見つからなかった場合や、別の場所に入れている場合は、フォルダを入力します。
エクスプローラからフォルダをウィンドウへドラッグしても入力できます。

### 方法2: PowerShell

```powershell
PowerShell -ExecutionPolicy Bypass -File .\INSTALL_JP_PATCH.ps1 -GameRoot "ゲームフォルダのパス"
```

### 方法3: 手動でコピー（Mac・Linux もこちら）

zip の中の `game` フォルダを、ゲームフォルダの `game` フォルダに上書きコピーしてください。

### ゲームフォルダの場所

`TheMoonLooksBeautifulTonightDefinitiveEdition.exe` がある `TheMoonLooksBeautifulTonightDE` フォルダです。Steam 版の既定では以下にあります。

```
C:\Program Files (x86)\Steam\steamapps\common\The Moon Looks Beautiful Tonight Definitive Edition\TheMoonLooksBeautifulTonightDE
```

Steam ライブラリでゲームを右クリック →「管理」→「ローカルファイルを閲覧」で開くのは、この一つ上のフォルダです。
方法1・2ではそのフォルダを指定しても構いません。

方法1・2では、導入の前に配布ファイルが壊れていないか（SHA-256 の照合）と、ゲームが起動していないかを確認します。
前のバージョンの上から導入して問題ありません。上書き前のファイルは自動でバックアップされます。

---

## アンインストール（元に戻す）

### 方法1: `UNINSTALL_JP_PATCH.ps1`

zip に同梱の `UNINSTALL_JP_PATCH.ps1` を実行すると、MODで追加したファイルだけを削除します。

```powershell
PowerShell -ExecutionPolicy Bypass -File .\UNINSTALL_JP_PATCH.ps1 -GameRoot "ゲームフォルダのパス"
```

導入前の状態（前のバージョンや、移した別の日本語化）に戻したい場合は、
`_TheMoonLooksBeautifulTonightJP_Backups\（日時）\` にある `RESTORE_JP_PATCH.ps1` を実行してください。

### 方法2: 手動で削除

ゲームフォルダの `game` フォルダから、以下を削除してください。

- `zz_japanese.rpy` / `zz_japanese.rpyc`
- `jp_linebreak.py`
- `zz_jp_updater.rpy` / `zz_jp_updater.rpyc`
- `jp_updater` フォルダ
- `jp_patch_installed.json`
- `fonts\jp` フォルダ
- `tl\japanese` フォルダ

MODは原作のファイルを上書きしないので、上記を削除すれば元どおりになります。
削除後も言語の設定が「日本語」のまま残りますが、翻訳が無いため英語で表示されます（動作に問題はありません）。
バックアップ（ゲームフォルダの `_TheMoonLooksBeautifulTonightJP_Backups`）は自動では消えないので、不要なら削除してください。

---

## フォントとライセンス

| フォント | 用途 | ライセンス |
|---|---|---|
| DotGothic16 | 台詞・メニューなど（同梱） | SIL Open Font License 1.1 |
| Noto Sans JP Regular | 傍点「﹅」だけ（同梱） | SIL Open Font License 1.1 |

どちらも配布元の原本を無改変で同梱しています。ライセンス全文は zip 内の `game\fonts\jp\*-OFL.txt` に収録しています。

---

## 改変・再配布について

**本MODの改変および再配布を禁止します。**

- MODのファイルを改変したもの、および改変の有無を問わず、本MODを再配布しないでください。
- 他サイトへの転載、まとめサイト・アップローダー等への再アップロードもご遠慮ください。
- 翻訳データの一部または全部を、他の作品へ流用しないでください。
- 紹介していただく際は、ファイルそのものではなく、このページの URL を案内してください。

配布元をここに一本化させてください。改変版や古いバージョンが出回ると、動作しない、
あるいは開発元へ問い合わせが行くといった問題の切り分けができなくなるためです。

なお同梱しているフォントはそれぞれの配布元のライセンスに従います（上の表を参照）。
上記の制限は本MODの翻訳データおよびプログラムに対するもので、フォントの権利を制限するものではありません。

---

## 配信・動画での使用について

本MODを導入した状態でのプレイを、配信・動画投稿していただいても構いません。

その際は、**日本語表示が非公式のファン翻訳であること**を、概要欄やタイトル、コメントなどで一言添えていただくようお願いいたします。
開発元はファン翻訳を公認していません。本MODが公式の翻訳と誤認されることは避けたいと考えています。

MOD以外の部分については開発元のガイドラインに従ってください。

---

## 不具合の報告

[Issues](../../issues) への書き込み、または X（[@deGron_](https://x.com/deGron_)）で受け付けています。

次の情報を添えていただけると、調査が早く進みます。

- 発生した画面（できればスクリーンショット）
- 直前の状況
- MODのバージョン
- ゲームフォルダの `log.txt` と、あれば `traceback.txt` の内容

繰り返しになりますが、開発元へは問い合わせないでください。

---

## クレジット

- 翻訳・制作: [@deGron_](https://x.com/deGron_)

---

## 免責

本MODは現状有姿で提供されます。明示・黙示を問わずいかなる保証もありません。
利用によって生じた損害について、作者は一切の責任を負いません。

『The Moon Looks Beautiful Tonight: Definitive Edition』の著作権は開発元に帰属します。
本MODは翻訳テキストとその適用処理、フォントのみを提供するものであり、ゲーム本体のデータは含みません。
