古い Mac から 新しい Mac にお引っ越し

## Add Working Directory

作業ディレクトリとバックアップディレクトリを作成してから作業する。終わったら消す

```bash
mkdir ~/wip    # 作業全般をここで行う
mkdir ~/backup # もろもろのバックアップ用
```

## Add Software

- IME
  - Google IME
- Editor
  - [Mac VIM](https://code.google.com/p/macvim-kaoriya/)
  - 0xED - http://www.suavetech.com/0xed/
  - Visual Studio Code - https://code.visualstudio.com/
    - Extensions: Beautify, ESLint, npm (npm support for VS Code), Vim, TSLint, C/C++, C++ Intellisense
- Browser
  - Google Chrome
  - Google Chrome Canary
  - Safari Technology Preview - https://developer.apple.com/safari/download/
- DevTools
  - The Unarchiver (App Store)(4GB を超えるファイルの解凍に必要)(Sierra以降ではOS標準で解凍できるため不要?)
  - iTerm - https://www.iterm2.com/
  - AppCleaner - http://freemacsoft.net/appcleaner/
  - Xcode
  - Xcode command line tools
    - Xcode を起動し menu の Xcode から Open Developer Tools -> More Developer Tools -> (open WebPage, Login Apple Dev ID) -> Download DeveloperTools
  - HomeBrew `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
  - Android File Transfer - https://www.android.com/filetransfer/
  - Android Studio - https://developer.android.com/studio/
  - Charles - https://www.charlesproxy.com/
  - Gyazo - https://gyazo.com/download/
  - Skitch (App Store)
  - ag `brew install ag`
  - node `brew install node`
  - VirtualBox - https://www.virtualbox.org/
    - MSEdge - Win10_preview - https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/
    - 共有フォルダ `mkdir ~/Downloads/VM-SHARE` 自動マウント
  - ffmpeg `brew install ffmpeg`
- Container
  - Docker - https://store.docker.com/
- Sync
  - Box (必要に応じて)(Appはインストールせず Web Page から使用する)
- SNS
  - Slack (App Store)
  - 夜フクロウ (App Store)
  - Line (App Store)
- HttpServer
  - nginx `brew install nginx`
   - /usr/local/etc/nginx/nginx.conf を自分用の設定に置き換える
  - Python簡易サーバ `$ python -m SimpleHTTPServer 8888`
- Media
  - OBS - https://obsproject.com/
  - LadioCast (App Store)
  - VLC - http://www.videolan.org/
  - Audacity - http://www.audacityteam.org/
  - SWFInvestigator - http://labs.adobe.com/technologies/swfinvestigator/
- node
   - WebModule でビルドする場合は `brew install node@0.12`


## Settings

- Keyboard
  - ショートカット
    - Left ペインの キーボードを選択、 "次のウインドウを操作対象にする" のショートカットを COMMAND + SPACE に変更する。
      - Spotlight のショートカットキーと衝突するので、Spotlight のショートカットキーをチェックボックスで off にする
      - これで、COMMAND + SPACE で同種の Window間をトグルで移動できるようになる。 Chrome や vim を複数開いているときに COMMAND + SPACE でウインドウ間を移動できる。
    - KeyRepeat 設定 - http://vimtaku.github.io/blog/2017/01/29/keyrepeat/ を参考に設定。再起動で適用される

      ```bash
      defaults find KeyRepeat     # 現在の設定をダンプ

      > Found 2 keys in domain 'Apple Global Domain': {
      >    InitialKeyRepeat = 9;
      >    KeyRepeat = 2;
      > }
 
      defaults write -g InitialKeyRepeat -int 9  # 設定
      defaults write -g KeyRepeat -int 2         # 設定
      ```

- 共有
  - コンピューター名 ▶ 短い名前に変更 (eg: NewMBA
- トラックパッド
  - ポイントとクリック
    - 軌道の速さを調節
  - スクロールとズーム
    - [ ] スクロールの方向: ナチュラル
  - その他のジェスチャ
    - [x] Mission Control ▶ 4本指で上にスワイプ
    - [x] アプリケーションExpose ▶ 4本指で下にスワイプ
    - [x] 3本指でウインドウをドラッグ可能にする - https://support.apple.com/ja-jp/HT204609

- アクセシビリティ
  - ズーム機能(プレゼンなどの必要に応じて設定)
    - [x] キーボードショートカットを使ってズーム
    - [x] スクロールジェスチャと修飾キーを使ってズーム
  - マウスとトラックパッド
    - トラックパッドオプション
      - [x] ドラッグを有効にする 三本指のドラッグ

- 日付と時刻
  - 時計
    - [x] 日付を表示

- ネットワーク
  - WiFi (必要なら有線LANも)
    - VPN (必要なら設定)

- キーボード
  - ユーザ辞書
    - [ ] 英字入力中にスペルを自動変換
    - [ ] 文頭を自動的に大文字にする
- Google IME
  - 環境設定
    - 一般
      - ローマ字・かな入力 ▶ かな
      - ￥ キーで入力する文字 ▶ バックスラッシュ
      - スペースの入力 ▶ 半角
      - キー設定の選択 ▶ ATOK
- Google Chrome
    - 既存のアカウントでログインし sync する
- Google Chrome Canary
    - 既存のアカウントでログインし sync する
- iTerm2
    - Preferences
        - General
            - [x] Allow Clipboard access to terminal apps
- 夜フクロウ
    - 設定
        - 表示
            - [x] 片思いバッジを表示する
        - テキスト入力
            - 投稿に使用するキー Return ▶ Control + Return
        - 通知
            - [ ] 効果音を有効化する
        - サービス
            - イメージサービス
                - http://gadget-shot.com/apps/mac-apps/22638
- Google IME
  - 辞書は box/pc-sync/Google.IME.dict.txt に sync しておいて新Mac側で取り込む



# Shell

`cat /etc/shells` で利用可能なシェルとパスを確認し `chsh -s /bin/zsh` で zshにシェルを変更。ターミナルを再起動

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

# Add RSA Key pairs

手持ちの秘密鍵をコピーし、パーミッションを 0600 に変更。  
これを忘れると `WARNING: UNPROTECTED PRIVATE KEY FILE` と怒られる。

```bash
cd ~
mkdir ./.ssh
cp id_rsa ./.ssh
cp id_rsa.pub ./.ssh
chmod 0600 id_rsa
chmod 0600 id_rsa.pub
```

新規に作成する場合は、以下の手順で作成後に GitHub 等に登録しておく

参考: https://help.github.com/articles/generating-ssh-keys/

```sh
cd ~
mkdir ./.ssh
ls -al ~/.ssh
ssh-keygen -t rsa -C "uupaa.js@gmail.com"

> Generating public/private rsa key pair.
> Enter file in which to save the key (~/.ssh/id_rsa):   [ENTER] をタイプ
> Enter passphrase (empty for no passphrase):  パスフレーズを入力
> Enter same passphrase again: パスフレーズを再入力
> Your identification has been saved in ~/.ssh/id_rsa.
> Your public key has been saved in ~/.ssh/id_rsa.pub.
> The key fingerprint is:
> 16:57:3f:66:....:fe:6c:eb uupaa.js@gmail.com

eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa

> Enter passphrase for ~/.ssh/id_rsa:  パスフレーズを入力
> Identity added: ~/.ssh/id_rsa (~/.ssh/id_rsa)

pbcopy < ~/.ssh/id_rsa.pub   クリップボードに公開鍵がコピーされる
```

この状態で GitHub にログインし、 https://github.com/settings/ssh で `[Add SSH Key]` をクリックし Title に適当な名前を設定し、
Key に先ほどコピーした 公開鍵をペーストし `[Add Key]` をクリックして登録

# dotfiles

```bash
cd ~
git clone git@github.com:uupaa/dotfiles.git
ln -s ~/dotfiles/.zshrc .zshrc
ln -s ~/dotfiles/.vimrc .vimrc
ln -s ~/dotfiles/.vimtemplate .vimtemplate
ln -s ~/dotfiles/.gvimrc .gvimrc
rm .gitconfig # ファイルが存在しない場合は不要
ln -s ~/dotfiles/.gitconfig .gitconfig
mkdir -p ~/backup/vim
```

# Chrome Bookmark and Extensions

Chrome に ログインしていると自動的にブックマークと拡張機能が引き継がれる。以下がヘビーユースしている拡張機能

- [Allow-Control-Allow-Origin](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi)
    - ブラウザのCORS制限を突破する拡張機能。無理な場合もあるので https://github.com/uupaa/WebApp2/wiki/CORS を参照し、コマンドラインからChromeをサイバーノーガードで起動する方法がおすすめ
- [Google 翻訳](https://chrome.google.com/webstore/detail/google-translate/aapbdbdomjkkjkaonfhkkikfgjllcleb)
- [JSONView](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc)
    - 人間が読めない状態の JSON を pretty print してくれる拡張機能。 JSON Parse Error が発生する場合は、エラーの場所を指摘してくれる
- [The QR Code Extension](https://chrome.google.com/webstore/detail/the-qr-code-extension/oijdcdmnjjgnnhgljmhkjlablaejfeeb)
    - 表示中のページのURLをスマホのQRリーダーで取り込み、スマホで見る
- [Wiki Search for GitHub](https://chrome.google.com/webstore/detail/wiki-search-for-github/gdifdhnjmjaidbajhapmbcbnoocoeooc)
    - GitHub の wiki ページに検索機能を付与する拡張機能。有能

# Vim

```sh
$ cd ~
$ git clone git@github.com:uupaa/dotfiles.git    # 失敗する場合は、SSH Key を GitHub に登録するところからやり直し
```

バックアップディレクトリと各種 alias を作成

```sh
$ mkdir ~/backup             # バックアップディレクトリ
$ mkdir ~/backup/vim         # vim バックアップディレクトリ

$ ln -s ~/dotfiles/.gvimrc .gvimrc
$ ln -s ~/dotfiles/.vimrc .vimrc
$ ln -s ~/dotfiles/.zshrc .zshrc
$ ln -s ~/dotfiles/.vimtemplate .vimtemplate
```

Vundle をインストール

```sh
$ cd ~
$ mkdir .vim
$ git clone http://github.com/gmarik/vundle.git ~/.vim/vundle/vundle.git
```

MacVim を再起動し MacVim 上で、 `:BundleInstall` を実行

grep 機能を nerdtree に追加するには、http://yp.xenophy.com/?p=78 を参考に https://gist.githubusercontent.com/masaakif/414375/raw/71cf6a760578c2d484a835a6195facd7fb1368c6/grep_menuitem.vim を ~/.vim/bundle/nerdtree/nerdtree_plugin/grep_menuitem.vim にコピーし、MacVim を再起動すると grep が可能に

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


# npmrc

`npm publish` すると authorize が必要と言われる場合は、`npm adduser` で uupaa, いつもの+npm, uupaa.js@gmail.com と入力する

一度 npm adduser を行うと `~/.npmrc` に認証情報が記録されているので、それをまるごとコピーしてきても良い。

```
//registry.npmjs.org/:_password=...
//registry.npmjs.org/:username=uupaa
//registry.npmjs.org/:email=uupaa.js@gmail.com
//registry.npmjs.org/:always-auth=false
```

# KeyChain

`ssh-add -K` で id_rsa の パスフレーズを KeyChain に登録しておくと、毎回入力する手間を省くことができる。

```
ssh-add -K                                                                                                                           > Enter passphrase for ~/.ssh/id_rsa:
> Identity added: ...
```

# Git

`$ git clone` とタイプすると、Xcode command-line tools のインストールになる。入ってなかったらインストール

以下のコマンドで、`~/.gitconfig` を削除し、~/dotfiles/.gitconfig のエリアスに置き換える

```sh
cd ~
rm .gitconfig
ln -s dotfiles/.gitconfig .gitconfig
```

# 辞書

Google IME の辞書に以下の文字列を一度テキストファイル(` ./a.txt`)に保存してからインポートする

```
ぬぬ	(υ・﹏・)υ	名詞	
ぬぬ	(ε・◇・)з	名詞	
ぬぬ	(ε＞﹏＜)з	名詞	
ぬぬ	ヾ(๑╹◡╹)ﾉ"	名詞	
ぬぬ	(ε・﹏・)з	名詞	
ぬぬ	(ε・◇・)ゞ	名詞	
ぬぬ	(っ>﹏<)っ	名詞	
ぬぬ	∩(＞◡＜*)∩	名詞	
ぬぬ	ヽ(・◇・)ゝぱ	名詞	
ぬぬ	(　´・◇) (´・﹏・) ね～ (・﹏・｀) (◇・｀ )	名詞	
ぬぬ	(ε・ー・)з	名詞	
ぬぬ	(ε>﹏<)з	名詞	
ぬぬ	(　´・ω) (´・ω・) (・ω・｀) (ω・｀ )	名詞	
ぬぬ	(　´・◇) (´・﹏・) (・﹏・｀) (◇・｀ )	名詞	
ぬぬ	ヽ(・ω・)ゝ ぱ	名詞	
ぬぬ	ヽ(・◇・)ゝ ぱ	名詞	
ぬぬ	ι(´Д｀υ)ｱﾂｨｰ	名詞	
ぬぬ	(υ>﹏<)υ	名詞	
ぬぬ	(εŏ﹏ŏ)з	名詞	
ぬぬ	(ミ・◇・ミ)	名詞	
ぬぬ	(з・◇・ε)	名詞	
ぬぬ	0(:3 _ )=~	名詞	
ぬぬ	(ε・◇・)っ	名詞	
ぬぬ	ヾ(:3ﾉｼヾ)ﾉｼ 	名詞	
ぬぬ	(つ◇⊂)	名詞	
きりとり	---✂-------------------✂---	名詞	
ぬぬ	(ε・ ワ ・)з	名詞	
ぬぬ	(ε・◇・)з o O (	名詞	
ぬぬ	つりばり… (ε・ ヮ ・)з ﷼	名詞	
ぬぬ	(ა✘﹏✘)ა	名詞	
ぬぬ	_(」੭ुU•ㅅ•)੭ु⁾⁾	名詞	
ぬぬ	(     ε ◕ ᴥ ◕ )з o O ( ねぇ知ってる?	名詞	
ぬぬ	(ε⊝﹏⊝)з o O ( Zzz	名詞	
ぬぬ	(ε◉◇◉)з o O ( !!	名詞	
ぬぬ	(ε ⬭ ◇ ⬭ )з	名詞	
ぬぬ	(ε・ဓ・)з	名詞	
ぬぬ	(੭ु• ◇ •)੭ु⁾⁾ 	名詞	
ぬぬ	࿓[ ❚ ‿‿ ❚ ]	名詞	
ぬぬ	࿓[＞▲＜]	名詞	
ぬぬ	(  ❚  ᴥ  ❚  )	名詞	
ぬぬ	﷼	名詞	
ぬぬ	  Ⓞ Ⓞ[ ❚ ‿‿ ❚ ]	名詞	
ぬぬ	( Ⓞ෴Ⓞ )	名詞	
```
