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

# add grep function

> grep を VIM 上で実行するよりも、より高速な VSCode での検索機能を使用することを検討すべきでしょう。

grep 機能を nerdtree に追加するには、http://yp.xenophy.com/?p=78 を参考に https://gist.githubusercontent.com/masaakif/414375/raw/71cf6a760578c2d484a835a6195facd7fb1368c6/grep_menuitem.vim を ~/.vim/bundle/nerdtree/nerdtree_plugin/grep_menuitem.vim にコピーし、MacVim を再起動すると grep が可能になります。

```
"""" grep_menuitem.vim

"shove this in ~/.vim/nerdtree_plugin/grep_menuitem.vim
"
"A really rough integration of :grep with nerdtree. Adds a 'g' menu item that
"prompts the user for a search pattern to use with :grep. :grep is run on the
"selected dir (using the parent if a file is selected)
"
" Originally written by scrooloose
" (http://gist.github.com/205807)

if exists("g:loaded_nerdtree_grep_menuitem")
    finish
endif
let g:loaded_nerdtree_grep_menuitem = 1

call NERDTreeAddMenuItem({
            \ 'text': '(g)rep directory',
            \ 'shortcut': 'g',
            \ 'callback': 'NERDTreeGrep' })

function! NERDTreeGrep()
    let dirnode = g:NERDTreeDirNode.GetSelected()

    let pattern = input("Enter the search pattern: ")
    if pattern == ''
        echo 'Aborted'
        return
    endif

    "use the previous window to jump to the first search result
    wincmd w

    "a hack for *nix to make sure the output of "grep" isnt echoed in vim
    let old_shellpipe = &shellpipe
    let &shellpipe='&>'

    try
        exec 'silent cd ' . dirnode.path.str()
        exec 'silent grep -rn ' . pattern . ' .'
        " exec 'silent grep -rn ' . pattern . ' ' . dirnode.path.str()
    finally
        let &shellpipe = old_shellpipe
    endtry

    let hits = len(getqflist())
    if hits == 0
        echo "No hits"
    elseif hits > 1
        copen
        " echo "Multiple hits. Jumping to first, use :copen to see them all."
    endif

endfunction
```

