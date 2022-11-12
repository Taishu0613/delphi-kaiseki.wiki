Welcome to the delphi-kaiseki wiki!
# コード分析の仕組み  
## 配列  
CodeInfoArray[] =ファイル内の文字列を改行で区切った配列(CodeInfoがファイルの行数分格納されている)  

## オブジェクト
 CodeInfo = 一行の情報のオブジェクト  
### オブジェクト内容 
* CodeInfo.Line　    =登場行  
* CodeInfo.String    =文字列  
* CodeInfo.Mode 　　 =説明文かコンテンツどちらに属すか  
* CodeInfo.BlockNo 　=説明文とコンテンツで1セットにと考えて何番目のブロックか
## その他の配列  
Explain[] =　CodeInfoを説明文だけ集めて格納しなおしたもの（ブロックの個数だけの配列の長さ）  
Content[] =　CodeInfoをコンテンツだけ集めて格納しなおしたもの（ブロックの個数だけの配列の長さ）