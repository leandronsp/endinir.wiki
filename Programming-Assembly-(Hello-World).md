[<< Back](https://github.com/leandronsp/endinir/wiki)

[Read this](https://github.com/leandronsp/endinir/wiki/Before-going-to-programming-languages) first before going to programming languages. 

# Tutorial Assembly

Hello World in Assembly in different platforms. You can also checkout the code [here](https://github.com/leandronsp/endinir/tree/master/programming/assembly).

## Ubuntu 16.04 LTS

### Requirements

* `nasm`, the Netwide Assembler (`apt-get install nasm`)
* `ld`, the GNU Linker that creates an executable file for UNIX systems (Linux/Ubuntu already has it installed)

### Running

1. Create a file named `tutorial.asm` and put this content inside it:
```
section .text                                      
global _start ;must be declared for linker (ld)    
_start: ;tell linker entry point                   
mov edx,len ;message length                        
mov ecx,msg ;message to write                      
mov ebx,1 ;file descriptor (stdout)                
mov eax,4 ;system call number (sys_write)          
int 0x80 ;call kernel                              
mov eax,1 ;system call number (sys_exit)           
int 0x80 ;call kernel                              
section .data                                      
msg db 'hello world, engineer',0xa ;our dear string
len equ $ - msg ;length of our dear string         
```

2. Run `nasm -f elf64 tutorial.asm`. It will create the `tutorial.o` file, which is the Assembler object file
3. Run `ld -s -o tutorial tutorial.o`. It will create an executable file named `tutorial`
4. Run the executable file `./tutorial (it should print "hello world, engineer!" on the screen)`
	
## OSX Mojave 10.14.2

### Requirements

* `nasm`, the Netwide Assembler (`brew install nasm`)
* `ld`, the GNU Linker that creates an executable file for UNIX systems (OSX already has it installed)

### Running

1. Create a file named `tutorial.asm` and put this content inside it:
```
; Hello My Friend in assembly for mac
; nasm -f macho tutorial.asm
; ld -e _start -o tutorial tutorial.o
;
section     .text
 global _start                       ;must be declared for linker (ld)

_syscall:
     int     0x80            ;system call
     ret

_start:                         ;tell linker entry point

     push    dword len       ;message length
     push    dword msg       ;message to write
     push    dword 1         ;file descriptor (stdout)
     mov     eax,0x4         ;system call number (sys_write)
     call    _syscall        ;call kernel

                             ;the alternate way to call kernel:
                             ;push   eax
                             ;call   7:0

     add     esp,12          ;clean stack (3 arguments * 4)

     push    dword 0         ;exit code
     mov     eax,0x1         ;system call number (sys_exit)
     call    _syscall        ;call kernel

                             ;we do not return from sys_exit,
                             ;there's no need to clean stack
section .data

msg     db      "hello world, engineer!",0xa     ;our dear string
len     equ     $ - msg                 ;length of our dear string
```

2. Run `nasm -f macho tutorial.asm`. It will create the `tutorial.o` file, which is the Assembler object file
3. Run `ld -lSystem -e _start -o tutorial tutorial.o`. It will create an executable file named `tutorial`
4. Run the executable file `./tutorial (it should print "hello world, engineer!" on the screen)`

[<< Back](https://github.com/leandronsp/endinir/wiki)