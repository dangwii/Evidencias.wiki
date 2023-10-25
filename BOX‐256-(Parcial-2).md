# SOLUCIONES BOX-256
***
## Big Square

> MOV 022 @80 000  
MOV 030 @C0 000  
PIX @80 001 000  
ADD @80 *C0 @80  
ADD @81 001 @81  
JGR 00B @81 -8C  
MOV 000 @81 000  
ADD @C0 001 @C0  
JMP @08 000 000  
000 000 000 000  
000 000 000 000  
000 000 000 000  
001 010 -01 -10  

![](https://i.ibb.co/j82bhvT/big-square.png)
***

## Big Square II

> PIX @44 002 000  
ADD *34 @44 @44  
JEQ 01E @44 @28  
JEQ 0EE @44 @28  
JEQ 0E1 @44 @28  
JEQ 021 @44 @28  
JEQ 02D @44 @28  
JEQ 0DD @44 @28  
JEQ 0D2 @44 @28  
JMP @00 000 000  
ADD 001 @34 @34  
JMP @00 000 000  
000 000 000 000  
038 000 000 000  
001 010 -01 -10  
001 010 -01 -10  
000 000 000 000  
011 000 000 000  

![](https://i.ibb.co/r0z31Nb/big-square-2.png)
***
## Checkboard

> PIX @24 @25 000  
ADD 001 @24 @24  
FLP @25 @26 000  
ADD 001 @27 @27  
JGR 010 @27 @27  
MOV 000 @27 000  
FLP @25 @26 000  
JMP @00 000 000  
000 000 000 000  
000 002 003 000  

![](https://i.ibb.co/qjSS3QZ/checkboard.png)
***
## Checkboard II

> PIX @30 @31 000  
ADD 001 @30 @30  
ADD 001 @33 @33  
JGR 002 @33 @00  
FLP @31 @32 000  
MOV 000 @33 000  
ADD 001 @34 @34  
JGR 010 @34 @00  
FLP @31 @32 000  
MOV 000 @34 000  
JMP @00 000 000  
000 000 000 000  
000 001 00C 000  
000 000 000 000   

![](https://i.ibb.co/V93Z52X/checkboard-ii.png)

***
## Four Square

> MOV 004 @0F 001  
ADD @0D 001 @0D  
ADD @11 -10 @11  
PIX 02F @12 000  
PIX 040 008 000  
SUB @0F 001 @0F  
JGR @0F 000 @04  
FLP @06 @0A 001  
MOV 003 @0F 001  
JGR 080 @0A @04  
ADD @0D 070 @0D  
ADD @11 081 @11  
ADD @12 001 @12  
JMP @00 000 000  

![](https://i.ibb.co/QXnVqmM/foursquare.png)

***

## Four Square II

> PIX @44 @45 000  
ADD 001 @44 @44  
ADD 001 @46 @46  
JGR @3C @46 @00  
ADD 008 @44 @44  
MOV 000 @46 000  
ADD 001 @47 @47  
JGR @3C @47 @00  
MOV 000 @47 000  
ADD @3C @44 @44  
DIV @3C 002 @3C  
ADD 001 @45 @45  
ADD @3C @12 @12  
JMP @00 000 000  
000 000 000 000  
008 000 000 000  
000 000 000 000  
000 008 000 000  

![](https://i.ibb.co/T4BKBn7/foursquare-ii.png)


***

## Carpet



