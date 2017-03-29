Mac El Capitan から Mac Sierra へお引っ越し

## OS Settings

- Window を3本指でドラッグ可能にする
  - https://support.apple.com/ja-jp/HT204609

## Software

- Box (Appはインストールせず Web Page から使用する)
- Google Chrome Stable + Canary
- Google IME
  - 辞書: box/pc-sync/Google.IME.dict.txt
- Xcode
- Xcode command line tools
    - menu -> Xcode -> Open Developer Tools -> More Developer Tools -> (open WebPage, Login Apple Dev ID) -> Download DeveloperTools
- MacVim - https://github.com/splhack/macvim-kaoriya/releases/tag/20170322
- iTerm - https://www.iterm2.com/
- 夜フクロウ (App Store)
- Line (App Store)
- OBS - https://obsproject.com/
- LadioCast (App Store)
- VLC - http://www.videolan.org/
- AppCleaner - http://freemacsoft.net/appcleaner/
- Android File Transfer - https://www.android.com/filetransfer/
- Audacity - http://www.audacityteam.org/
- 0xED - http://www.suavetech.com/0xed/
- Docker - https://store.docker.com/
- SWFInvestigator - http://labs.adobe.com/technologies/swfinvestigator/
- Android Studio - https://developer.android.com/studio/
- VS Code - https://code.visualstudio.com/
    - Extensions: Beautify, ESLint, npm (npm support for VS Code), Vim, TSLint, C/C++, C++ Intellisense
- VirtualBox - https://www.virtualbox.org/
    - MSEdge - Win10_preview - https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/
    - 共有フォルダ `mkdir ~/Downloads/VM-SHARE` 自動マウント
- The Unarchiver (App Store)(4GB を超えるファイルの解凍に必要)(Sierra ではOS標準で解答できるため不要っぽい)
- Slack (App Store)
- Charles - https://www.charlesproxy.com/
- Gyazo - https://gyazo.com/download/
- Skitch (App Store)

# Change Shell

`cat /etc/shells` で利用可能なシェルとパスを確認し `chsh -s /bin/zsh` でシェルを変更。ターミナルを再起動

```bash
cat /etc/shells

> /bin/bash
> /bin/csh
> /bin/ksh
> /bin/sh
> /bin/tcsh
> /bin/zsh

chsh -s /bin/zsh
```

# 秘密鍵/公開鍵

秘密鍵を box/ssh などからコピーし、パーミッションを 0600 に変更。  
これを忘れると `WARNING: UNPROTECTED PRIVATE KEY FILE` と怒られる。

```bash
cd ~
mkdir ./.ssh
cp id_rsa ./.ssh
cp id_rsa.pub ./.ssh
chmod 0600 id_rsa
chmod 0600 id_rsa.pub
```

# dotfiles の適用

```bash
cd ~
git clone git@github.com:uupaa/dotfiles.git
ln -s ~/dotfiles/.zshrc .zshrc
ln -s ~/dotfiles/.vimrc .vimrc
ln -s ~/dotfiles/.vimtemplate .vimtemplate
ln -s ~/dotfiles/.gvimrc .gvimrc
ln -s ~/dotfiles/.gitconfig .gitconfig
```
