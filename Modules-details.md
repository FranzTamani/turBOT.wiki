The solution contains three distinct modules; Disassembly, Insertion, and Reassembly

## Disassembly 

The Disassembly module takes a given x86 ELF binary, and uses the Ddisasm library to disassemble down to GAS (Gnu Assembler Syntax), part of the GNU toolchain. You can read more here: [https://en.wikipedia.org/wiki/GNU_Assembler](https://en.wikipedia.org/wiki/GNU_Assembler)

Example usage:
```sh
turbot -D ./binary.o ./disassembled.s
```
***

## Insertion
The insertion stage currently supports two modes, `lazy` and `no call`. Lazy insertion will push code right to the top of the executable, and as such the payload will be executed as soon as the program is started.  No call insertion will insert the payload after a function call, which renders it functionally useless as it will never be executed, but this can be helpful in modifying the SHA256 hash of the output . 

Example usage:
```sh
turbot -O -p ./payload.s -m lazy ./assembly.s ./modified-assembly.s
```
***

## Reassembly
Reassembly calls GCC and recompiles the modified binary back to a usable executable. 

Example usage: 
```sh
turbot -R ./assembly.s ./output-binary.o
```