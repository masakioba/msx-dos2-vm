[English](README.md) | **日本語 (Japanese)**  
# MSX-DOS2 VM with BDS C for Web Ver 0.3

[Open MSX-DOS2 Virtual Machine](https://masakioba.github.io/msx-dos2-vm/msxdos2vm.html)

### 20年以上前にやるべきことを、今更やりました。

## [NonromMSXweb](https://github.com/masakioba/NonromMSXweb) がより良い代替になるかも知れません。

MSX互換環境の新しいプロジェクト[NonromMSXweb](https://github.com/masakioba/NonromMSXweb)には、本プロジェクトの構成要素が（マシン語モニタを除いて）取り込まれています。
NonromMSXwebにはMSX-BASIC互換インタープリタが含まれており、MSX-BIOSのサポートが強化されているほか、FM音源やPSG音源、VDP9938ベースのグラフィックスにも対応しているため、幅広いMSXプログラムを動作させることが可能です。

一方、本プロジェクト「MSX-DOS2 VM with BDS C for Web」が提供するのは最小限のMSX環境であり、MSX-C 1.2を動作させるには十分ですが、それ以上の機能は備えていません。
本プロジェクトは、特定の機種に依存しないCP/Mアプリケーションを実行するのに適しています。
MSX固有の機能を利用するアプリケーションについては、NonromMSXwebをご利用ください。

## Ver 0.1
2026年12月26日
- MSX-C 1.2 (MSX-DOS 2専用)が動作。
- SLR Systems Z80ASM (CP/M)が動作。
- Z80 / 8080 命令セットの全てチェックしてDAA命令を修正。
- シェル強化。
- viクローンのテキストエディタの強化。
- UI改良。

## 概要1
ウェブブラウザで動作するMSX-DOS 2互換環境です。  
R800/Z80の開発者向けです。(Z80のC言語やZ80アセンブラなど)
Z80マシン語モニタとC言語コンパラ(BDS C)とスクリーンエディタが標準で付属。
MSX-C Ver 1.2やMicrosoft M80に対応。
テキストベースのアプリケーションを動かすことを想定しています。
本物のMSX-DOSやMSX ROMは使用していません。  
MSX-BASICには対応しません。  
シェルやシェル内蔵コマンドやテキストエディタやマシン語モニタはZ80を経由せずに直接Javascriptで動きます。

[![Screenshot](jpeg/msxdos2vm.jpeg)](jpeg/msxdos2vm.jpeg)

## 概要2
- MSX-DOS 2を簡単にエミュレートできる環境が世界初かも知れない。
- MSX-C Ver 1.2に対応。MSX-C Ver 1.2はMSX-DOS 2専用のため今までは動かすことが難しかった。
- R800/Z880マシン語モニタ装備。
- スクリーンエディタを装備。UNIX標準エディタの vi のサブセットのクローン。
- BDS Cコンパイラを内蔵。
- Windowsとの間でテキストのクリップボードのコピー・ペーストができる。
- イメージファイル単位ではなくてファイルひとつをドラッグドロップでアップロード。
- イメージファイル単位ではなくてファイルひとつをDOWNLOADコマンドでダウントード。
- MSX-DOSの操作性そのままではない。MS-DOS、cmd.exe、Windows、UNIXなどに少し寄せた。
- ウェブラウザの中に仮想ディスクを保存します。

## 動作確認ソフト

| Software | OS | Developer / Version | Status |
|---|---|---|---|
| BDS C | CP/M | BD Software | 〇 |
| M80 / L80 | CP/M | Microsoft | 〇 |
| ZSM | CP/M | Zilog/Mostek Z80 Assembler Version 3.4 | 〇 |
| Z80ASM 1.32 | CP/M | SLR Systems | 〇 |
| MSX-C Ver 1.2 | MSX-DOS 2 | ASCII | 〇 |
| ASM | MSX-DOS 1 | MSX Self Assembler Rev 1.4 , K.Nagai | 〇 |

## R800とは
Z80上位互換の高速16ビットCPUです。  
MSX-DOS 2で使われるCPUです。  
株式会社アスキーがPC(MSXturboR)向けに開発しました。  
RISCアーキテクチャです。  

| R800搭載PC |ブランド| MSXバージョン | 発売年 |
| --- | --- | --- | --- |
| FS-A1ST | Panasonic | MSXturboR | 1990年 |
| FS-A1GT | Panasonic | MSXturboR | 1991年 |


## R800 拡張命令
`MULUB` は符号なし8ビット同士を乗算し、16ビットの結果を `HL` に格納します。  
`MULUW` は符号なし16ビット同士を乗算し、32ビットの結果を `DE:HL`（上位16ビットが `DE`、下位16ビットが `HL`）に格納します。  

| 命令 | オペコード | R800実機 | MSX-DOS2 VM |
| --- | --- | --- | --- |
| `MULUB A,B` | `ED C1` | 定義 | 対応 |
| `MULUB A,C` | `ED C9` | 定義 | 対応 |
| `MULUB A,D` | `ED D1` | 定義 | 対応 |
| `MULUB A,E` | `ED D9` | 定義 | 対応 |
| `MULUB A,H` | `ED E1` | 未定義。実機動作報告有り | 対応 |
| `MULUB A,L` | `ED E9` | 未定義。実機動作報告有り | 対応 |
| `MULUB A,A` | `ED F9` | 未定義。実機動作報告有り | 対応 |
| `MULUW HL,BC` | `ED C3` | 定義 | 対応 |
| `MULUW HL,SP` | `ED F3` | 定義 | 対応 |
| `MULUW HL,DE` | `ED D3` | 未定義。実機動作しない報告有り | 未対応。 |
| `MULUW HL,HL` | `ED E3` | 未定義。実機動作しない報告有り | 未対応。 |  
対応する形式では、`S` と `P/V` はクリアされ、`H` と `N` は保持されます。`Z` は積全体がゼロの場合にセットされます。`C` は積が `MULUB` で8ビット、`MULUW` で16ビットに収まらない場合にセットされます。  

 [R800ユーザーズマニュアルの乗算命令表](https://download.file-hunter.com/Manuals/R800%20User%20Manual.pdf#page=47)

## エミュレートするCPU
- R800 : 実装したつもり。
- Z80 : ZFrank D. Cringle作のエミュレーター向けZ80 CPU命令テストブログラム YAZE / ZEXALLL.COM のテストをオールクリア。
- 8080 : YAZE / ZEXALLL.COM のテストをオールクリア。

## CP/Mとの互換性
シェルのコマンドは互換がありません。  
テキストベースのCP/Mアプリケーションに対応しています。  
CP/Mのドライブ内分割機能のUSER(ユーザーエリア)には対応していません。  
その代替としてシェルはディレクトリ(フォルダ)に対応しています。  
CP/Mのシステムコールはディレクトリ(フォルダ)に対応していないため、カレントディレクトリの範囲で動作します。  
CP/Mは多くの機種で動作しました。  
機種固有の機能を使ったアプリケーションは動かないと思います。  
CP/Mの上で動くアセンブラ、コンパイラ、インタプリタの多くは機種固有の機能を使っていません。
MSX-DOS 2は多くのCP/Mアプリケーションを動かせます。

## MSX-DOS 1との互換性 (正式名は MSX-DOS)
シェルは似せていますがそっくり合わせている訳ではありません。
テキストベースのアプリケーションを想定しています。
MSX-DOS 1のテキストベースのアプリケーションはCP/Mのテキストベースアプリケーションとほぼ同義になります。
MSX-DOS 1はCP/Mシステムコールで互換性があります。
MSXのVRAMをアクセスするアプリケーションは動きません。
MSXのワークエリアやMSX-BIOSをアクセスするアプリケーションは高い確率で動かないと思われます。
MSX-C Ver 1.1の動作確認はしていません。

## MSX-DOS 2との互換性
シェルは似せていますがそっくり合わせている訳ではありません。
テキストベースのアプリケーションを想定しています。
ディレクトリ対応しています。
MSXのVRAMをアクセスするアプリケーションは動きません。
MSXのワークエリアやMSX-BIOSをアクセスするアプリケーションは高い確率で動かないと思います。
MSX-C Ver 1.2の動作確認をしています。

## シェル(コマンド入力プログラム)について

Javascriptで書かれています。Z80で書かれていません。  
シェルは階層ディレクトリに対応し、`cd`、`md`、`rd` などのコマンドが使えます。  
エスケープシーケンス、パイプなど、実装していない機能が多くあります。  
MSX-DOSのコマンドを忠実に再現しようとしていません。  

## 内部コマンド (Javascript製)
  (小文字可)  
```
  DIR [path|mask] [/AD], LS [...] List files (/AD: dirs only)
  COPY src [dst], CP src [dst]    Copy a file (default: current directory)
  COPY CON filename               Create text file (^Z + Enter)
  TYPE filename                   Display text file
  DUMP filename                   Hexadecimal file dump
  CR0D0A filename                 Convert lone LF to CRLF in place
  IHEX2COM filename[.HEX]         Convert Intel HEX to binary .COM  
  DEL mask, ERASE mask            Delete files  
  MD dir, MKDIR dir               Create directory  
  CD [dir], CHDIR [dir]           Change/show directory  
  RD dir, RMDIR dir               Remove empty directory  
  DOWNLOAD filename               Save file to PC  
  VI [filename]                   Open editor (:help, :set all, :se nu, :set ff=dos|unix, :w, :q!)  
  LOADBDSC                        Load BDS C from bdsc.js  
  CLS                             Clear console  
  name[.BAT] [args]               Run commands in order (%0..%9, %% for percent)  
  SET [NAME[=value]]              List, show, set or clear (SET NAME=) for this session  
  SET INCLUDE=A:\INCLUDE          Example. Use %INCLUDE% in commands and BAT files.  
  REM text                        Batch comment. Ctrl+C stops a batch.  
  ECHO text / ECHO ON|OFF         Print text / show or hide batch commands (@ hides one)  
  Up / Down arrows                Recall shell commands (last 100, this session)  
  HELP                            Show this list  
Use / or \ as path separator. Drive A: only.  
```

## UNIX vi テキストエディタ基本操作

初心者なら最初に打つキーは `i`  
内蔵のvi風エディタは、開いた直後はコマンドモード（`NORMAL`）です。

### カーソル移動

| キー | 動作 |
| --- | --- |
| `h` | 左に1文字移動します。 |
| `j` | 下に1行移動します。 |
| `k` | 上に1行移動します。 |
| `l` | 右に1文字移動します。 |

### テキスト検索

コマンドモードで `/` または `?` に続けて検索文字列を入力し、`Enter` を押します。

| キーまたはコマンド | 動作 |
| --- | --- |
| `/文字列` | カーソル位置から前方へ検索します。 |
| `?文字列` | カーソル位置から後方へ検索します。 |
| `n` | 直前のテキスト検索を同じ方向に繰り返します。 |
| `N` | 直前のテキスト検索を逆方向に繰り返します。 |

### 文字入力

| キー | 動作 |
| --- | --- |
| `i` | 入力モードに入り、カーソルの手前から入力します。 |
| `a` | 入力モードに入り、カーソルの直後から入力します。 |
| `Esc` | 入力モード（`INSERT`）を終了し、コマンドモードに戻ります。 |

### 保存と終了

入力モードにいる場合は、まず `Esc` を押します。コマンドモードで `:` から始まるコマンドを入力し、`Enter` を押します。

| コマンド | 動作 |
| --- | --- |
| `:q` | エディタを終了します。未保存の変更がある場合は終了できません。 |
| `:q!` | 未保存の変更を破棄して終了します。 |
| `:w` | 現在のファイルを保存します。エディタは開いたままです。 |
| `:wq!` | 強制的に上書き保存し、保存に成功すると終了します。 |

ファイル名を指定せずに `vi` を開いた場合は、`:w filename` で名前を付けて保存できます。

## 使用方法

Webブラウザで `msxdos2vm.html` を開きます。  
`HELP` と入力すると、使用できるコマンドの一覧が表示されます。  
**Load BDS C** ボタンを押すと、`bdsc.js` からBDS Cの開発ツールを読み込みます。  

## VMの仮想ディスクとのファイルの

プロンプト画面にファイルをドラッグ＆ドロップします。

## Limitations / 制限事項

MSXの映像・音声ハードウェア、VRAMはエミュレートしていません。  
MSXのハードウェアを直接操作するソフトウェアは動作しない場合があります。  


## BDS C

BDS CはCP/M-80とMSX-DOS向けの8080 CPU対応のC言語コンパイラです。  
日本ではライフボート社からMSX-DOS版が発売されました。  
MSX-DOS 2 や MSX-DOSでも動作するのはそれらがCP/M互換のOSだからです。  
BDS CはLeor Zolman氏によって開発され、2002年にパブリックドメインとして公開されました。  

公式サイト: https://www.bdsoft.com/resources/bdsc.html  
#### 内蔵のBDSCの読み込み
`LOADBDSC` コマンドでカレントディレクトリにBDS Cを読み込みます。

### BDS Cのコンパイル方法

`ABC.C` をコンパイルするには、次のコマンドを実行します。  
```text
A:\>cc abc.c
A:\>clink abc
```
バッチファイル bdscc.bat
```
cc %1.c
clink %1
```
バッチファイルの実行は
```
A:\>bdscc abc
```

コンパイルしたプログラムを実行するには、次のコマンドを入力します。  

```text
A:\>abc
```
### BDS C でコンパイルできる オセロゲーム
http://cpmarchives.classiccmp.org//cpm/Software/rlee/T/TINY_C/OTHELLO.C

## MSX-C Ver 1.2
BDS C の`stduio.h`と衝突しないようにしてください。  
`INCLUDE` ディレクトリにヘッダファイルを置きます。  
アセンブラ Microsoft M80 と リンカ Microsoft L80 が必要です。  
CP/M版の`M80/L80`が使えます。  
`M80/L80`は`MSX-DOS TOOLS` と `MSX-DOS 2 TOOLS`に含まれる物もありますが動作確認はしていません。  

`ABC.C` をコンパイルする場合  
バッチファイル `msxcc.bat`    
'''
SET INCLUDE=A:\INCLUDE
cf -t %1
cg -k %1
m80 =%1/z
del %1.mac
l80 ck,%1,clib/s,crun/s,cend,%1/n/e
'''
趣味によってバッチファイルの内容は書き換えてください。  
バッチファイルの実行は
```
A:>msxcc abc
```

## M80 / L80
M80はZ80アセンブラです。  
L80はZ80リンカです。  
CP/M版でテストしています。  
`M80/L80`は`MSX-DOS TOOLS` と `MSX-DOS 2 TOOLS`に含まれる物もありますが動作確認はしていません。 
ソースファイルの拡張子は `.MAC` です。  

サンプル `HELLO.MAC`
```
        .Z80
        CSEG

START:  LD DE,MSG
        LD C,9
        CALL 5

        RET

MSG:    DB 13,10
        DB 'Hello World!'
        DB 13,10,'$'

        END START
```

アセンブルとリンク  
```
A:\>M80 =HELLO/Z
A:\>L80 HELLO,HELLO/N/E
A:\>HELLO
```

バッチファイル  
```
m80 =%1/z
l80 %1,%1/n/e
```

## ZSM (Zilog/Mostek Z80 Assembler Version 3.4 CP/M)
拡張子は `.ZSM`  
TEST1.ZSM ('A'を表示)  
```
        ORG     0100H
        LD      C,2
        LD      E,41H
        CALL    0005H
        END
```
アセンブル 及び .HEXファイル を.COMに変換
```
A:\>ZSM TEST1
IHEX2COM TEST1.HEX
```

バッチファイル
```
zsm %1
ihex2com %1.hex
```
ihex2com はjavascriptのシェルの内部コマンドです。Z80のアプリケーションではありません。

## Z80ASM 1.32 , SLR Systems , CP/M
拡張子は `.Z80`  
TEST1.Z80 ('A'を表示)  
```
        ORG     0100H
        LD      C,2
        LD      E,41H
        CALL    0005H
        END
```
アセンブル 及び .HEXファイル を.COMに変換
```
A:\>Z80ASM TEST1/A
```

バッチファイル
```
Z80ASM %1/A
```

## ライセンス

MIT License

