# 概要
言語: c++11

NIKUJAGAのアセンブリコードを逐次実行するシミュレーター

命令セット: [Specification of NIKUJAGA Architecture](https://github.com/cpuex2019-1/core/wiki)

アセンブラ: [assembler(ONABE)](https://github.com/cpuex2019-1/assembler)

# 仕様
## アドレッシングモード
正規表現のチェック: [debuggex](https://www.debuggex.com)
### Register addressing
rd,rs,rt: `\$(3[0-1]|[1-2][0-9]|[0-9])`

Example: `add $3,$4,$5`

### Immediate Addressing
immediate: `([+-]?)(0|[1-9][0-9]*)` or `ha(label)`(上位16bit) or `lo(label)`(下位16bit)

算術演算は符号付きで解釈するので、-2^15 ~ 2^15-1 まで

論理演算やシフト命令は符号なしで解釈するので、0 ~ 2^16-1 まで

Example: `addi $3,$4,10`


### Base-offset Addressing
offset(base): `([+-]?)(0|[1-9][0-9]*)\(\$(3[0-1]|[1-2][0-9]|[0-9])\)`

Example: `lw $15,16($12)`

### PC-relative addressing
immediate だがラベルとして文字列で表す: `([A-Za-z][\w\.]*)`

Example: `beq $0,$3,Label`

### Register Direct Addressing
Example: `jr $31`

### Pseudo-direct Addressing
address だがラベルとして文字列で表す: `([A-Za-z][\w\.]*)`

Example: `j Label`

## 命令ごとの記法例
### Arithmetric & Logic
| Instruction | ex |
|:-:|:-:|
| ADD rd, rs, rt | add $1, $1, $2 |
| ADDI rd, rs, immediate | add $1, $1, 5 |
| ADDI rd, rs, immediate | add $1, $0, ha(label)|
| SUB rd, rs, rt | sub $3, $1, $2 |
| MUL rd, rs, rt | mul $3, $1, $2 |
| DIV rd, rs, rt | div $3, $1, $2 |
| ... | ... |
| SRAI rd, rs, sb | srai $3, $1, 3 |
| SRLI rd, rs, sb | srli $3, $1, 2 |
| SRAI rd, rs, sb | srai $3, $1, 2 |
| SRA rd, rs, rt | sra $3, $1, $3 |
| SRL rd, rs, rt | srl $3, $1, $2 |
| SRA rd, rs, rt | sra $3, $1, $2 |

### Data Move
| Instruction | ex |
|:-:|:-:|
| LW rd, offset(base) | lw $15, 16($12) |
| LB rd, offset(base) | lb $15, 0($12) |
| SW rd, offset(base) | sw $15, -16($12) |
| SB rd, offset(base) | sb $15, +4($12) |
| MOV rd, rs | mov(move) $2, $5 |

### Branch
| Instruction | ex |
|:-:|:-:|
| BC offset | bc lavel |
| BEQ rs rt offset | beq $2, $5, lavel |
| BNE rs rt offset | bne $2, $5, lavel |
| J address | j lavel |
| JR rs | jr $31 |
|JAL address| jal lavel|
|JAL rd, rs | jal $2, $5|

### Other
| Instruction | ex |
|:-:|:-:|
|NOP | nop|
|OUT rs| out $3|




### 

## 注意
* レイトレなどの実行時間が大きくなりそうなものは、ログレベルをWARNにすること
* ゼロレジスタは現在のところ書き込み可能

## 性能
`./mipsim test/fib.s` によって計算した、fib(30)の計算速度と実行命令数
```
time 294.797000 [ms]
43080592 instructions
```

`./mipsim test/raytrace.s`によって計算したコンテスト画像
```
time 482052.849000 [ms]
58678520569 instructions
```

version8.0以前のfib(30)
```
time 9678.945000 [ms]
43080592 instructions
```

# version 
## 9.5
* ジャンプ回数をラベルごとに表示
* 命令ごとの実行回数を表示

## 9.4
* 指定回数実行可能に
* restartの追加

## 9.3
* コード整形
* 若干の高速化
```
time 482052.849000 [ms]
58678520569 instructions
```

## 9.2
* 約1.5倍の高速化
```
time 528076.787000 [ms]
58678520569 instructions
```

## 9.1
* メモリリークを解消

## 9.0
* 内部で機械語に変換して高速化
`./mipsim test/fib.s` によって計算した、fib(30)の計算速度と実行命令数
```
time 565.368000 [ms]
43080592 instructions
```

`./mipsim test/raytrace.s`によって計算したコンテスト画像
```
time 594469.519000 [ms]
43519205675 instructions
```

## 8.0
* プロンプトを表示せずに全実行するmipsim-allを作成
* インプットファイルがない場合も動作するように変更

## 7.3
* EOFを読み込んだときにエラーを出力
* メモリのアドレスエラーの時の出力を強化

## 7.2
* stoi の範囲外エラーを出力
* fneg に仮対応

## 7.1
* 即値の上限や下限を超えた場合にエラーを出力

## 7.0
* 浮動小数点レジスタの追加
* 浮動小数点演算のサポート
* input, output の実装

## 6.1
* オペランドが想定よりも多かったときにエラーを出力

## 6.0
* 浮動小数点演算へ対応

## 5.1
* 即値のビット演算を sign_extend から zero_extend へ修正

## 5.0
* 即値を`ha(label)`や`lo(label)`で指定可能に

## 4.2
* 命令メモリ風に出力を変更
* out命令に対応（１行ずつ`.out`に出力される）

## 4.1
* 出力の修正

## 4.0
* シフト命令の変更
* 命令の違いによるセグフォの回避とエラー出力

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