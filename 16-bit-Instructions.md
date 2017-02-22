## 16 bit Instructions
_(Note: When talking about numbers outside of code blocks, hexadecimal numbers will be prefixed with 0x while decimal numbers will suffixed with d)_

Because the Z80 is an 8 bit processor, special considerations must be taken when dealing with 16 bit values, such as memory addresses.  To illustrate these conventions, I will be using the `HL` register pair, which is mostly used for general 16 bit computations.  Take the following assembly instruction as an example. 

 ```
LD HL,1980
 ```

If we were to assemble this simple instruction to Z80 machine code we would get the following.

```
21 bc 07
```

0x21 is the Z80 opcode for loading the `HL` register with a 16 bit constant (1980d in our assembly example).  What follows this opcode is the 16 bit constant we wish to load, which the assembler has converted into two 8 bit hexadecimal values for us.  If you do the conversion, you will see that the 16 bit number 0xBC07 is 48135d .  What's going on here,  according to our assembly, we expect the decimal value of 1980d.  This is due to the endianness of the processor.  The Z80, like modern Intel processors, is little endian.  Endianness has to do with how the processor expects large numbers to be ordered in memory.  In the case of little endian, the least significant digits are lower in memory than more significant digits.  When the processor executes the 0x21 opcode, it will fetch the next byte in memory and store it in the `L` register and store the byte after that in the `H` register.  So our `HL` pair ends up with the value 0x07BC which we can see is 1980d.