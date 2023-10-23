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
