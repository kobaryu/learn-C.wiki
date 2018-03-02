# bash on windows   
## 概要   
Windowsのアップデートでwindows上でlinuxが使用できるようになったのでその設定の仕方及び使い方の自分向け備忘録をここにまとめておく。    
## 設定方法   
### bash on windowsを自分のパソコンで使用できるようにするための方法  

* linux昨日の有効化 
1. スタートボタンを右クリック & アプリと機能を選択
2. 右上の関連設定からプログラムと機能を選択。
3. 一番左の列からの機能の有効化または無効化を選択
4. Windows Subsystem for Linuxを探してチェックボックスに☑
5. 必要な機能のインストールが始まるので、インストールが終わるまで待って再起動

* 開発者モードへの変更
1. スタートメニューから設定　→　更新とセキュリティに進む。
2. 一番左の列から開発者向けのタブを選択する。
3. 開発者モードを選択する。（警告が出てくるがOKで先に進む)

* bash on windowsのインストール
1. windowsのアプリストアを開く
2. 検索ボックスに「Ubuntu」と打ち込んで検索
3. 検索して出てきたUbuntu(オレンジ色のアイコン)を選択してインストール
4. インストールが終わったら、インストールされたアプリケーションを起動
5. 起動するとユーザーIDとパスワードを決めるように指示されるので指示に従って打ち込む    
  (bash on windows内でのIDとパスワード、windowsのものと違ってもOK)

参考 : https://qiita.com/Aruneko/items/c79810b0b015bebf30bb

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

## bash on windowsの使い方    

### windows上のディレクトリをbash on windowsで表示
コマンドライン上で   
`cd /mnt/ドライブ名/…`   
と打てばwindows上のフォルダーを見ることが可能   

### windous上でのbash on windowsの保存場所     

参考:https://www.kaitoy.xyz/2016/11/19/bow-do-not-change-linux-files-from-windows/    

## bash on windowsでのrootの使い方   
基本的にはlinuxでやるようにgitでソースを引っ張ってきてビルドすればよい   
しかし、makeの途中(52%の時点)でエラーが出てうまくいかなかったので   
今回はrootのホームページからroot version 6.10.08のUbuntu16用コンパイル済みのファイルをダウンロードして対応   

パスを通すには.bashrcへどこでもいいので   
`cd ~/rootのフォルダをインストールした場所/root   `   
`source bin/thisroot.sh   `   
`cd - > /dev/null`   
を入力しておく。   
    
グラフを表示させるためにはgui表示させるための準備必要([ここ](https://github.com/kobaryu/learn-C/wiki/Bash-on-windows#bash-on-windows%E4%B8%8A%E3%81%A7%E3%81%AEgui%E3%81%AE%E8%A1%A8%E7%A4%BA%E3%82%92%E3%81%95%E3%81%9B%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E6%BA%96%E5%82%99)を参照)    
