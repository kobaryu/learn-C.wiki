ROOT講習会までに最低限やっておくべきことのリスト、やり方をここに示す。

# やることリスト
windowsの人    
・[Virtual Boxのインストール](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#virtual-box%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)    
・[Ubuntuの仮想OSをダウンロード及びVirtual Boxの設定](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#ubuntu%E3%81%AE%E4%BB%AE%E6%83%B3os%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E5%8F%8A%E3%81%B3virtual-box%E3%81%AE%E8%A8%AD%E5%AE%9A)    
・[Virtual BoxでUbuntuを起動し必要な設定を行う。](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#virtual-box%E3%81%A7ubuntu%E3%82%92%E8%B5%B7%E5%8B%95%E3%81%97%E5%BF%85%E8%A6%81%E3%81%AA%E8%A8%AD%E5%AE%9A%E3%82%92%E8%A1%8C%E3%81%86)    
    
以下はwindows,linux共通    
・[git,cmake,g++のインストール](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#gitcmakeg%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)     
・[ROOTのインストール](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#root%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)    
・[日本語対応のTexをインストール](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%AF%BE%E5%BF%9C%E3%81%AEtex%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)     
(・[簡単なターミナルコマンドの練習](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#%E7%B0%A1%E5%8D%98%E3%81%AA%E3%82%BF%E3%83%BC%E3%83%9F%E3%83%8A%E3%83%AB%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E7%B7%B4%E7%BF%92))    
(・[簡単なROOTの機能のお試し](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#%E7%B0%A1%E5%8D%98%E3%81%AAroot%E3%81%AE%E6%A9%9F%E8%83%BD%E3%81%AE%E3%81%8A%E8%A9%A6%E3%81%97))    
・[自分のgithubのアカウントを作成する.](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#github%E3%81%AE%E7%99%BB%E9%8C%B2)     
     
・[テキストエディタをインストール](https://github.com/kobaryu/learn-C/wiki/root%E8%AC%9B%E7%BF%92%E4%BC%9A%E3%81%BE%E3%81%A7%E3%81%AE%E6%BA%96%E5%82%99#%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A8%E3%83%87%E3%82%A3%E3%82%BFemacs%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)     
    
        
# 手順    
## Virtual Boxのインストール    
https://www.virtualbox.org/wiki/Downloads    
から自分のパソコンにあったver.のソフトをダウンロード(英語は頑張って読んで！)    
ダウンロードしたしたものを展開し、インストールする。    
    
## Ubuntuの仮想OSをダウンロード及びVirtual Boxの設定    
https://www.ubuntulinux.jp/download/ja-remix-vhd    
へ行き、かそうハードディスクイメージというやつをダウンロード    
あとは、上記のホームページに書いてある手順通りにVirtual BoxへUbuntuを登録する。    
    
## Virtual BoxでUbuntuを起動し必要な設定を行う。      
Ubuntuを起動すると諸々の設定を行うことになるので指示に従い設定を行う。     
この際に設定するpasswordは忘れないこと(忘れると積む)       
     
この後、デスクトップ上のアイコンをクリックor (Ctrl+Alt+T)でターミナルを起動する。     
そして、     
`sudo apt-get update && sudo apt-get -y upgrade && sudo apt-get -y dist-upgrade && sudo apt-get -y autoremove && sudo apt-get -y autoclean`     
を入力(orコピぺ)してUbuntuのアップデートを行う。    
参考: https://do-you-linux.com/blog/2013/11/19/post-838/     
     
もしも仮想OS上でインターネットに接続できなければ、     
http://vboxmania.net/content/%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A8%AD%E5%AE%9A      
を参考にしてvirtual Box上で接続設定を行う。     
      
講習会では標準のディレクトリの名前が英語表記の前提で進められるので表記を英語に変更する。     
ターミナル上で     
`LANG=C xdg-user-dirs-gtk-update`     
と打ち込み、エンターを押す。あとは指示に従って進めれば英語表記に変わる.(ex ダウンロード -> Download)     
参考: http://www.widesnow.com/entry/2016/03/30/232810     
     
      
## git,Cmake,g++のインストール     
### g++、curlのインストール     
`sudo apt-get install g++`     
`sudo apt-get install curl`     
とそれぞれ打ち込んでインストール。パスワード聞かれるので入れる。    
g++はちなみに他の開発用ソフトウェアと一括で
`sudo apt-get install build-essential`     
を使用しても入れることが可能
(ちなみに以下の作業でソフトがないと言われたら大抵`sudo apt-get install "ソフト名" `で大体は入ります。)     
     
### Cmakeのインストール(先にg++入れないと入らない)
https://cmake.org/download/へ移動し、最新版のcmakeファイルをインストール     
(cmake-3.11.1.tar.gzというファイル)     
もしくは      
`wget https://cmake.org/files/v3.11/cmake-3.11.1.tar.gz`
をターミナル上で実行         
その後、ファイルをダウンロードしたディレクトリへ移動し,    
`tar xvf cmake-3.6.2.tar.gz`     
`./bootstrap && make && sudo make install`     
を順次実行する。     
これが終わったら、ROOTをインストールする際に求められるので    
`sudo apt-get install libxpm-dev`     
`sudo apt-get install libxft-dev`     
`sudo apt-get install libxext-dev`     
を実行実行し必要なライブラリを先にインストールしておく。    
参考URL: https://qiita.com/koara-local/items/9d01c6bb9dd93563b7c6     
     
### gitのインストール     
ターミナルを開き、
`sudo apt-get install git`     
をそれぞれ入力してエンターキーを押す。     
その後それぞれに対してパスワードを聞かれるので入れてから、    
質問されるのでYを入力する。     
      
インストールが終わったら     
`git clone https://github.com/akira-okumura/RHEA.git`
を実行して正常に動くか確認してください。      
     
## ROOTのインストール(cmake,makeが使えないと入れれない.)    
詳細は以下のHPの奥村さんのページのPDFファイルから読んでください.     
`cd ˜`     
`curl -O https://root.cern.ch/download/root_v6.12.06.source.tar.gz`    
を打ち込み最新版のrootのソースをダウンロード    
`cd /usr/local`     
`sudo tar zxvf ˜/root_v6.12.06.source.tar.gz`          
`sudo mkdir root-6.12.06/cmake_build`     
`cd root-6.12.06/cmake_build`     
`sudo cmake ..`     
`sudo make -j 4`               
を順番に実行する。     
     
(どうしてもうまくいかない場合はバイナリーver.をインストールしてください.)     
やり方     
`$ cd ˜`    
`$ curl -O https://root.cern.ch/download/root_v6.08.06.macosx64-10.12-clang80.tar.gz`    
`$ cd /usr/local`    
`$ sudo tar zxvf ˜/root_v6.08.06.macosx64-10.12-clang80.tar.gz`     
そうすると、/usr/local/root/　内に諸々のファイルが展開されています。     
          
インストールが終わったら,    
./bashrc を開き      
`cd /usr/local/root-6.12.06/cmake_build`     
(バイナリーverのときは`cd /usr/local/root/`)     
`source bin/thisroot.sh`     
`cd - > /dev/null`     
の3行を中身に追加する。    
書き直したら、ターミナルを再起動or 
`source ˜/.bashrc`     
を実行してください。その後は、     
`echo $ROOTSYS`    
`echo $PATH`    
`echo $PYTHONPATH`         
`root`     
をそれぞれ実行し、正常に動くことを確かめてください。     
各コマンドの意味は各自参考文献を読むなりググるなりして調べておいてください。     
      
参考文献:https://github.com/akira-okumura/RHEA/releases のRHEA_v1.4.pdf     
     
     
## 日本語対応のTexをインストール     
`apt-get install texlive-lang-cjk`     
`apt-get install texlive-science`     
`apt-get install texlive-math-extra`      
`apt-get install xdvik-ja`      
をターミナル上で実行する。     
終わったら     
`cd RHEA`     
`make`     
を実行しちゃんと動くかを確かめる。      
     
参考 : http://wright.mydns.jp/?p=273     

## 簡単なターミナルコマンドの練習    
[ここ](https://github.com/kobaryu/learn-C/wiki/linux%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)に書いてあるコマンドを    
一通り何ができるかを読んで実際に自分で遊んでみる.     
      
## 簡単なROOTの機能のお試し    
参考の第1,2章辺りを読んで色々試してみる。     
余裕があればインターネットで探して簡単なグラフとか描いてみるとよい。     
参考: https://github.com/akira-okumura/RHEA/releases/tag/v1.5
## 自分のgithubのアカウントを作成する      
https://github.com/　へ行き、自分のアカウントを指示に従って登録する。     
(ROOT講習会の質問はgithubを使うので必須)     
     
## テキストエディタをインストール     
標準ではvi,geditがインストールされている。     
使いづらかったらemacsをインストールするのもあり。     
少なくとも講習会までにいずれかのエディタの使い方を調べ     
簡単に使用できるようにしておくこと(講習会からおいてかれます。)     
     
emacsのインストール方法
ターミナル上で     
`sudo apt-get install emacs24 emacs24-el`     
を実行     
インストール終わったら、`emacs`と打って正常に起動するか確かめる。    
     
参考URL: http://www.aise.ics.saitama-u.ac.jp/~gotoh/WritingEnvironmentOnUbuntu1404ja.html     
(Emacsコマンドまとめ) https://qiita.com/katsuta/items/7d492889820008d55e3b      
(gedit設定方法)http://zorinos.seesaa.net/article/439044215.html