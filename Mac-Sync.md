# Mac-Sync

mac から mac へのお引っ越し手順

## Software

- Box
- Google Chrome Stable + Canary
- Google IME
  - 辞書: box/pc-sync/Google.IME.dict.txt
- MacVIM
  - https://github.com/splhack/macvim-kaoriya/releases/tag/20170322
- iTerm
- Twitter
- Line
- OBS
- VS Code
    - Extensions: Beautify, ESLint, npm, Vim, TSLint, C/C++, C++ Intellisense
- VirtualBox
    - MSEdge - Win10_preview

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