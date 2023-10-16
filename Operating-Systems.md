The TLC came with support for two operating systems: ProDOS 2.0.3 with modified Disk II (slot 6) and clock drivers, and DOS 3.3 also with a modified driver for the Disk II.

#### ProDOS Disk II Driver 

Annotated driver from Peter Ferrie: [Slot6Driver.txt](https://github.com/david-schmidt/tlc-apple2/blob/main/src/ProDOS/Slot6Driver.txt)

#### Diffs of Disk II and Clock Drivers from ProDOS 2.0.3

Analysis from Geoff Body:

The SEEK appears to take the upper 4 bits of the track number and write to C082,X, The lower 4 bits of the track number are moved to the upper part of the byte and then OR with the sector number is written to C081,X, then Zero is written to C080,X and C083,X, makes me wonder if it is operating similar to a slinky memory card.
When reading data is read from C08C,X and when writing data is written to C08D,X. I think a read from C08C,X causes an address increment to the next address.

```
Comparing files PRODOS#ff0000 and PRODOS-TL#FF0000
TClock.n Label YRADJ at end of file for the new year range.
00000F76: 07 60
00000F77: 0C 5F
00000F78: 0B 5E
00000F79: 0A 5D
00000F7A: 09 62
00000F7B: 08 61
00000F7C: 08 60
XrwTot.n REGRWTS Label DRIVSEL 
00003369: A0 A9
0000336A: 07 00
0000336B: 20 F0
0000336C: 85 04
0000336D: D3 20
0000336E: 88 85
0000336F: D0 D3
00003370: FA 88
0000337F: A9 F0
00003380: 01 0D
00003381: 20 A9
00003382: 85 01
00003383: D3 20
00003384: AD 85
00003385: 70 D3
00003386: D3 AD
00003387: 30 70
00003388: F6 D3
Original PRODOS 2.0.2 
D062-   BD 8A C0    LDA   $C08A,X
D065-   28          PLP
D066-   F0 0A       BEQ   $D072
D068-   28          PLP
D069-   A0 07       LDY   #$07
D06B-   20 85 D3    JSR   $D385
D06E-   88          DEY
D06F-   D0 FA       BNE   $D06B
D071-   08          PHP
D072-   A5 42       LDA   $42
D074-   F0 06       BEQ   $D07C
D076-   AD 56 D3    LDA   $D356
D079-   20 0C D1    JSR   $D10C
D07C-   28          PLP
D07D-   D0 0F       BNE   $D08E
D07F-   A9 01       LDA   #$01
D081-   20 85 D3    JSR   $D385
D084-   AD 70 D3    LDA   $D370
D087-   30 F6       BMI   $D07F
TL PRODOS 2.0.3 
D062-   BD 8A C0    LDA   $C08A,X
D065-   28          PLP
D066-   F0 0A       BEQ   $D072
D068-   28          PLP
D069-   A9 00       LDA   #$00
D06B-   F0 04       BEQ   $D071  ; Drive wait not needed
D06D-   20 85 D3    JSR   $D385
D070-   88          DEY
D071-   08          PHP          ; Zero state saved 
D072-   A5 42       LDA   $42
D074-   F0 06       BEQ   $D07C
D076-   AD 56 D3    LDA   $D356
D079-   20 0C D1    JSR   $D10C
D07C-   28          PLP          ; restore Zero state
D07D-   D0 0F       BNE   $D08E
D07F-   F0 0D       BEQ   $D08E  ; will always continue $D08E
D081-   A9 01       LDA   #$01
D083-   20 85 D3    JSR   $D385
D086-   AD 70 D3    LDA   $D370
XrwTot.n REGRWTS Label TRYADR
000033A3: 1A 17
000033B9: 8C D0
000033BA: 69 0E
000033BB: D3 AC
000033BC: D0 6F
000033BD: 0E D3
000033BE: AC CC
000033BF: 6F 5A
000033C1: CC F0
000033C2: 5A 12
000033C3: D3 20
000033C4: F0 46
000033C5: 0F D1
000033C6: AD 4C
000033C7: 5A D5
000033C8: D3 D0
000033C9: 48 20
000033CA: 98 D3
000033CB: 0A D4
000033CC: 20 8D
000033CD: D3 6E
000033CE: D4 D3
000033CF: 68 20
000033D0: 20 46
000033D1: 0C D1
000033D2: D1 4C
000033D3: 90 DD
000033D4: C8 D0
000033D6: 6E 57
000033D9: 57 6E
000033DC: C7 EF
Original PRODOS 2.0.3
D09D-   A6 3E       LDX   $3E
D09F-   20 98 D3    JSR   $D398  ;read next address field
D0A2-   90 1A       BCC   $D0BE  ;if read it right hurrah!
D0A4-   CE 69 D3    DEC   $D369
D0A7-   10 F4       BPL   $D09D
D0A9-   A9 27       LDA   #$27
D0AB-   CE 6A D3    DEC   $D36A
D0AE-   D0 3A       BNE   $D0EA
D0B0-   AD 5A D3    LDA   $D35A
D0B3-   48          PHA
D0B4-   0A          ASL
D0B5-   69 10       ADC   #$10
D0B7-   A0 40       LDY   #$40
D0B9-   8C 69 D3    STY   $D369
D0BC-   D0 0E       BNE   $D0CC
D0BE-   AC 6F D3    LDY   $D36F
D0C1-   CC 5A D3    CPY   $D35A
D0C4-   F0 0F       BEQ   $D0D5
D0C6-   AD 5A D3    LDA   $D35A
D0C9-   48          PHA
D0CA-   98          TYA
D0CB-   0A          ASL
D0CC-   20 D3 D4    JSR   $D4D3
D0CF-   68          PLA
D0D0-   20 0C D1    JSR   $D10C
D0D3-   90 C8       BCC   $D09D
D0D5-   AD 6E D3    LDA   $D36E
D0D8-   CD 57 D3    CMP   $D357
D0DB-   D0 C7       BNE   $D0A4
D0DD-   A5 42       LDA   $42
D0DF-   4A          LSR
TL PRODOS 2.0.3
D09D-   A6 3E       LDX   $3E
D09F-   20 98 D3    JSR   $D398  ;read next address field
D0A2-   90 17       BCC   $D0BB  ;if read it right hurrah!
D0A4-   CE 69 D3    DEC   $D369
D0A7-   10 F4       BPL   $D09D
D0A9-   A9 27       LDA   #$27
D0AB-   CE 6A D3    DEC   $D36A
D0AE-   D0 3A       BNE   $D0EA
D0B0-   AD 5A D3    LDA   $D35A
D0B3-   48          PHA
D0B4-   0A          ASL
D0B5-   69 10       ADC   #$10
D0B7-   A0 40       LDY   #$40
D0B9-   D0 0E       BNE   $D0C9
D0BB-   AC 6F D3    LDY   $D36F ;on the right track?
D0BE-   CC 5A D3    CPY   $D35A
D0C1-   F0 12       BEQ   $D0D5 ;if so good
D0C3-   20 46 D1    JSR   $D146
D0C6-   4C D5 D0    JMP   $D0D5
D0C9-   20 D3 D4    JSR   $D4D3
D0CC-   8D 6E D3    STA   $D36E
D0CF-   20 46 D1    JSR   $D146
D0D2-   4C DD D0    JMP   $D0DD
D0D5-   AD 57 D3    LDA   $D357 ;check if this is the right sector
D0D8-   CD 6E D3    CMP   $D36E
D0DB-   D0 EF       BNE   $D0CC ;no, try another sector
D0DD-   A5 42       LDA   $42
XrwTot.n SEEK
00003436: CD 8D
00003439: F0 4A
0000343A: 4C 8D
0000343B: A9 6F
0000343C: 00 D3
0000343D: 8D A2
0000343E: 6B 00
0000343F: D3 8E
00003440: AD 6E
00003441: 5A D3
00003442: D3 A6
00003443: 8D 3E
00003444: 71 D0
00003445: D3 06
00003446: 38 AD
00003447: ED 5A
00003448: 72 D3
00003449: D3 8D
0000344A: F0 6F
0000344B: 37 D3
0000344C: B0 4A
0000344D: 07 4A
0000344E: 49 4A
0000344F: FF 4A
00003450: EE 9D
00003451: 5A 82
00003452: D3 C0
00003453: 90 AD
00003454: 05 6E
00003455: 69 D3
00003456: FE 29
00003457: CE 0F
00003458: 5A 8D
00003459: D3 6E
0000345A: CD D3
0000345B: 6B AD
0000345C: D3 6F
0000345D: 90 D3
0000345E: 03 0A
0000345F: AD 0A
00003460: 6B 0A
00003461: D3 0A
00003462: C9 0D
00003463: 09 6E
00003464: B0 D3
00003465: 02 9D
00003466: A8 81
00003467: 38 C0
00003468: 20 A9
00003469: 87 00
0000346A: D1 9D
0000346B: B9 80
0000346C: 73 C0
0000346D: D3 9D
0000346E: 20 83
0000346F: 85 C0
00003470: D3 60
00003472: 71 5A
00003474: 18 69
00003475: 20 FE
00003476: 8A CD
00003477: D1 6B
00003478: B9 D3
00003479: 7C C9
0000347A: D3 09
0000347C: 85 87
0000347D: D3 D1
00003482: BD EE
0000348A: 29 A6
0000348B: 03 3E
0000348C: 2A 60
0000348D: 05 29
0000348E: 3E 03
0000348F: AA 2A
00003490: BD 05
00003491: 80 3E
00003492: C0 AA
00003493: A6 BD
00003494: 3E 80
00003495: 60 C0
Original PRODOS 2.0.3
D133-   8D 72 D3    STA   $D372
D136-   CD 5A D3    CMP   $D35A
D139-   F0 4C       BEQ   $D187
D13B-   A9 00       LDA   #$00
D13D-   8D 6B D3    STA   $D36B
D140-   AD 5A D3    LDA   $D35A
D143-   8D 71 D3    STA   $D371
D146-   38          SEC
D147-   ED 72 D3    SBC   $D372
D14A-   F0 37       BEQ   $D183
D14C-   B0 07       BCS   $D155
D14E-   49 FF       EOR   #$FF
D150-   EE 5A D3    INC   $D35A
D153-   90 05       BCC   $D15A
D155-   69 FE       ADC   #$FE
D157-   CE 5A D3    DEC   $D35A
D15A-   CD 6B D3    CMP   $D36B
D15D-   90 03       BCC   $D162
D15F-   AD 6B D3    LDA   $D36B
D162-   C9 09       CMP   #$09
D164-   B0 02       BCS   $D168
D166-   A8          TAY
D167-   38          SEC
D168-   20 87 D1    JSR   $D187
D16B-   B9 73 D3    LDA   $D373,Y
D16E-   20 85 D3    JSR   $D385
D171-   AD 71 D3    LDA   $D371
D174-   18          CLC
D175-   20 8A D1    JSR   $D18A
D178-   B9 7C D3    LDA   $D37C,Y
D17B-   20 85 D3    JSR   $D385
D17E-   EE 6B D3    INC   $D36B
D181-   D0 BD       BNE   $D140
D183-   20 85 D3    JSR   $D385
D186-   18          CLC
D187-   AD 5A D3    LDA   $D35A
D18A-   29 03       AND   #$03
D18C-   2A          ROL
D18D-   05 3E       ORA   $3E
D18F-   AA          TAX
D190-   BD 80 C0    LDA   $C080,X
D193-   A6 3E       LDX   $3E
D195-   60          RTS
D196-   00          BRK
TL PRODOS 2.0.3
D133-   8D 72 D3    STA   $D372
D136-   8D 5A D3    STA   $D35A
D139-   4A          LSR
D13A-   8D 6F D3    STA   $D36F
D13D-   A2 00       LDX   #$00
D13F-   8E 6E D3    STX   $D36E
D142-   A6 3E       LDX   $3E
D144-   D0 06       BNE   $D14C
D146-   AD 5A D3    LDA   $D35A
D149-   8D 6F D3    STA   $D36F
D14C-   4A          LSR
D14D-   4A          LSR
D14E-   4A          LSR
D14F-   4A          LSR
D150-   9D 82 C0    STA   $C082,X
D153-   AD 6E D3    LDA   $D36E
D156-   29 0F       AND   #$0F
D158-   8D 6E D3    STA   $D36E
D15B-   AD 6F D3    LDA   $D36F
D15E-   0A          ASL
D15F-   0A          ASL
D160-   0A          ASL
D161-   0A          ASL
D162-   0D 6E D3    ORA   $D36E
D165-   9D 81 C0    STA   $C081,X
D168-   A9 00       LDA   #$00
D16A-   9D 80 C0    STA   $C080,X
D16D-   9D 83 C0    STA   $C083,X
D170-   60          RTS
D171-   AD 5A D3    LDA   $D35A
D174-   69 FE       ADC   #$FE
D176-   CD 6B D3    CMP   $D36B
D179-   C9 09       CMP   #$09
D17B-   20 87 D1    JSR   $D187
D17E-   EE 6B D3    INC   $D36B
D181-   D0 EE       BNE   $D171
D183-   20 85 D3    JSR   $D385
D186-   18          CLC
D187-   AD 5A D3    LDA   $D35A
D18A-   A6 3E       LDX   $3E
D18C-   60          RTS
D18D-   29 03       AND   #$03
D18F-   2A          ROL
D190-   05 3E       ORA   $3E
D192-   AA          TAX
D193-   BD 80 C0    LDA   $C080,X
XrwTot.n RDADR16
00003698: A0 18
00003699: FC 60
Original PRODOS 2.0.3
D398-   A0 FC       LDY   #$FC
D39A-   8C 6B D3    STY   $D36B
D39D-   C8          INY
D39E-   D0 05       BNE   $D3A5
TL PRODOS 2.0.3
D398-   18          CLC            ; TL returns from Read address field no errors
D399-   60          RTS
D39A-   8C 6B D3    STY   $D36B
D39D-   C8          INY
D39E-   D0 05       BNE   $D3A5
XrwTot.n READ16
000036FD: 8A A0
000036FE: 09 00
000036FF: 8C BD
00003700: 8D 8C
00003701: 5A C0
00003702: D4 91
00003703: 8D 44
00003704: 73 C8
00003705: D4 D0
00003706: 8D F8
00003707: 89 18
00003708: D4 60
00003709: 8D 8A
0000370A: 9D 09
0000370B: D4 8C
Original PRODOS 2.0.3
D3FD-   8A          TXA
D3FE-   09 8C       ORA   #$8C
D400-   8D 5A D4    STA   $D45A
D403-   8D 73 D4    STA   $D473
D406-   8D 89 D4    STA   $D489
D409-   8D 9D D4    STA   $D49D
TL PRODOS 2.0.3
D3FD-   A0 00       LDY   #$00
D3FF-   BD 8C C0    LDA   $C08C,X   ; TL LDA $C08C,X reads storage as full byte
D402-   91 44       STA   ($44),Y
D404-   C8          INY
D405-   D0 F8       BNE   $D3FF
D407-   18          CLC
D408-   60          RTS
D409-   8A          TXA
D40A-   09 8C       ORA   #$8C
XrwTot.n WRITE16
00003801: BD EA
00003802: 8D EA
00003803: C0 EA
0000380C: AD BD
0000380D: 00 8F
0000380E: D3 C0
0000380F: 85 A0
00003810: 3A 00
00003811: A9 B1
00003812: FF 44
00003814: 8F 8D
00003816: 1D BD
00003819: A0 C8
0000381A: 04 D0
0000381B: EA F5
0000381C: 48 BD
0000381D: 68 8E
0000381E: 48 C0
0000381F: 68 18
00003820: 20 60
00003821: E7 48
00003822: D5 68
00003825: F8 FB
Original PRODOS 2.0.3
D500-   38          SEC
D501-   BD 8D C0    LDA   $C08D,X
D504-   BD 8E C0    LDA   $C08E,X
D507-   10 03       BPL   $D50C
D509-   4C DF D5    JMP   $D5DF  ; Exit if Write protected
D50C-   AD 00 D3    LDA   $D300
D50F-   85 3A       STA   $3A
D511-   A9 FF       LDA   #$FF
D513-   9D 8F C0    STA   $C08F,X
D516-   1D 8C C0    ORA   $C08C,X
D519-   A0 04       LDY   #$04
D51B-   EA          NOP
D51C-   48          PHA
D51D-   68          PLA
D51E-   48          PHA
D51F-   68          PLA
D520-   20 E7 D5    JSR   $D5E7 ; write sync
D523-   88          DEY
D524-   D0 F8       BNE   $D51E
TL PRODOS 2.0.3
D500-   38          SEC
D501-   EA          NOP           ; TL replaced LDA $C08D,X with NOPs - hardware related ?
D502-   EA          NOP
D503-   EA          NOP
D504-   BD 8E C0    LDA   $C08E,X
D507-   10 03       BPL   $D50C
D509-   4C DF D5    JMP   $D5DF   ; Exit if Write protected
D50C-   BD 8F C0    LDA   $C08F,X
D50F-   A0 00       LDY   #$00
D511-   B1 44       LDA   ($44),Y
D513-   9D 8D C0    STA   $C08D,X  TL replaced STA $C08F,X with STA $C08D,X - Writing data to storage as full byte
D516-   BD 8C C0    LDA   $C08C,X
D519-   C8          INY
D51A-   D0 F5       BNE   $D511
D51C-   BD 8E C0    LDA   $C08E,X
D51F-   18          CLC
D520-   60          RTS
D521-   48          PHA
D522-   68          PLA
D523-   88          DEY
D524-   D0 FB       BNE   $D521
XrwTot.n WEXIT ; end of WRITE16 
000038E2: BD EA
000038E3: 8C EA
000038E4: C0 EA
Original PRODOS 2.0.3
D5DF-   BD 8E C0    LDA   $C08E,X
D5E2-   BD 8C C0    LDA   $C08C,X
D5E5-   60          RTS
D5E6-   18          CLC
D5E7-   48          PHA
D5E8-   68          PLA
D5E9-   9D 8D C0    STA   $C08D,X
D5EC-   1D 8C C0    ORA   $C08C,X
D5EF-   60          RTS
TL PRODOS 2.0.3
D5DF-   BD 8E C0    LDA   $C08E,X
D5E2-   EA          NOP           ; TL replaced READ $C08C,X with NOPs - hardware related ?
D5E3-   EA          NOP
D5E4-   EA          NOP
D5E5-   60          RTS
D5E6-   18          CLC
D5E7-   48          PHA
D5E8-   68          PLA
D5E9-   9D 8D C0    STA   $C08D,X
D5EC-   1D 8C C0    ORA   $C08C,X
D5EF-   60          RTS
XrwTot.n PRENIB16
000038F0: A5 60
000038F1: 44 A5
000038F2: A4 44
000038F3: 45 A4
000038F4: 18 45
Original PRODOS 2.0.3
D5F0-   A5 44       LDA   $44
D5F2-   A4 45       LDY   $45
D5F4-   18          CLC
TL PRODOS 2.0.3
D5F0-   60          RTS          ; TL just returns
D5F1-   A5 44       LDA   $44
D5F3-   A4 45       LDY   $45
XrwTot.n CHKPREV
0000399B: 4D 60
0000399C: 59 4D
0000399D: D3 59
0000399E: 0A D3
Original PRODOS 2.0.3
D69B-   4D 59 D3    EOR   $D359
D69E-   0A          ASL
D69F-   F0 1C       BEQ   $D6BD
D6A1-   A9 01       LDA   #$01
D6A3-   8D 70 D3    STA   $D370
D6A6-   AD 59 D3    LDA   $D359
D6A9-   29 70       AND   #$70
TL PRODOS 2.0.3
D69B-   60          RTS          ; TL just returns
D69C-   4D 59 D3    EOR   $D359
D69F-   F0 1C       BEQ   $D6BD
D6A1-   A9 01       LDA   #$01
D6A3-   8D 70 D3    STA   $D370
D6A6-   AD 59 D3    LDA   $D359
D6A9-   29 70       AND   #$70
XrwTot.n DOCHECK
000039E0: D0 18
000039E1: 04 60
Original PRODOS 2.0.3
D6D0-   A5 42       LDA   $42
D6D2-   C9 04       CMP   #$04
D6D4-   B0 10       BCS   $D6E6
D6D6-   A5 46       LDA   $46
D6D8-   A6 47       LDX   $47
D6DA-   8E 56 D3    STX   $D356
D6DD-   F0 09       BEQ   $D6E8
D6DF-   CA          DEX
D6E0-   D0 04       BNE   $D6E6
D6E2-   C9 18       CMP   #$18
D6E4-   90 02       BCC   $D6E8
D6E6-   38          SEC
D6E7-   60          RTS
D6E8-   18          CLC
D6E9-   60          RTS
TL PRODOS 2.0.3
D6D0-   A5 42       LDA   $42
D6D2-   C9 04       CMP   #$04
D6D4-   B0 10       BCS   $D6E6
D6D6-   A5 46       LDA   $46
D6D8-   A6 47       LDX   $47
D6DA-   8E 56 D3    STX   $D356
D6DD-   F0 09       BEQ   $D6E8
D6DF-   CA          DEX
D6E0-   18          CLC         ; TL doesn't check BLOCK number < 280, just assumes correct 1-256 blocks
D6E1-   60          RTS         ;
D6E2-   C9 18       CMP   #$18
D6E4-   90 02       BCC   $D6E8
D6E6-   38          SEC
D6E7-   60          RTS
D6E8-   18          CLC
D6E9-   60          RTS
```

#### DOS 3.3

The TLC supports DOS 3.3, and has a custom version of it both burned into the ROMs of DOS-based cartridges and will optionally format the RAM disk as DOS 3.3 as well.  The normal DOS 3.3 seek routine has been replaced with a driver that uses the same techniques and softswitches as the ProDOS Disk II code.

The DOS seek routine, for instance:

```
03A0-   86 2B       STX   $2B
03A2-   85 2A       STA   $2A
03A4-   8D 78 04    STA   $0478
03A7-   4A          LSR
03A8-   85 2E       STA   $2E
03AA-   A2 00       LDX   #$00
03AC-   86 2D       STX   $2D
03AE-   A6 2B       LDX   $2B
03B0-   D0 05       BNE   $03B7
03B2-   AD 78 04    LDA   $0478
03B5-   85 2E       STA   $2E
03B7-   4A          LSR
03B8-   4A          LSR
03B9-   4A          LSR
03BA-   4A          LSR
03BB-   9D 82 C0    STA   $C082,X
03BE-   A5 2D       LDA   $2D
03C0-   29 0F       AND   #$0F
03C2-   85 2D       STA   $2D
03C4-   A5 2E       LDA   $2E
03C6-   0A          ASL
03C7-   0A          ASL
03C8-   0A          ASL
03C9-   0A          ASL
03CA-   05 2D       ORA   $2D
03CC-   9D 81 C0    STA   $C081,X
03CF-   A9 00       LDA   #$00
03D1-   9D 80 C0    STA   $C080,X
03D4-   9D 83 C0    STA   $C083,X
03D7-   60          RTS
```