# 公開されたアーカイブに存在するVista Music Machine用のディスクイメージに関する考察

## Vista Music Machine 9 の添付ソフトウェア

[Vista Music Machine 9 Manual](https://mirrors.apple2.org.za/Apple%20II%20Documentation%20Project/Interface%20Cards/Audio/Vista%20Music%20Machine/Manuals/Vista%20Music%20Machine%209%20Manual.pdf) では、冒頭に次のような製品紹介があります。[^1]

> Welcome to the world of computer music and the Vista Music Machine!
>
> The Vista Music Machine and Melodize, Play, and Disco programs can be used to enter, modify, play, or, in some cases, create music for your enjoyment, amusement, and entertainment.

またソフトウェアのセクションにはそれらの内容についての記述があります。

> **Section 4 Program descriptions**
>
> The Vista Music Machine is supplied with three basic programs:
>
> 1. the Melodize program for entering data,
> 2. the Play program for playing the songs once they have been entered,
> 3. the Disco program which automatically plays user developed "albums" or collection of songs.

これらの記述からVista Music Machine用として正式に配布されたのはこれらMELODIZE, PLAY およびDISCOの３つのソフトウェアだと考えるのが妥当だろうと思われます。

## ディスクイメージについて

現在apple2.org.zaにあるVISTA MUSIC MACHINEのディスクイメージファイルは以下の５つがあります。

- Vista Music Machine 9 Album.dsk
- Vista Music Machine 9 Melodize.dsk
- Vista Music Machine 9 Music 85 Watt.dsk
- Vista Music Machine 9 Voices Slot autofind.dsk
- Vista Music Machine 9 Voices.dsk

それぞれのディスクイメージに収められているファイルは以下の通りです。

### Vista Music Machine 9 Album.dsk

| ファイル名 | タイプ | サイズ |
|---|---|---:|
| HELLO | BAS | 1155 |
| M:B | INT | 1344 |
| M:A | INT | 2186 |
| M:C | INT | 885 |
| M:D | INT | 2697 |
| ALBUM | TXT | 787 |
| INTBASIC | BIN | 12288 |
| PLAY | INT | 3234 |
| DISCO | INT | 1605 |
| HELLO1 | BAS | 1197 |

### Vista Music Machine 9 Melodize.dsk

| ファイル名 | タイプ | サイズ |
|---|---|---:|
| ALBUM | TXT | 578 |
| COMPOSE | INT | 18660 |
| DISCO | INT | 1615 |
| HELLO | BAS | 1158 |
| M:1 | INT | 6050 |
| M:10 | INT | 1893 |
| M:11 | INT | 4842 |
| M:12 | INT | 5319 |
| M:13 | INT | 2586 |
| M:14 | INT | 2766 |
| M:2 | INT | 15816 |
| M:3 | INT | 2697 |
| M:4 | INT | 7089 |
| M:5 | INT | 2667 |
| M:6 | INT | 1344 |
| M:7 | INT | 3974 |
| M:8 | INT | 3903 |
| M:9 | INT | 7602 |
| ORGUE | BIN | 1280 |
| PLAY | INT | 3287 |
| LOADER.OBJ0 | BIN | 1092 |
| INTBASIC | BIN | 12288 |

### Vista Music Machine 9 Music 85 Watt.dsk

| ファイル名 | タイプ | サイズ |
|---|---|---:|
| HELLO | BAS | 1155 |
| M:B | INT | 1344 |
| M:A | INT | 2186 |
| M:C | INT | 885 |
| M:D | INT | 2697 |
| ALBUM | TXT | 787 |
| INTBASIC | BIN | 12288 |
| PLAY | INT | 3234 |
| DISCO | INT | 1605 |
| MELODIZE | INT | 18635 |
| HELLO1 | BAS | 1197 |
| M:1 | INT | 6328 |
| M:2 | INT | 15165 |
| M:3 | INT | 5532 |
| M:4 | INT | 12792 |
| M:5 | INT | 13620 |

### Vista Music Machine 9 Voices Slot autofind.dsk

| ファイル名 | タイプ | サイズ |
|---|---|---:|
| HELLO | BAS | 433 |
| LOADER.OBJ0 | BIN | 1092 |
| INTBASIC | BIN | 12288 |
| MUSIQUE | BAS | 416 |
| DEMO | INT | 1596 |
| PLAY | INT | 3287 |
| COMPOSE | INT | 18660 |
| M:1 | INT | 6050 |
| M:2 | INT | 15816 |
| M:3 | INT | 2697 |
| M:4 | INT | 7089 |
| M:5 | INT | 2667 |
| M:6 | INT | 1344 |
| M:7 | INT | 3974 |
| M:8 | INT | 3903 |
| M:9 | INT | 7602 |
| M:10 | INT | 1893 |
| ALBUM | TXT | 379 |
| DEMO-MER | BAS | 798 |
| MER | BIN | 8191 |
| INSTALLATION | TXT | 512 |
| RECUP | INT | 227 |
| BOX | INT | 555 |

### Vista Music Machine 9 Voices.dsk

| ファイル名 | タイプ | サイズ |
|---|---|---:|
| HELLO | BAS | 1155 |
| M:B | INT | 1344 |
| M:A | INT | 2186 |
| M:C | INT | 885 |
| M:D | INT | 2697 |
| ALBUM | TXT | 787 |
| INTBASIC | BIN | 12288 |
| PLAY | INT | 3234 |
| DISCO | INT | 1605 |
| HELLO1 | BAS | 1197 |

## 考察

ディスクイメージの内容で特徴的なのは、どのディスクもHELLOプログラムがBAS(Applesoft BASIC)で書かれている点です。[^2]
一方VistaのソフトウェアはINTEGER BASICと機械語を組み合わせて作られているのでINT BASICは必須であるため、ディスクにINTBASICファイルが含まれています。[^3]
ALBUMファイルはDISCOプログラムが作成、使用する楽曲のプレイリストであり、ディスクにより曲順など内容が若干異なっていますが、DISCOプログラムで容易に変更される性質のファイルなので、これらの内容の差異についてはあまり重要ではないと考えられるため以降の考察からは除外しています。
そのうえで、上記ディスクイメージは内容から大きく２つのグループに分けることができます。

**第一グループ**

- Vista Music Machine 9 Album
- Vista Music Machine 9 Music 85 Watt
- Vista Music Machine 9 Voices

**第二グループ**

- Vista Music Machine 9 Melodize
- Vista Music Machine 9 Voices Slot autofind

### 第一グループ

はじめのグループの３つのイメージに含まれる同名のファイルは内容もバイナリーレベルで同一です。
このうち最も多くのファイルを含んでいるのはVista Music Machine 9 Music 85 Watt.dskです。ここにはManualに記載のあるMELODIZEプログラムが唯一含まれています。逆に、ほかの２つのイメージに含まれていてMusic 85 Wattに含まれないファイルはありません。ほかの２つのイメージに欠けているファイルは最も大きな容量を占めるMELODIZEプログラムと、サンプル楽曲のうちサイズの大きなものから順に５曲です。つまりMusic 85 Wattが原本であり、ほかの２つは空き容量を増やすために大きなファイルを外した作業用のディスクであると考えるのが自然でしょう。どのイメージにもHELLOとHELLO1が含まれていますがこれらは起動後の動作以外同じもので、もとのHELLOプログラムをHELLO1にリネームして残し、改変したものをHELLOとしてSAVEしたものと思われます。この重複がほかのディスクにもそのままある点もこれらが元のディスクは１つでほかの二つがコピーであることを強く示唆します。Vista Music Machine用のシステムディスクを必要としているユーザーには、このVista Music Machine 9 Music 85 Watt.dskイメージが最重要です。

### 第二グループ

第二のグループは第一のグループと大きく異なっており、ユニークなファイルが大半を占めます。

- 第一グループにあるファイルで第二グループにもあるファイル
  - INTBASIC（Voices Slot autofind）
- 第二グループ内で内容が同一のファイル
  - PLAY

第二グループの２つの.dskイメージは、上記以外のファイルはすべて、たとえファイル名が同じであってもほかと異なるユニークなファイルです。
この２つの.dskイメージが共通のグループと考えられる理由は「サンプルファイル14曲のうち10曲が同じ楽曲ファイルをもとにしている」、「どちらもLOADER.OBJ0という名のプログラムを含んでいる」、どちらも「COMPOSEという名のプログラムを含んでいる」といった点です。またこのグループの大きな特徴は「フランス語」にあります。

結論から言うと、これらのディスクはVistaのソフトウェアをフランス語版にローカライズしたもの、あるいはその過程のファイル、だと考えられます。
特にVista Music Machine 9 Voices Slot autofind.dskは、含まれるファイルのほとんどがフランス語版にローカライズされています。サンプル曲のM:1からM:10は、Melodizeに含まれる同名のファイルと同じ楽曲のデータであり、演奏中に表示されるタイトルテキストの部分をフランス語にしたものです。
COMPOSEプログラムはVistaのMELODIZEを改造したもので、Melodizeディスクにあるものは英語版、Slot autofindディスクにあるものはそのフランス語版です。
このほか、他では見たことのないデモや作りかけと思われるフランス語のソフトがSlot autofindにはいくつも含まれています。MelodizeディスクにもORGUE（フランス語でオルガン）という小さな機械語プログラムが含まれており、表示もフランス語です。こちらのディスクはそれ以外ほぼすべて英語版です。PLAYやDISCOなど一部のプログラムにはREM文にALF Products Inc. という文字が入ったままのものも見られます。全体の印象として、Melodizeはローカライズ前の元のプログラムと楽曲データ集で、Slot autofindはローカライズしたフランス語のシステムディスク、という印象です。これらのディスク、特にVista Music Machine 9 Voices Slot autofind.dskはフランス語圏のユーザーにとっては特に興味深いものだと思われます。
ちなみに、このディスクを起動するとデモのメニュー画面が表示されますが、小文字が使用されているため//e以前の機種ではその部分が文字化けして数字や記号になります。

## サンプル曲のリスト

### Vista Music Machine 9 Music 85 Watt.dsk

| ファイル | 内容 |
|---|---|
| M:1 | CANTINA BAND, BY JOHN WILLIAMS, ARANGED BY JAMES A. HAFER |
| M:2 | HOW HIGH THE MOON, PROGRAMMED BY TONY WALLOCH, WITH APOLOGIES TO CHARLIE PARKER |
| M:3 | SAMPLE 7 (Goin' Out Of My Head) |
| M:4 | PINK PANTHER, BY HENRY MANCINI, COMPUTERATED BY: TONY WALLOCH |
| M:5 | SWEET GEORGIA BROWN, BY BEN BERNIE, M. PINKARD, & KEN CASEY, COMPUTERATED BY: TONY WALLOCH |
| M:A | A TIME FOR US, COMPUTED BY FRANK LIEN STRENGTH SOURCE, BEST OF SCREEN PIANO |
| M:B | MUSETTE, COMPOSED BY J.S.BACH, CONDUCTED BY PHIL TUBB |
| M:C | WATERFALL, AN EXPERIMENT IN TIME LAG SEPARATION, BY GREG BLOOM |
| M:D | COTTAGE CHEESE, BY JOHN RIDGES |

- M:5はデータに破損があります。
- Vista Music Machine 9 Album.dsk、およびVista Music Machine 9 Voices.dskに収録のM:A, M:B, M:C, M:Dも上記の同名ファイルと同じ内容です。

### Vista Music Machine 9 Melodize.dsk

| ファイル | 内容 |
|---|---|
| M:1 | THE ENTERTAINER, COMPOSED BY SCOTT JOPLIN, CONDUCTED BY ED POST |
| M:2 | SYMPHONY NUMBER 94, SECOND MOVEMENT, COMPOSED BY: FRANZ JOSEPH HAYDN, CONDUCTED BY: RICK HARMAN |
| M:3 | COTTAGE CHEESE, BY JOHN RIDGES |
| M:4 | POLKA FROM SCHWANDA THE BAGPIPER, COMPOSED BY JAROMIR WEINBERGER, CONDUCTED BY JOHN RIDGES |
| M:5 | PROMENADE, COMPOSED BY M. MOUSSORGSKY, CONDUCTED BY JOHN RIDGES |
| M:6 | MUSETTE, COMPOSED BY J.S.BACH, CONDUCTED BY PHIL TUBB |
| M:7 | CREA MI AMOR, BY SOL LAKE, PAGE 24-HERB ALPERT MUSIC BOOK |
| M:8 | SPANISH FLEA, BY JULIUS WECHTER, PAGE 84 HERB ALPERT BOOK |
| M:9 | PRELUDE AND FUGUE IN C MINOR, COMPOSED BY JOHANN SEBASTIAN BACH, CONDUCTED BY GREG BLOOM |
| M:10 | 2 PART INVENTION IN D MINOR (#4), COMPOSED BY J.S. BACH, CONDUCTED BY TIM GILL |
| M:11 | RONDO ALLA TURKA, COMPOSED BY WOLFGANG AMADEUS MOZART, CONDUCTED BY PHILIP JAMES TUBB, ESQ |
| M:12 | FLIGHT OF THE BUMBLE BEE, COMPOSED BY RIMSKY-KORSAKOFF, CONDUCTED BY RICK HARMAN |
| M:13 | INVENTIO 2. , PAGE 272 (BACH) |
| M:14 | BOURREE I. , BACH, PAGE 12 |

- M:3はMusic 85 Wattに含まれるM:Dと、M:6はM:Bと同一曲ですが、TEMPO指定やチャンネル指定などにバイトレベルの比較でわずかな相違があります。
- Voices Slot autofindに含まれるM:1～M:10は上記と同一曲ですが、演奏中に表示されるタイトル文字がフランス語になっています。

## 注

[^1]: "Vista Music Machine"は"Vista Music Machine 9"がフルネームですが、９は製品の特長を示す補足的な表記だったらしく、マニュアル本文中では"Vista Music Machine"と呼ばれています。ディスク名のVoicesはおそらく9についてさらに補足して9 Voicesとしたタイトルではないかと思われます。

[^2]: 初期のApple\]\[にはINTEGER BASICが標準実装されていて、電源ＯＮですぐに使用が可能でした。一方ディスクの起動時に自動実行されるHELLOプログラムは後年のApple\]\[+で標準となったApplesoft BASICで記述されています。この両方を切り替えて使用するためには拡張スロットにメモリーを増設し、そこに足りない方のBASICをディスクから読み込んで使用することになります。そのためのイメージファイルがINTBASICファイルですが、読み込みにはある程度の時間とBASICイメージが占めるディスク上のスペースが必要になります。

[^3]: このINTBASICファイルはApple II DOS 3.3のマスターディスクに含まれる10KBのものとは異なり、制作者が使用していたマシンのメモリーの内容をそのままバイナリーでセーブしたものらしく、どれも12KBあります。内容はメモリーアドレスの`$D000`～`$D7FF`までがProgrammer's Aid #1、`$D800`～`$DFFF`までがApplesoft BASICの断片、`$E000`～`$F7FF`がINTEGER BASIC、`$F800`～`$FFFF`までがAutostart ROMのイメージです。Melodizeに含まれるものだけほかと異なり、イメージの各所にパッチが施されています。
