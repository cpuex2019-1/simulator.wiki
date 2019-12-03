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
| DIV10 rd, rs | div $3, $1|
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



# version 
## 1.0
* 2ndの仕様に対応
* 統計機能の増強

## 0.2
* ITOF, SIN, COS, ATAN, FABS, FLOOR, FTOI 命令に対応

## 0.1
* div10命令に対応