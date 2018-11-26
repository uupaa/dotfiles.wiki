via: http://note.kurodigi.com/vim-vundle-install/

Vundle をインストールし設定します。

```sh
$ cd ~
$ mkdir -p ~/backup/vim 
$ ln -s ~/dotfiles/.gvimrc .gvimrc
$ ln -s ~/dotfiles/.vimrc .vimrc
$ ln -s ~/dotfiles/.zshrc .zshrc
$ ln -s ~/dotfiles/.vimtemplate .vimtemplate
```

Vundle をインストール

```sh
$ cd ~
$ mkdir .vim
$ git clone https://github.com/gmarik/Vundle.vim.git ~/.vim/bundle/Vundle.vim
```

`~/.vimrc` を編集します。

```rc
set nocompatible              " be iMproved, required
filetype off                  " required

" set the runtime path to include Vundle and initialize
set rtp+=~/.vim/bundle/Vundle.vim
call vundle#begin()

Plugin 'gmarik/Vundle.vim'

call vundle#end()            " required
filetype plugin indent on    " required
```

MacVIM を再起動し `:VundleInstall` を実行します(`:PluginInstall` でもOKです)。
