C++ではintからstringへ変換するためにはto_string()が使える。   
しかし、root内ではto_stringは実装されていない。   
そこで、使用するのがTString::Itoa(int ~)   
(https://root.cern.ch/doc/v608/classTString.html#aca34eaf9b15e536e98843ea2892e794d　を参照)   
これでroot内でも数値型からstring型へ変換可能となる。   
   
ちなみにstringから数値型へ変換したい場合は   
Atoi(),Atof(),Atoll()を使用すれば解決。   
(https://root.cern.ch/doc/v608/classTString.html　を参照)    
    
例)     

`string hoge ==  TString::Itoa(i , 10);//第一引数：数値、第二引数：何進数か`   
`TString hoge1 = "123";`   
`double  value = hoge1.Atoll();//これで"123"からdoubleへ変換完了`　　