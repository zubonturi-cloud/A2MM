# Notes on the Vista Music Machine Disk Images Found in Public Archives

## Software Bundled with the Vista Music Machine 9

The [Vista Music Machine 9 Manual](https://mirrors.apple2.org.za/Apple%20II%20Documentation%20Project/Interface%20Cards/Audio/Vista%20Music%20Machine/Manuals/Vista%20Music%20Machine%209%20Manual.pdf) opens with the following product introduction.[^1]

> Welcome to the world of computer music and the Vista Music Machine!
>
> The Vista Music Machine and Melodize, Play, and Disco programs can be used to enter, modify, play, or, in some cases, create music for your enjoyment, amusement, and entertainment.

The software section of the manual also describes these programs.

> **Section 4 Program descriptions**
>
> The Vista Music Machine is supplied with three basic programs:
>
> 1. the Melodize program for entering data,
> 2. the Play program for playing the songs once they have been entered,
> 3. the Disco program which automatically plays user developed "albums" or collection of songs.

From these descriptions, it seems reasonable to conclude that the software officially distributed for the Vista Music Machine consisted of these three programs: MELODIZE, PLAY, and DISCO.

## About the Disk Images

Five Vista Music Machine disk image files are currently available on apple2.org.za:

- Vista Music Machine 9 Album.dsk
- Vista Music Machine 9 Melodize.dsk
- Vista Music Machine 9 Music 85 Watt.dsk
- Vista Music Machine 9 Voices Slot autofind.dsk
- Vista Music Machine 9 Voices.dsk

The files contained in each disk image are as follows.

### Vista Music Machine 9 Album.dsk

| File name | Type | Size |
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

| File name | Type | Size |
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

| File name | Type | Size |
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

| File name | Type | Size |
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

| File name | Type | Size |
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

## Analysis

A distinctive feature of these images is that on every disk the HELLO program is written in BAS (Applesoft BASIC).[^2]
The Vista software, on the other hand, is built from a combination of Integer BASIC and machine code, so Integer BASIC is indispensable, which is why each disk includes an INTBASIC file.[^3]
The ALBUM file is the playlist that the DISCO program creates and uses. Its contents, such as the song order, differ slightly from disk to disk, but since it is a file that the DISCO program easily changes, these differences are considered unimportant and are excluded from the discussion below.
With that set aside, the disk images can be divided into two broad groups based on their contents.

**Group 1**

- Vista Music Machine 9 Album
- Vista Music Machine 9 Music 85 Watt
- Vista Music Machine 9 Voices

**Group 2**

- Vista Music Machine 9 Melodize
- Vista Music Machine 9 Voices Slot autofind

### Group 1

Files with the same name in the three images of the first group are identical at the binary level.
The image containing the most files is Vista Music Machine 9 Music 85 Watt.dsk. It is the only one that includes the MELODIZE program described in the manual. Conversely, there is no file in the other two images that is absent from Music 85 Watt. The files missing from the other two images are the MELODIZE program, which takes up the most space, and the five largest sample songs, in descending order of size. It is therefore natural to conclude that Music 85 Watt is the original, and that the other two are working disks from which large files were removed to free up space. All of the images contain both HELLO and HELLO1. These are identical except for what happens after startup, and it appears that the original HELLO program was renamed to HELLO1 and kept, while the modified version was saved as HELLO. The fact that this duplication appears unchanged on the other disks also strongly suggests that they all derive from a single original disk, with the other two being copies. For users who need a Vista Music Machine system disk, the Vista Music Machine 9 Music 85 Watt.dsk image is the most important.

### Group 2

The second group differs greatly from the first, and most of its files are unique.

- Files in the first group that also appear in the second group
  - INTBASIC (Voices Slot autofind)
- Files that are identical within the second group
  - PLAY

Apart from the files above, every file in the two images of the second group is unique, even where the file names match those elsewhere.
The reasons for regarding these two .dsk images as one group are that "10 of the 14 sample songs are based on the same song files", that "both contain a program named LOADER.OBJ0", and that "both contain a program named COMPOSE". The group's other major characteristic is the use of French.

In conclusion, these disks appear to be French-localized versions of the Vista software, or files from the process of localizing it.
In particular, nearly all the files in Vista Music Machine 9 Voices Slot autofind.dsk have been localized into French. Sample songs M:1 through M:10 are the same song data as the same-named files on the Melodize disk, with the title text displayed during playback translated into French.
The COMPOSE program is a modification of Vista's MELODIZE: the one on the Melodize disk is the English version, and the one on the Slot autofind disk is its French version.
In addition, Slot autofind contains several French demos and apparently unfinished programs that I have not seen elsewhere. The Melodize disk also contains a small machine-code program called ORGUE (French for "organ") whose display is in French, though almost everything else on that disk is in English. Some programs, such as PLAY and DISCO, still have "ALF Products Inc." in their REM statements. My overall impression is that Melodize holds the original, pre-localization programs and song collection, while Slot autofind is the localized French system disk. These disks, especially Vista Music Machine 9 Voices Slot autofind.dsk, will likely be of particular interest to French-speaking users.
Incidentally, booting this disk displays a demo menu screen, but because it uses lowercase letters, on machines earlier than the //e that part is garbled into digits and symbols.

## Sample Song Lists

### Vista Music Machine 9 Music 85 Watt.dsk

| File | Contents |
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

- M:5 has corrupted data.
- M:A, M:B, M:C, and M:D on Vista Music Machine 9 Album.dsk and Vista Music Machine 9 Voices.dsk have the same contents as the same-named files above.

### Vista Music Machine 9 Melodize.dsk

| File | Contents |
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

- M:3 is the same piece as M:D on Music 85 Watt, and M:6 is the same as M:B, but a byte-level comparison shows slight differences in things such as the TEMPO and channel settings.
- M:1 through M:10 on Voices Slot autofind are the same pieces as above, but the title text displayed during playback is in French.

## Notes

[^1]: "Vista Music Machine 9" is the full name, but the "9" seems to have been a supplementary notation indicating a feature of the product, and the manual text simply calls it "Vista Music Machine". The "Voices" in the disk names is probably a further elaboration of the 9, making the title "9 Voices".

[^2]: The early Apple \]\[ had Integer BASIC built in as standard and could be used immediately on power-up. The HELLO program that runs automatically when a disk boots, however, is written in Applesoft BASIC, which became standard on the later Apple \]\[+. To switch between the two, you add memory in an expansion slot and load whichever BASIC is missing into it from disk. The INTBASIC file is the image for that purpose, but loading it takes a certain amount of time, and the BASIC image occupies space on the disk.

[^3]: Unlike the 10 KB file on the Apple II DOS 3.3 master disk, these INTBASIC files appear to be a straight binary save of the memory contents of the machine the authors were using, and all are 12 KB. The contents are: Programmer's Aid #1 at memory addresses `$D000` to `$D7FF`, a fragment of Applesoft BASIC at `$D800` to `$DFFF`, Integer BASIC at `$E000` to `$F7FF`, and an Autostart ROM image at `$F800` to `$FFFF`. Only the one on the Melodize disk differs from the rest, with patches applied at various places in the image.
