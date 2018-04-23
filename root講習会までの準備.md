ROOT講習会までに最低限やっておくべきことのリスト、やり方をここに示す。

# やることリスト
windowsの人    
・Virtual Boxのインストール    
・Ubuntuの仮想OSをダウンロード及びVirtual Boxの設定    
・Virtual BoxでUbuntuを起動し必要な設定を行う。    
    
以下はwindows,linux共通    
・git,cmake,g++のインストール     
・ROOTのインストール    
・日本語対応のTexをインストール
(・簡単なターミナルコマンドの練習)    
(・簡単なROOTの機能のお試し)    
・自分のgitのアカウントを作成する.     
     
    
        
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
     
## git,Cmake,g++のインストール     
### g++、curlのインストール     
`sudo apt-get install g++`     
`sudo apt-get install curl`     
とそれぞれ打ち込んでインストール。パスワード聞かれるので入れる。    

### Cmakeのインストール(先にg++入れないと入らない)
https://cmake.org/download/へ移動し、最新版のcmakeファイルをインストール     
(cmake-3.11.1.tar.gzというファイル)     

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
     
## ROOTのインストール    
詳細は以下のHPの奥村さんのページのPDFファイルから読んでください.     
`cd ˜`     
`curl -O https://root.cern.ch/download/root_v6.12.06.source.tar.gz`    
を打ち込み最新版のrootのソースをダウンロード    
`cd /usr/local`     
`sudo tar zxvf ˜/root_v6.08.06.source.tar.gz`          
`sudo mkdir root-6.08.06/cmake_build`     
`cd root-6.08.06/cmake_build`     
`sudo cmake ..`     
`sudo make -j 4`               
を順番に実行する。各コマンドの意味は各自参考文献を読むなりググるなりして調べておいてください。     
参考文献:https://github.com/akira-okumura/RHEA/releasesのPDF     
     
     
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
## 簡単なターミナルコマンドの練習    
[ここ](https://github.com/kobaryu/learn-C/wiki/linux%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)に書いてあるコマンドを    
一通り何ができるかを読んで実際に自分で遊んでみる.     
      
## 簡単なROOTの機能のお試し    
余裕があればインターネットで探して簡単なグラフとか描いてみるとよい。     