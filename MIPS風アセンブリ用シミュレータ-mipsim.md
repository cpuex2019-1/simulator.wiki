# 概要
言語: c++11

アセンブリコードを逐次実行するシミュレーター

[命令セット](https://github.com/cpuex2019-1/core/wiki)

# 仕様
## アドレッシングモード
正規表現のチェック: [debuggex](https://www.debuggex.com)
### Register addressing
rd,rs,rt: `\$([0-9]|[1-2][0-9]|3[0-1])`

Example: add $3,$4,$5


### Immediate Addressing
immediate: `[+-]?[1-9][0-9]*`

Example: addi $3,$4,10


### Base-offset Addressing
offset(base): `[+-]?[0-9]+\$([0-9]|[1-2][0-9]|3[0-1])`

Example: lw $15,16($12)


### PC-relative addressing
immediate だがラベルとして文字列で表す: `([A-Za-z][\w.]*)`

Example: beq $0,$3,Label

### Register Direct Addressing
Example: jr $31

### Pseudo-direct Addressing
address だがラベルとして文字列で表す: `([A-Za-z][\w.]*)`
Example: j Label

## 記法
* レジスタ：\$([0-9]|[1-2][0-9]|3[0-1])
* 即値: [+-]?[1-9][0-9]*
* ベース相対：[+-]?[0-9]+\$([0-9]|[1-2][0-9]|3[0-1])
* コメント(#)に対応
* コードはタブ区切りでもスペース区切りでも実行可能。余分な空白が合っても良い。

## 注意
* レイトレなどの実行時間が大きくなりそうなものは、ログレベルをWARNにすること
* ゼロレジスタは現在のところ書き込み可能

## 性能
`./mipsim test/fib.s` によって計算した、fib(30)の計算速度と実行命令数
```
 >> l
select log level (warn < info < debug < trace) : warn

 >> a
time 9678.945000 [ms]
43080592 instructions

program end!

 >> r
which register? ( input 0~31 or a (all) ) : 2
register: $ 2	int:   832040	hex(16):   cb228	binary:00000000000011001011001000101000
```

# version 
## 3.0
* ブレークポイントへの対応
* log level の一部変更

## 2.0
* OUT命令以外の命令に対応
* version 1.0 からの高速化(log level を warn にすると最速)

## 1.0
* コメント(#)に対応
* コードはタブ区切りでもスペース区切りでも実行可能。余分な空白が合っても良い。
* 1行ごとに前から文字列を解析して実行するので遅いかも...