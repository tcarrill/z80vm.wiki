Welcome to the z80vm wiki!

## Virtual Machine Structure
The virtual machine is defined as a struct.  Its member variables represent the primitives of the machine (its registers) and its memory.  The memory is simply a char array of length 65,536, which is the max addressable by a 16-bit address bus.
Below is the struct definition.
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