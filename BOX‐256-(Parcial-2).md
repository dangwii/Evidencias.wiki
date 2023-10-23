# SOLUCIONES BOX-256
***
## Big Square

MOV 022 @80 000  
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

PIX @44 002 000  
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

PIX @24 @25 000  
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
