The ARM processor in a Raspberry Pi has 16 integer registers and 32 floating point registers.

##Integers registers:

|r0 | r1 | r2 | r3 | r4 | r5 | r6 | r7 | r8 | r9 | r10 | r11 | r12 | r13 | r14 | r15|
|---|--- |--- |--- |--- |--- |--- |--- |--- |--- |---  |---  |---  |---  |---  |--- |
|   |    |    |    |    |    |    |    |    |    |     |     |     |     |     | PC |

Each one can hold 32 bits (4 bytes)


##How compile

```
 as -o first.o first.s
 gcc -o first first.o
 ./first ; echo $?
```

For checking out the assembly code of *.c file:

```gcc -S helloworld.c``` -> it will create a helloworld.s with the assembly

##Sections

- .data

- .text

##gdb
- ```gdb --args ./store01``` debug specific executable
- ```start``` -> run up to main (execute the .data section)
- ```disassemble``` as well ```disas``` assembler dump
- ```info registers r0 r1 r2 r3``` show the information of the registers
- ```p myvar1``` print a variable
- ```p &myvar1``` print the address
- ```p $r0 = 2``` modify one register
- ```stepi``` run one step
- ```continue``` run to the end



##flags

- N (Negative) -> result negative
- Z (Zero) -> Zero.
- C (Carry) -> Addition that overflow 32 bits or a subtraction a - b where a > b. 
- V (oVerflow) -> Value can't be represented in 32 bits