Welcome to the z80vm wiki!

## Basic Virtual Machine Structure
The virtual machine is defined as a struct.  Its member variables represent the primitives of the machine (its registers) and its memory.  The memory is simply a char array of length 65,536, which is the max addressable by a 16-bit address bus.
Below is the struct definition which can be found in the z80.h file.
```c
#define MEM_SIZE 65536

typedef struct VM {
	unsigned short ix;
	unsigned short iy;
	unsigned short sp;
	unsigned short pc;
	unsigned char r[8];
	unsigned char memory[MEM_SIZE];
} VM; 
```
The Z80 has eight 8-bit general purpose registers represented by the `unsigned char r[8]` array.  These can be indexed more conveniently using the constants `A`, `B`, `C`, `D`, `E`, `F`, `H`, and `L`.  These registers can be paired in the following manner to allow for four 16-bit registers. `AF`, `BC`, `DE`, and `HL`.  When paired in this way one register acts as the high byte (most significant) and the other as the low byte (least significant) of a 16-bit number.  Using `BC` as an example, `B` will contain the high byte and `C` will contain the low byte ([more info here](https://github.com/tcarrill/z80vm/wiki/16-bit-Instructions)).  The special purpose registers `ix`, `iy`, `sp`, and `pc` deal with memory addresses and are typed as `unsigned short` accordingly.