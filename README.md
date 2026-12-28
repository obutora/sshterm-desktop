# SSH Term Desktop

A desktop app for Mac, Windows and Linux that shows the coding agents and terminals of your own machine and your SSH hosts in one window. The agents waiting for your approval or input come first, and you answer them in a chat view or in the terminal.

- **Agents:** Claude Code, Codex, Copilot CLI, Antigravity CLI, Pi and Oh My Pi
- **Connection:** straight to each host over SSH, with no relay server. Your own machine needs no SSH
- **Terminal and files:** split panes, shells that keep running after you close the app, a local and SFTP file editor, port forwarding
- **Price:** free for 14 days with every feature, then $9.99 once (¥1,500 in Japan) for up to 5 of your own machines. The trial needs no account; a purchase is linked to your Google or GitHub account

[Website](https://sshterm.iru-yo.com/desktop) · [Docs](https://sshterm.iru-yo.com/desktop/docs) · [日本語のサイト](https://sshterm.iru-yo.com/ja/desktop) · [日本語の使い方](https://sshterm.iru-yo.com/ja/desktop/docs)

This repository holds the installers and update files. The app's source code is not here. The helper it installs on hosts, stagent, is open source: [obutora/stagent](https://github.com/obutora/stagent).

## Download

| System | File |
|---|---|
| macOS 13 or later (Apple Silicon, Intel) | [SSHTermDesktop.dmg](https://github.com/obutora/sshterm-desktop/releases/latest/download/SSHTermDesktop.dmg) |
| Windows 11 (x64) | [SSHTermDesktop-Setup.exe](https://github.com/obutora/sshterm-desktop/releases/latest/download/SSHTermDesktop-Setup.exe) |
| Linux (x86_64, glibc 2.39 or later) | [SSHTermDesktop-linux-x86_64.tar.gz](https://github.com/obutora/sshterm-desktop/releases/latest/download/SSHTermDesktop-linux-x86_64.tar.gz) |

[How to install and start](https://sshterm.iru-yo.com/desktop/docs/getting-started). The Windows installer is not signed, so Windows asks before it runs. The Linux version has no OS notifications and does not save passwords.

## Also on your phone

SSH Term for [iPhone and iPad](https://apps.apple.com/app/id6759213045) (named SSH Term X) and [Android](https://play.google.com/store/apps/details?id=com.obuto.sshterm) opens the same sessions on the same hosts. It is a separate purchase.

---

## 日本語

手元のマシンと SSH のホストで動く coding agent（Claude Code・Codex など）と端末を、1 つのウィンドウで見守る Mac・Windows・Linux のアプリです。承認や入力を待っている agent が上に並び、チャット表示か端末で答えられます。

14 日間は全機能を無料で試せます。続けるなら ¥1,500 の買い切りで、自分の機械 5 台まで使えます。

このリポジトリでは、インストーラーと自動更新用のファイルを配っています。アプリのソースコードはありません。ダウンロードは上の表から、購入は[販売ページ](https://sshterm.iru-yo.com/ja/desktop)からどうぞ。
