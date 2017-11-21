# bash on windows
## 概要
Windowsのアップデートでwindows上でlinuxが使用できるようになったのでその設定の仕方及び使い方の自分向け備忘録をここにまとめておく。    
## 設定方法
### bash on windowsを自分のパソコンで使用できるようにするための方法   


### bash on windows上でのGUIの表示をさせるための準備    
GUIを表示させるためにはXサーバーをWindowsでインストールする必要がある。   
以下インストール方法   
1. まずはインストールに必要なソフトをダウンロード   
   x64verはこちら　　https://sourceforge.net/projects/vcxsrv/   
   x32verはこちら　　https://sourceforge.net/projects/vcxsrv/files/vcxsrv/    

2. ダウンロードしたインストーラを起動して指示に従ってインストール   
3. インストール後にデスクトップに出るVcXsrvのアイコンをクリックして起動する。
   (起動するとタスクバーにXsrvのアイコンが表示される。)

ここまですると bash on windows 上で起動されたGUIを画面上に表示することが可能となる。
参考:http://vogel.at.webry.info/201612/article_3.html    

## ubuntuの保存ディレクトリ   

参考:https://www.kaitoy.xyz/2016/11/19/bow-do-not-change-linux-files-from-windows/   

## bash on windowsの使い方    

### windows上のディレクトリをbash in windowsで表示
    
   
### windous上でのbash on windowsの保存場所     

参考:https://www.kaitoy.xyz/2016/11/19/bow-do-not-change-linux-files-from-windows/    

## bash on windowsでのrootの使い方   
基本的にはlinuxでやるようにgitでソースを引っ張ってきてビルドすればよい   
しかし、makeの途中(52%の時点)でエラーが出てうまくいかなかったので   
今回はrootのホームページからUbuntu16用コンパイル済みのファイルをダウンロードして対応   

パスを通すには.bashrcへ   
`cd ~/local/root   `
`source bin/thisroot.sh   `
`cd - > /dev/null`   
を入力しておく。   
    
グラフを表示させるためにはgui表示させるための準備必要(ここを参照)    
