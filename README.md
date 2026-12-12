# 『The Moon Looks Beautiful Tonight: Definitive Edition』日本語化MOD（非公式）

『The Moon Looks Beautiful Tonight: Definitive Edition』を日本語で遊ぶための、有志による非公式の翻訳MODです。

## はじめにお読みください

**これは有志が個人的に作成した非公式MODです。**

- ゲームの開発元・販売元とは**一切関係がありません**。公認・許諾を受けたものでもありません。
- **このMODに関する問い合わせを開発元へ送らないでください。** MODを導入した状態で発生した不具合は、開発元のサポート対象外です。
- **自己責任でご利用ください。** 本MODの使用によって生じた不具合や問題について、作成者は責任を負いません。
- セーブデータが破損する可能性は否定できません。**大切なセーブデータは事前にバックアップしてください。**
- 今後のアップデートで動かなくなる可能性があります。
- 遊ぶには別途『The Moon Looks Beautiful Tonight: Definitive Edition』本体（Steam版・無料）が必要です。本MODにゲーム本体は含まれていません。
- 権利者の方から要請があった場合は、すみやかに公開を停止します。

## ダウンロード

### ⬇ [**最新版をダウンロード**](../../releases/latest/download/TheMoonLooksBeautifulTonightJP.zip)

**※押すとそのままダウンロードが始まります**

## 導入方法

zipを解凍し、**3つの方法のうちどれか1つ**を実行してください。

### 方法1：`インストール.bat`（おすすめ）

ダブルクリックするだけです。Steamの登録情報からゲームの場所を自動で探すので、表示された場所で合っていれば、**何も入力せずに Enter** を押してください。見つからなかった場合や別の場所に入れている場合は、フォルダを入力します（エクスプローラからドラッグしても入力できます）。

### 方法2：PowerShell

```powershell
PowerShell -ExecutionPolicy Bypass -File .\INSTALL_JP_PATCH.ps1 -GameRoot "ゲームフォルダのパス"
```

ゲームフォルダは `TheMoonLooksBeautifulTonightDefinitiveEdition.exe` がある `TheMoonLooksBeautifulTonightDE` フォルダです（Steam版の既定：`C:\Program Files (x86)\Steam\steamapps\common\The Moon Looks Beautiful Tonight Definitive Edition\TheMoonLooksBeautifulTonightDE`）。

### 方法3：手動でコピー（Mac・Linuxもこちら）

zipの中の `game` フォルダを、ゲームフォルダの `game` フォルダに上書きコピーしてください。

## アンインストール方法

zipに同梱の `UNINSTALL_JP_PATCH.ps1` を実行すると、MODで追加したファイルだけを削除します。

```powershell
PowerShell -ExecutionPolicy Bypass -File .\UNINSTALL_JP_PATCH.ps1 -GameRoot "ゲームフォルダのパス"
```

前の版に戻したい場合は、`_TheMoonLooksBeautifulTonightJP_Backups\（日時）\` にある `RESTORE_JP_PATCH.ps1` を実行してください。

手動で削除する場合は、ゲームフォルダの `game` フォルダから、以下を削除してください。

- `zz_japanese.rpy` / `zz_japanese.rpyc`
- `jp_linebreak.py`
- `zz_jp_updater.rpy` / `zz_jp_updater.rpyc`
- `jp_updater` フォルダ
- `jp_patch_installed.json`
- `fonts\jp` フォルダ
- `tl\japanese` フォルダ

削除後も言語の設定が「日本語」のまま残りますが、翻訳が無いため英語で表示されます（動作に問題はありません）。バックアップ（`_TheMoonLooksBeautifulTonightJP_Backups`）は自動では消えないので、不要なら削除してください。

## 自動アップデート

ゲームの起動時に新しい版があるかを確認し、あれば**タイトル画面**でお知らせします（Windowsのみ）。

- **「更新する」**を選ぶとゲームが終了し、更新が終わると自動でゲームが再起動します。
- お知らせはタイトル画面でだけ表示します。物語の途中で割り込むことはありません。
- ダウンロードしたファイルは、作成者の署名とSHA-256を確認してから適用します。確認できない場合は何も変更しません。
- 更新前のファイルは `_TheMoonLooksBeautifulTonightJP_Backups` へ自動でバックアップされます。途中で失敗した場合は自動で元に戻します。
- 起動時の確認で通信する先はGitHubのみです。必要な情報以外は送信しません。

使わない場合は、ゲームフォルダの `game` フォルダから `zz_jp_updater.rpy` と `zz_jp_updater.rpyc` を削除してください。

## 注意事項

以下を必ず読んで理解した上で使用してください。

- 導入後、日本語で起動します。設定画面の「言語 / Language」で、日本語と英語をいつでも切り替えられます。
- 本MODは現状有姿で提供されます。明示・黙示を問わずいかなる保証もありません。利用によって生じた損害について、作成者は一切の責任を負いません。
- 『The Moon Looks Beautiful Tonight: Definitive Edition』の著作権は開発元に帰属します。本MODにゲーム本体のデータは含みません。

## フォントとライセンス

| フォント | 用途 | ライセンス |
| --- | --- | --- |
| DotGothic16 | 台詞・メニューなど（同梱） | SIL Open Font License 1.1 |
| Noto Sans JP Regular | 傍点「﹅」だけ（同梱） | SIL Open Font License 1.1 |

2フォントとも**配布元の原本を無改変で同梱**しています。
ライセンス全文は、同梱の `game\fonts\jp\*-OFL.txt` を参照してください。

## 改変・再配布について

- 本MODの**改変および再配布を禁止します。** 改変の有無を問わず、再配布・転載・再アップロードはご遠慮ください。
- 翻訳データを他のMODや作品へ流用しないでください。
- 紹介の際は、ファイルそのものではなく**このページのURLを案内してください**。
- 同梱フォントは**それぞれの配布元のライセンスに従います**。上記の制限は本MODの翻訳データおよびプログラムに対するもので、フォントの権利を制限するものではありません。

## 配信・動画での使用について

本MODを導入した状態でのプレイを配信・動画投稿していただいても構いません。その際は、**日本語表示が非公式のファン翻訳であること**を、概要欄やタイトル、コメントなどで一言添えてください。MOD以外の部分については、開発元のガイドラインに従ってください。

## 不具合の報告

不具合や要望は X（[@deGron\_](https://x.com/deGron_)）か[Issues](../../issues)へお願いします。

**※すべてに対応できるとは限りません。ご了承ください。**
