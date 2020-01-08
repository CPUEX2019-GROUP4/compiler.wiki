## 命令形式

<table class="wikitable">
<tbody><tr>
<th>タイプ</th>
<th colspan="6">-31- &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; フォーマット (ビット数) &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; &#160; -0-
</th></tr>
<tr align="center">
<td><b>R</b></td>
<td>オペコード (6)</td>
<td>rd (5)</td>
<td>ra (5)</td>
<td>rb (5)</td>
<td>シフト量 (5)</td>
<td>機能 (6)
</td></tr>
<tr align="center">
<td><b>I</b></td>
<td>オペコード (6)</td>
<td>rd (5)</td>
<td>ra (5)</td>
<td colspan="3">即値 (16)
</td></tr>
<tr align="center">
<td><b>J</b></td>
<td>オペコード (6)</td>
<td colspan="5">アドレス (26)
</td></tr></tbody></table>

## レジスタ

| name | use |
| :--: | :-- |
| $r0  | ずっと 0 |
| $r1  | 関数の返り値 |
| $r2 ~ $r25 | 一時レジスタ |
| $r26 | カウンタレジスタ |
| $r27 | 条件分岐レジスタ |
| $r28 | コンディションレジスタ |
| $r29 | スタックポインタ |
| $r30 | ヒープポインタ |
| $r31 | リンクレジスタ   |
| PC | プログラムカウンタ |


## 命令セット


|命令|形式|意味|詳細|
|:--|:--:|:--|:--|
|nop||nothing|sll $r0,$r,0 で代用可能|
|add $d,$a,$b|R|$d = $a + $b|加算|
|sub $d,$a,$b|R|$d = $a - $b|減算|
|div2 $d,$a|R|$d = $a / 2|2で整数算術除算. 切り捨て.$b は使わない. 0で埋める.|
|div10 $d,$a|R|$d = $a / 10|10で整数算術除算. 切り捨て.$b は使わない.|
|addi $d,$a,C|I|$d = $a + C (signed)|定数加算|
|lw $d,$a,C|I|$d = Memory[$a + C]|load|
|sw $d,$a,C|I|Memory[$a + C] = $d|store|
|lui $d,C|I|$d = C << 16|シフトは論理シフト. load upper immidiate (上位 16 bit をレジスタに格納) 下 16 bit は 0|
|or $d,$a,$b|R|$d = $a \| $b|bit OR|
|ori $d,$a,C|I|$d = $a \| C|定数 bit OR|
|slt $d,$a,$b|R|$d = ($a < $b)|signed 比較|
|seq $d,$a,$b|R|$d = ($a == $b)|signed 比較. 2ndで追加.|
|slti $d,$a,C|I|$d = ($a < C)|signed 定数比較|
|sllv $d,$a,$b|R|$d = $a << $b|論理shift|
|sll $d,$a,C|R|$d = $a << C|定数論理shift. C は シフト量の値. |
|beq $d,$a,C|I|if ($d == $a) go to PC+4+4\*C|条件分岐 (bit =)|
|bne $d,$a,C|I|if ($d != $a) go to PC+4+4\*C|条件分岐 (bit \neq)|
|blt $d,$a,C|I|if ($d < $a) go to PC+4+4\*C|2ndで追加||
|j C|J|PC = PC+4[31:28] . C\*4|指定されたアドレスに無条件ジャンプ. PC = {PC + 4 の上位 4 bit, 0 が 28 bit} + C * 4. C は signed.|
|jr $d|R|goto address $d|指定したレジスタが示すアドレスに無条件ジャンプ|
|jal C|J|$31 = PC + 4; PC = PC+4[31:28] . C\*4|リンクレジスタ($31)にリターンアドレスを格納してジャンプする. プロシージャからの復帰は jr で行う. PC の処理は j と同じ.|
|jalr $d|R|$31 = PC + 4; goto address $d|リンクレジスタ($31)にリターンアドレスを格納して指定したレジスタが示すアドレスに無条件ジャンプ|
|lwab $d,$a,$b| R | $d = Memory[$a+$b]| 2ndで追加。|
|swab $d,$a,$b| R | Memory[$a+$b] = $d| 2ndで追加。|

プリアセンブリ
mv $d $a => or $d $r0 $a
subi => C を -1 倍しておく

## 命令語

#### R 形式
opecode は 000000.
nop は 全部 0.
sll と同じだが気にしなくていい.

|命令|機能|
|:--|:--:|
|nop |000000|
|add |100000|
|sub |100010|
|div2|001100|
|div10|011100|
|or  |100101|
|slt |101010|
|sllv|000100|
|seq |101011|
|sll |000000|
|jr  |001000|
|jalr|001111|
|lwab|110011|
|swab|111011|

#### I 形式

|命令|opecode|
|:--|:--:|
|addi|001000|
|lw  |100011|
|sw  |101011|
|lui |001111|
|ori |001101|
|slti|001010|
|beq |000100|
|bne |000101|
|blt |000110|

#### J 形式

|命令|opecode|
|:--|:--:|
|j   |000010|
|jal |000011|

## 浮動小数点

32 レジスタ. ( %f0, %f2, ..., %f31 ).
浮動小数点条件レジスタ(1 bit)が必要.
**全て単精度.**

|命令|形式|意味|詳細|
|:--|:--:|:--|:--|
|fabs $fd,$fa|I|$fd = abs($fa)|2ndで追加.|
|feq $fa,$fb|R|cond = ($fa == $fb)|2ndで追加.|
|ftoi $rd,$fa|I|$rd = int of $fa|float を int へ変換. 即値 は 0.|
|itof $fd,$ra|I|$fd = float of $ra|int を float へ変換. 即値 は 0.|
|fneg $fd,$fa|R|$fd = - $fa|- 1 倍(最悪なくても$d = (%fd - %fd) - $fa) で実現. それか 0 で初期化する命令を作って $fa を引くか.|
|fadd $fd,$fa,$fb|R|$fd = $fa + $fb|単精度加算|
|fsub $fd,$fa,$fb|R|$fd = $fa - $fb|減算|
|fmul $fd,$fa,$fb|R|$fd = $fa * $fb|乗算|
|fdiv $fd,$fa,$fb|R|$fd = $fa / $fb|除算|
|flw $fd,$a,CONST|I|$fd = Memory[$a + CONST]|load|
|fsw $fd,$a,CONST|I|Memory[$a + CONST] = $fd|store|
|fclt $fa,$fb|R|if ($fa < $fb) cond=1; else cond=0|浮動小数点数 2 つを大小比較し, $aの方が小さければFPUのステータスレジスタの条件ビットを1に, そうでなければ0にセットする.($d は 0埋め.)|
|fcz $fa|R|if ($fa = 0.0) cond=1; else cond=0|浮動小数点数 fa と 0.0 を equal 判定し, 等しければFPUのステータスレジスタの条件ビットを1に, そうでなければ0にセットする.($d, $b は 0埋め.)|
|bc1t 100|i| if (cond == 1) go to PC+4+100|浮動小数点条件ビットが1ならPC相対（即値）で分岐|
|bc1f 100|i| if (cond == 0) go to PC+4+100|浮動小数点条件ビットが0ならPC相対（即値）で分岐|
|flui $fd,C|I|$fd = C << 16|シフトは論理シフト. load upper immidiate (上位 16 bit をレジスタに格納) 下 16 bit は 0|
|fori $fd,$fa,C|I|$fd = $fa \| C|定数 bit OR.|
|fmv $fd,$fa|R|$fd = $fa|move|
|sqrt_init $fd,$fa|R|$fd = sqrt_init $fa|sqrt を求める初期値を返す.|
|finv_init $fd,$fa|R|$fd = finv_init $fa|sqrt を求める初期値を返す.|
|flwab $fd,$ra,$rb|R|$fd = M[$ra+$rb]|2nd で追加.|
|fswab $fd,$ra,$rb|R|M[$ra+$rb] = $fd|2nd で追加.|

```flui f0 aaa```
```fori f0 f0 bbb```
で, f0 に aaabbb
が格納される.(この使い方しかしない予定)
flui のみの場合はある.

#### R

opecode は 010001.

|命令|機能|
|:--|:--:|
|fneg|010000|
|fadd|000000|
|fsub|000001|
|fmul|000010|
|fdiv|000011|
|fclt|100000|
|fcz|101000|
|feq|101001|
|fmv|000110|
|sqrt_init|110000|
|fdiv_init|111000|
|flwab|110011|
|fswab|111011|

#### I

|命令|opecode|
|:--|:--:|
|fabs|011110|
|ftoi|011100|
|itof|011101|
|flw|110000|
|fsw|111000|
|bc1t|010011|
|bc1f|010101|
|flui |111100|
|fori |111101|


## 入出力命令

in 命令では inputfile(人為的に指定されたもの)から 32 bit ずつ順々に取ってくる.
inputfile にはあらかじめ(人為的に)バイナリに変換された32bit整数が格納されている.
コアの実装ではプログラムカウンタ 0 の前に, inputfile の内容をデータメモリの下の方(アドレスは実行前に決める)に
移植しておき, in 命令ごとにレジスタにコピーする.
シミュレータの実装では普通にファイルディスクリプタを使って fread してくれれば良いはず.

|命令|形式|意味|詳細|
|:--|:--:|:--|:--|
|out $d,C|I|out ($d + C)[7:0]|$d レジスタに格納された値と即値 C の和の下 8 桁を出力.($a は不使用)|
|inint $rd|R|input 32 bit|input buffer(ファイル)から次の 32bit を rd に格納|
|inflt $fd|R|input 32 bit|input buffer(ファイル)から次の 32bit を fd に格納|

|命令|opecode|
|:--|:--|
|out|111111|
|inint|011000|
|inflt|011001|
