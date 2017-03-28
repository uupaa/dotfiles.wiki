mac から mac へお引っ越し

## OS Settings

- Window を3本指でドラッグ可能にする
  - https://support.apple.com/ja-jp/HT204609

## Software

- Box (Appはインストールせず Web Page から使用する)
- Google Chrome Stable + Canary
- Google IME
  - 辞書: box/pc-sync/Google.IME.dict.txt
- Xcode
- MacVim
  - https://github.com/splhack/macvim-kaoriya/releases/tag/20170322
- iTerm
- 夜フクロウ or Twitter (App Store)
- Line (App Store)
- OBS
- LadioCast
- VLC
- The Unarchiver (App Store)(4GB を超えるファイルの解凍に必要)
- AppCleaner
- Android File Transfer
- Audacity
- 0xED (不要かも)
- Docker
- SWFInvestigator
- Android Studio
- VS Code
    - Extensions: Beautify, ESLint, npm, Vim, TSLint, C/C++, C++ Intellisense
- VirtualBox
    - MSEdge - Win10_preview
- Slack
- Charles
- Gyazo (App Store)
- Skitch (App Store)

## DevEnv

```bash
cd ~
git clone git@github.com:uupaa/dotfiles.git
ln -s ~/dotfiles/.zshrc .zshrc
ln -s ~/dotfiles/.vimrc .vimrc
ln -s ~/dotfiles/.vimtemplate .vimtemplate
ln -s ~/dotfiles/.gvimrc .gvimrc
ln -s ~/dotfiles/.gitconfig .gitconfig
```

```bash
cd ~
mkdir ./.ssh
秘密鍵を box/ssh からコピー
```