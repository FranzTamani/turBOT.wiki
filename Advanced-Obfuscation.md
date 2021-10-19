# Payload Formatting 
You can write your own payload. However, there are a few rules to follow when writing a payload for BOT.
Each payload should be designed with a main method to call. This can be treated as the entry point to the program. 

The formatting of the payload is demonstrated with the help of [HelloWorldinject.s](https://github.com/FranzTamani/turBOT/blob/main/CLI/payloads/HelloWorldInject.s) payload.
```asm
hello:      
    .asciz "Hello World\n"
    helloLen = .- hello
HelloWorldInject:
    mov rax, 1
    mov rdi, 1
    lea rsi, [hello + rip]
    mov rdx, helloLen
    syscall
    ret

```


* A `HelloWorldInject` label and the `hello` symbol can be noticed. `HelloWorldInject` acts as this payload’s ‘main method’, as it is self-contained. It is the highest level of functionality for this payload, and ends with a ret (Return) statement. 
It is important to note that the `hello` symbol is defined before the payload as it is used in `HelloWorldInject`. This is part of ensuring the payload is self-contained, as it cannot reliably access anything outside of its own scope.

* It is then crucial to name the ‘main method’ in a certain manner. As seen in the above example `HelloWorldInject` label is the same as the filename (minus its extension), this is a requirement of BOT as BOT in its standard modes knows how to call the main method of the payload (note: this requirement can be side-stepped in the custom injection mode. More on this later).

* Another critical thing about the payloads is that they need to be GNU Assembler (GAS)-syntax compliant. Specifically, they need to be something that GAS can compile with the `.intel_syntax noprefix` assembler directive. This directive is introduced by 'DDisasm' and primarily changes two things about GAS-syntax assembly. Firstly, registers and symbols are referenced without the `$` prefix (i.e. `rax` instead of `$rax`); and that the assembly uses intel syntax, most notably in the parameter order (i.e. `mov [dest], [source]` instead of AT&T’s `mov [source], [dest]`).
Additionally, it is important to ensure that the assembly written is position-independent code (PIC). This is important because it helps ensure that the code will work reliably. To give a simplistic outline of PIC, we are trying to ensure that this code can be executed from anywhere in memory. Given that most things in assembly are constant at compile-time, this means that we have to be very careful, especially about jumps. As such, the line `lea rsi, [hello + rip]` is an example of “rip-relative addressing”, a technique in assembly where the addresses are defined relative to the register `rip`. In this particular instruction it can be observed that we are using rip-relative addressing in combination with the 'lea’ (load effective address) instruction to move the value of the ‘hello’ symbol into the `rsi` register. While this is more complicated than the non-PIC alternative `mov rsi, hello`, it ensures that no matter where the program is loaded into memory, it will work and not cause a segmentation fault.

* Finally, the last critical aspect to injecting assembly with BOT is that a label cannot be used twice. This applies not only within each payload, but across all payloads as well as the assembly in the resulting assembly file. This in turn means that it is recommended that you don’t use any of the same label/symbols between payload files and you must not use any labels or symbols likely to be defined in the assembly of the executables you are disassembling, such as `main`.

# Custom Injection
## Standard Injection
BOT currently supports 2 insertion modes as briefly explained [here](https://github.com/FranzTamani/turBOT/wiki/Modules-details#insertion), they are 
### 1. Lazy Mode:
A simplistic, scattershot approach to ensure widespread compatibility with DDisasm’s output. The “lazy” mode adds a call to the injected payload(s) immediately after the entry point of the program, as this is static and always-present in DDisasm’s output. 
### 2. No Call Mode:
This mode injects calls to the payload(s) after every `ret` statement in the assembly. This has the effect of drastically increasing the amount of calls injected, but they are injected in sections of code that is uncallable. This is done to ensure that the injected code can’t ruin the functionality of other aspects of the assembly. These are the only ways we can inject code into an unknown assembly file and ensure correct functionality, as injecting anywhere else can impact the assembly code in unpredictable ways. (For example, an early injection method was to inject calls to the payload before every `ret` statement, but this had the effect of destroying the exit code of the original program and replacing it with a value unintentionally introduced by the injected code).


## Custom Injection
In order to make custom injection, one needs to have a complete understanding of the structure of the program(s) being disassembled. There are 2 ways custom injection can be carried out 
### 1. Manual insertion:

This is achieved by running BOT with the `-D` flag then editing the resulting disassembly manually and finally passing it back to BOT with the `-R` flag to reassemble it. 

### 2. Custom Insertion: 
This method supports providing a `sed` script that will be executed on the supplied/resulting assembly. `sed` is the tool BOT uses under the hood to perform the assembly insertions, and if the expected disassembly output of the supplied executable(s) is well understood, providing your own `sed` script will give you a fine grain of control over how assembly is injected into the program.

To demonstrate this, let us analyze a `sed` script that represents the injection of `HelloWorldInject.s` under the “lazy” mode.
```
3r path/to/HelloWorldInject.s
/^main:/a call HelloWorldInject
```
* The first line uses `3r` to specify to `sed` to add the contents of the following file (`HelloWorldInject.s`, in this case) after the third line. 
* The second line uses `/^main:/a` to specify to `sed` to add the following text `call HelloWorldInject` after any line that matches the pattern `^main:`, meaning any line starting with `main:`.
* Altogether, we can observe how the lazy insertion method works, it inserts the payload after line 3 (Which is guaranteed to be a safe place to inject to because the first three lines are introduced by DDisasm regardless of the executable and includes the `.intel_syntax noprefix` line), then injects a call to the method from the payload after the `main` label is declared, ensuring that it is called first thing when the program executes.

As observed, using `sed`, if we have a complete understanding of the disassembly we are injecting into, we could inject anything anywhere. Additionally, as previously alluded to, using this method also forgoes the requirement for the payload file (assuming you still use a payload approach like above) being named the same as the main function of that payload, as you write the `call` line yourself and could call anything. Alternatively, you could even just insert a file of continuous instructions exactly where you wish to have them without needing to segment them off as a payload.


# A brief on DDisasm’s output
While there are a lot of aspects of the disassembly result from DDisasm that can vary depending on the executable disassembled, there are a few constants that are introduced by DDisasm and knowing them can help in writing payloads or a generalised injection method.
* To begin with, as mentioned earlier, DDisasm will always include the assembler directive `.intel_syntax noprefix`, this means that you can be sure that any assembly produced by DDisasm will be in Intel syntax assembly, and that anything you inject must also be in Intel syntax.
* In addition, all assembly produced by DDisasm will use assembler directives and be in syntax that is GAS-compliant. This means that you know you will only see and have access to instructions and assembler directives that GAS supports.
* Furthermore, because DDisasm creates Intel GAS-syntax assembly, the entry point to the program is always going to be a method labelled ‘main:’, this means two things: firstly, you will always know where the entry point to the program is; and secondly, you can’t inject a ‘main:’ label (therefore changing the entry point) without also renaming the existing ‘main:’ label added by DDisasm.
* Finally, the last constant identified by our team introduced by DDisasm is that there will always be `.text`, `.data`, and `.bss` sections defined (in that order) within the assembly, this can help you understand where to place assembly, as well as that you can’t define these sections yourself.


# Limitations
*There are some limitations that need to be kept in mind when obfuscating with BOT. 
* Firstly, certain assembly instructions (for example, 'WBINVD') are privileged and can only be run in `ring 0` (by the kernel). so, given that BOT is designed to inject into userland programs, some assembly instructions will be unavailable and will cause segfaults (Segmentation faults) if used.
* Secondly, the current limitation of BOT is that it is unable to handle packed executables. This is an issue introduced by DDisasm where it is unable to successfully disassemble packed executables as it can’t make it relocatable and can’t otherwise understand them. At the time of writing, our team understands that DDisasm is the best in its field in terms of producing reassemblable disassembly, so until further progress is made with regards to disassembly techniques, this is an unavoidable issue.


