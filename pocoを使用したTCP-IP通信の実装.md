## 注意点
windows.hを同じプログラムで使用する際は必ずpocoのインクルードの後に行うこと。     
先にwindows.hをインクルードするとpoco内で使用されているwinsock.hを二重でインクルードしてしまいます。     
これで、意味不明な二重定義が大量発生してしまうので要注意。     

参考URL : http://kouma.hatenablog.com/entry/2012/08/15/232143