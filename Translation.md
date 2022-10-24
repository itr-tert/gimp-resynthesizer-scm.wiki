2022-10-xx
# Implementation memo
`python`と違って`script-fu`は`gettext`の`textdomain`を使えない。  
動的な文字列に対して`gettext`を呼ぶことも出来ない。

`script-fu`の`_"text to be translated"`という表現。  
この`_`(underscore)はマクロでも関数でもない、`symbol`の`_`とも異なる。  
`_`は文字列定数プレフィックスの一種である。  
翻訳済み文字列定数がそこにあるかのように解釈される。  
だから動的文字列の翻訳には使えない。

NG: `(let ((a "be translated")) (_ a))`

`_""`が参照する翻訳辞書ファイルは、`gimp`本体が用意したものだけである。

`gimp/plug-ins/script-fu/tinyscheme/scheme.c`の`case TOK_USCORE:`の行あたりの通り、`script-fu`内部の`gettext`を呼び出している。  

`gettext.textdomain`, `gettext.bindtextdomain`なども`script-fu`からは扱えない。

### gettext用の gimp plugin を書く
`python`版から`script-fu`版に書き換えるのに、これらの制限を回避する必要があった。  
文字列を渡して翻訳済み文字列を返すだけのGIMPプラグインを追加することで解決。

例:  
_# on shell_  
$ **`LANGUAGE=ja_JA gimp`**  
_; on script-fu console_  
\> **`(plug-in-resynthesizer-gettext "_Heal Selection(scm)...")`**  
result: `("選択範囲を修復(scm)...")`
