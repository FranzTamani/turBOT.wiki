Summary of solution

## - Description  
Binary Obfuscation Tool or BOT is a CLI tool that allows users to add non-functional noise/payload to a Linux x86 ELF binary without changing its functionality. The target audience for this tool are cyber security researchers and developers.

## - Functionality   
The primary goal of BOT is to add a payload to obfuscate a Linux x86 binary, thereby changing the signature of the file but ensuring the functionality of the application is intact. In order to achieve this BOT is broken down into 3 distinct modules. These modules are executed sequentially to achieve the desired result.    
1. The Disassembly module, uses DDisasm to disassemble the x86 EFL binary into assembly code that is translated into GAS syntax. The output is such that it can be easily relocatable, modifiable and reassemble. 
2. The Insertion/Obfuscation module begins by strips the resulting binary and removes the details that identify the binary as PIE or Non-PIE. Next, a PIC assembly is injected into the disassembled binary. 
3. The reassembly module, uses GNU assembler to reassemble the obfuscated disassembly. Once reassembly is completed, the signature of the ELF binary is changed and ensuring the functionality is unaltered.  


## - Potential use cases

## Process flow diagram 

![image](https://user-images.githubusercontent.com/83341237/134801474-112989da-1328-4db8-96cf-ed7a4752a1f7.png)

