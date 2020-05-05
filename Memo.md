
## 構文解析
### 構文解析におけるゴール
* 抽象構文木を構築する事

コンパイラの動作  
プログラム -> 構文解析 -> 抽象構文木 -> アセンブリに変換

## スタックマシン
スタックの先頭を指すレジスタ -> スタックポインタ
RSPレジスタはスタックポインタとして使うことが念頭に置かれている


## デバッグ方法
### Vimを使う場合
```
:Termdebug 9cc
(gdb) run 'int main(){12 + 34 - 5 ;}'
```

いちいちrun...と打つのが大変なので、.vimrcに以下書いておくと簡単

```
command! -nargs=0 Debug9cc call <SID>Debug9cc()
function! s:Debug9cc()
    execute ":TermdebugCommand 9cc 'int main(){int x; x = 1; return x;}'"
endfunction
```

## Compiler Explolerの設定

[Compiler Exploler](https://godbolt.org/)の設定

- Output... の[Intel asm syntax]をONにする -> Compiler Bookと同じ記法になる


