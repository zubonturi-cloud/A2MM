# 公開されたアーカイブに存在するVista Music Machine用のディスクイメージに関する考察

ここではアーカイブに存在するマニュアルとディスクイメージの内容について考察しています。
参考にしているファイルの出所を確認できているわけではないので、情報の信頼性についてはかなり注意深く解釈する必要がある点にあらかじめご注意ください。たとえば、"Vista Music Machine 9 Manual" とされる文書を実際にアメリカ カリフォルニア州のVista Computer Companyと結びつける証拠はありません。当時は数多くのクローンが存在したことから、アーカイブに存在するものがそれらのひとつの添付文書であった可能性も十分にあるでしょう。
またプログラムの原典、改造の時系列などについては推測の域を出ないこともご了承ください。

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

これらの記述から、ここで述べられているVista Music Machine用として正式に配布されたのはこれらMELODIZE, PLAY およびDISCOの３つのソフトウェアだと考えるのが妥当だろうと思われます。

## ディスクイメージについて

現在apple2.org.zaにあるVISTA MUSIC MACHINEのディスクイメージファイルは以下の５つがあります。

- Vista Music Machine 9 Album.dsk
- Vista Music Machine 9 Melodize.dsk
- Vista Music Machine 9 Music 85 Watt.dsk
- Vista Music Machine 9 Voices Slot autofind.dsk
- Vista Music Machine 9 Voices.dsk

それぞれのディスクイメージに収められているファイルは以下の通りです。

### Vista Music Machine 9 Album.dsk

DOS 3.3 スレーブディスク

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

DOS 3.3 マスターディスク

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

DOS 3.3 スレーブディスク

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

DOS 3.3 マスターディスク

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

DOS 3.3 マスターディスク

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
このうち最も多くのファイルを含んでいるのはVista Music Machine 9 Music 85 Watt.dskです。ここにはManualに記載のあるMELODIZEプログラムが唯一含まれています。逆に、ほかの２つのイメージに含まれていてMusic 85 Wattに含まれないファイルはありません。ほかの２つのイメージに欠けているファイルは最も大きな容量を占めるMELODIZEプログラムと、サンプル楽曲のうちサイズの大きなものから順に５曲です。つまりMusic 85 Wattが原本に最も近い内容であり、ほかの２つは空き容量を増やすために大きなファイルを外した作業用のディスクであると考えるのが自然でしょう。どのイメージにもHELLOとHELLO1が含まれていますがこれらは起動後の動作以外同じもので、もとのHELLOプログラムをHELLO1にリネームして残し、改変したものをHELLOとしてSAVEしたものと思われます。この重複がほかのディスクにもそのままある点もこれらが元のディスクは１つでほかの二つがコピーであることを強く示唆します。AlbumディスクとVoicesディスクは内容が同じですが、Albumディスクが48K機向けのスレーブディスクであるのに対してVoicesディスクがメモリーサイズに合わせて起動可能なマスターディスクである点が異なります。ファイル構成から考えるとVista Music Machine用のシステムディスクを必要としているユーザーには、これらのうちVista Music Machine 9 Music 85 Watt.dskイメージが最重要です。

### 第二グループ

第二のグループは第一のグループと大きく異なっており、ユニークなファイルが大半を占めます。

- 第一グループにあるファイルで第二グループにもあるファイル
  - INTBASIC（Voices Slot autofind内）
- 第二グループ内で内容が同一のファイル
  - PLAY

第二グループの２つの.dskイメージは、上記以外のファイルはすべて、たとえファイル名が同じであってもほかと異なるユニークなファイルです。
この２つの.dskイメージが共通のグループと考えられる理由は「サンプルファイル14曲のうち10曲が同じ楽曲ファイルをもとにしている」、「どちらもLOADER.OBJ0という名のプログラムを含んでいる」、どちらも「COMPOSEという名のプログラムを含んでいる」といった点です。またこのグループの大きな特徴は「フランス語」にあります。

#### Vista Music Machine 9 Melodize.dsk

このディスクはタイトルがMelodizeですが、なぜかMELODIZEプログラムは含まれていません。
かわりにCOMPOSEというプログラムが含まれており、これはわずかな差を除いてほぼMELODIZEと同じ内容のプログラムです。
ディスクのHELLOプログラムは80年8月版のDOS 3.3 HELLOを修正したものです。ディスクにはLOADER.OBJ0が含まれていますが、これは83年1月版のDOS3.3から使用されるものなので、この古いHELLOでは直接は使用されていません。さらに、ロードされるINTBASICファイルもApple純正のものとは異なる特殊な内容になっています。
このディスクをApple\]\[+にランゲージカードをさしたシステムで起動しようとするとINTBASICは有効にならずプロンプトで停止しますが、//eであれば自動的にCOMPOSEが起動します。
ORGUE（フランス語でオルガン）という小さな機械語プログラムが含まれており、起動後の表示もフランス語ですが、これはまだ未完成のような印象を受けます。
ディスクには14曲の楽曲データが含まれていますが、これらサンプル曲を含めてこのディスクはほぼすべて英語版です。
PLAYやDISCOなど一部のプログラムにはREM文にALF Products Inc. という文字が入ったものも見られます。
これらの点から、このディスクはLOADER.OBJ0やCOMPOSEをはじめとしたローカライズ前のプログラムと楽曲データを含む作業用のディスクと考えられます。

#### Vista Music Machine 9 Voices Slot autofind.dsk

このディスクは、含まれるファイルのほとんどがフランス語版にローカライズされています。サンプル曲のM:1からM:10は、Melodizeディスクに含まれる同名のファイルと同じ楽曲のデータであり、演奏中に表示されるタイトルテキストの部分をフランス語にしたものです。
LOADER.OBJ0,COMPOSEもフランス語化されています。このほか、他では見たことのないデモやフランス語のプログラムがいくつも含まれています。
全体の印象として、Slot autofindはローカライズしたフランス語のシステムディスク、という印象です。このディスクはフランス語圏のユーザーにとっては特に興味深いものだと思われます。
ちなみに、このディスクを起動するとデモのメニュー画面が表示されますが、小文字が使用されているため//e以前の機種ではその部分が文字化けして数字や記号になります。

## MelodizeとCompose

これらのプログラムがALF ProductsのENTRYから派生したものだということはかなり確実ですが、その内容を検証してみるとプログラムの変遷についてある仮説が成り立ちます。

**MELODIZEよりも先にCOMPOSEが作られた**

COMPOSEとMELODIZEの本体イメージ部分の差は８バイトのみで、以下のような違いがあります。

- `$0AA6`: COMPOSEは`$00`、MELODIZEは`$4C`
  このアドレスはCOMPOSEではENTRYと同じ`$00`です。MELODIZEでは`$4C`(JMP)になっていますが、ここは演奏開始時にゼロでクリアされるワーク変数のエリアなので動作には影響しません。
- `$4EB9`–`$4EBF`: COMPOSEはENTRYと同じ`INTEGER`、MELODIZEでは`\`＋空白６個に置き換えられている。
  これによってINTコマンド（楽譜編集画面からシステムのプロンプトに抜ける）は無効になり、かわりに`\`でその機能が働くようになります。

これらのプログラムはBASIC言語で記述された以下のローダーを持ちます。

**ENTRY (ALF MC16)**

```basic
10 SLOT=5:UNITS=1
20 TSLOT=8
30 REM   ENTRY   ALF PRODUCTS INC.
40 POKE 0,SLOT*16: POKE 1,UNITS: POKE 2,TSLOT*16: POKE 3,32: POKE 4,44: POKE 5,254: POKE 6,76: POKE 7,3: POKE 8,12
50 POKE 60, PEEK (76): POKE 61, PEEK (77)-72: POKE 62, PEEK (76): POKE 63, PEEK (77): POKE 66,0: POKE 67,8: CALL 3
```

**COMPOSE from Melodize Disk**

```basic
10 SLOT=4:UNITS=3
20 TSLOT=8
40 POKE 0,SLOT*16: POKE 1,UNITS: POKE 2,TSLOT*16: POKE 3,32: POKE 4,44: POKE 5,254: POKE 6,76: POKE 7,3: POKE 8,12
50 POKE 60, PEEK (76): POKE 61, PEEK (77)-72: POKE 62, PEEK (76): POKE 63, PEEK (77): POKE 66,0: POKE 67,8: POKE 76,79: POKE 77,149: CALL 3
```

**MELODIZE from MUSIC 85 WATT**

```basic
10 REM  AY-3-8910 COMPOSE
20 POKE 0,64: POKE 1,3: POKE 2,128: POKE 3,32: POKE 4,44: POKE 5,254: POKE 6,76: POKE 7,3: POKE 8,12
30 POKE 60, PEEK (76): POKE 61, PEEK (77)-72: POKE 62, PEEK (76): POKE 63, PEEK (77): POKE 66,0: POKE 67,8: POKE 76,79: POKE 77,149: CALL 3
```

- ENTRYの30行はCOMPOSEでは削除されている。
- MELODIZEの10行には`REM AY-3-8910 COMPOSE`という記述がある。
- COMPOSEのローダはENTRYと同じ形式で変数の設定`SLOT=4:UNITS=3`、`TSLOT=8`を行い、その後の行40,50を残し、HIMEM設定を変更するPOKEが追加されている。
- MELODIZEは変数を使用せず、直接`POKE 0,64:POKE 1,3:POKE 2,128`の固定値に簡略化され、行番号も10・20・30に整理されている。

**解釈**

これらの差は「改造者が原版をいじった形」から「配布用に整理した形」への変化と読むのが自然であり、逆向き（整理済みローダを原版形式に戻し、消した INTEGERコマンドを復活させ、REMも消す）には動機が見当たらない。ALFのENTRYをAY-3-8910用に改造したものが先に"COMPOSE"として存在し、それがVistaのマニュアルにある"MELODIZE"として再包装された、と考えるのが妥当だろうと思われます。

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

[^3]: このINTBASICファイルは後期版Apple II DOS 3.3のマスターディスクに含まれる10KBのものとは異なり、どれも12KBある初期版のイメージです。内容はMelodizeディスクに入っているものを除き、Apple純正INTBASICファイルと同じですが、Melodizeに含まれるものだけはほかと異なり、イメージの各所にパッチが施されています。
