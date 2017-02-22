## 16 bit Instructions

Because the Z80 is an 8 bit processor, special considerations must be taken when dealing with 16 bit values, such as memory addresses.  To illustrate these conventions, I will be using the `HL` register pair, which is mostly used for general 16 bit computations.  Take the following assembly instruction as an example.

 ``
LD HL,1980
 ``

If we were to assemble this simple instruction to Z80 machine code we would get the following.

``
21 bc 07
``

21 is the Z80 opcode for loading the `HL` register with a 16 bit constant (1980 in our assembly example).