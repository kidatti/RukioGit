# RukioGit

Rukio Git は Git / GitHub のデスクトップクライアントです。このリポジトリはバイナリ配布専用です。

## ダウンロード

[最新リリース](https://github.com/kidatti/RukioGit/releases/latest) の Assets から、お使いの環境に合うファイルをダウンロードしてください。`<version>` にはバージョン番号が入ります（例: `RukioGit_0.1.9_macOS_arm64.dmg`）。

| 環境 | ファイル |
| --- | --- |
| macOS 13 以降 / Apple Silicon | `RukioGit_<version>_macOS_arm64.dmg` |
| Windows / x64 | `RukioGit_<version>_Windows_x64_setup.exe` |
| Linux / x64 | `RukioGit_<version>_Linux_x64.deb` または `RukioGit_<version>_Linux_x64.AppImage` |

macOS Intel 版は [v0.3.0](https://github.com/kidatti/RukioGit/releases/tag/v0.3.0) が最後です。v0.4.0 以降は配布しません。

機能と使い方は [Rukio Git の紹介ページ](https://www.apiless.com/rukio_git) をご覧ください。

Git を別途インストールしてください。Linux でサインイン情報を保存するには Secret Service（GNOME Keyring / KWallet など）が必要です。各リリースの説明で対応環境を確認してください。

macOS 版は **Developer ID で署名し、Apple の公証を受けています**。DMG を開き、`Rukio Git.app` を「アプリケーション」へコピーして起動してください。

M1 以降の Mac は Apple Silicon 向けの `macOS_arm64.dmg` を選びます。以前のバージョンをお使いの場合は、最新の DMG でアプリを置き換えてください。

`SHA256SUMS.txt` に各ファイルの SHA-256 を掲載します。

GitHub が自動表示する「Source code」は配布案内のアーカイブであり、アプリのソースコードは含みません。

## 不具合・お問い合わせ

不具合の報告やご要望は [Issues](https://github.com/kidatti/RukioGit/issues) にお寄せください。
不具合の報告には、利用バージョン、動作環境、再現手順を記載してください。
個人情報や認証情報は記載しないでください。
