# Basic Commands

A step-by-step use of some of the most used GDB commands will be made. For this we will use the following code:

```
; to create the object file:
; nasm -f elf64 -g gdb_example.asm -o gdb_example.o
; to create the executable:
; ld gdb_example.o -o gdb_example

        segment .data
a       dd      4   
b       dd      4.4 
c       dw      1,2 
e       db      "hello world",10,0
f       equ     $-e 

        segment .bss
g       resb    1   
h       resw    10  
i       resq    100 

        segment .text
        global _start

_start:
    
        mov     rax, 1
        mov     rdi, 1
        mov     rsi, e
        mov     rdx, f
        syscall
    
        mov     rax, 60
        mov     rdi, 0
        syscall
```

Before running the debugger, you must be sure that you have set the **-g** option when creating the object file. Although it is mentioned in the file header you are reminded that it should be as follows:

```
$ nasm -f elf64 -g gdb_example.asm -o gdb_example.o
$ ld gdb_example.o -o gdb_example
```

To run the debugger with our example program you must execute the following command:

`$ gdb gdb_example`

After executing the command you should have in the terminal a result **similar** to the following:

```
GNU gdb (Ubuntu 8.1-0ubuntu3) 8.1.0.20180409-git
Copyright (C) 2018 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
<http://www.gnu.org/software/gdb/documentation/>.
For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from ejemplo_gdb...done.
(gdb) 
```
* To keep track of executed commands:

`(gdb) set trace-commands on`

* To save the outputs of the executed commands in an output file:

`(gdb) set logging file commands.txt`

* To start logging results:

`(gdb) set logging on`

* Setting a breakpoint in the code:

`(gdb) break _start`

You should see an output similar to the following:

`Breakpoint 1 at 0x4000b0`

This command in general must indicate the break instruction and the label at which you want to pause. There can be more than one breakpoint. You can also set a breakpoint by indicating the line number. In case of assembler, it must be a line of the .text segment. From now on the command and its output will be shown in the same snippet, for example:

```
(gdb) b 23
Breakpoint 2 at 0x4000ba: file gdb_example.asm, line 23.

(gdb) b 24
Breakpoint 3 at 0x4000c4: file gdb_example.asm, line 24.
```

* To view breakpoint information:

```
(gdb) info break
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0x00000000004000b0 <_start>
2       breakpoint     keep y   0x00000000004000ba gdb_example.asm:23
3       breakpoint     keep y   0x00000000004000c4 gdb_example.asm:24
```

* To delete a breakpoint:

`(gdb) delete 2 3`

It is sufficient to indicate the breakpoint number after the delete command. Then, we can verify that they have been deleted by executing the info break command again. 

```
(gdb) info break
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0x00000000004000b0 <_start>
```

* Start running the code:

```
(gdb) r
Starting program: /home/ubuntu/Documents/stefano.sosac/learning-gdb/example/gdb_example 

Breakpoint 1, 0x00000000004000b0 in _start ()
```

If breakpoints have been set, the program will run until the first breakpoint, otherwise it will run the whole program.

* To set the flavor of the syntax:

`(gdb) set disassembly-flavor intel`

This command will allow to observe the output of the disassembly with the Intel syntax. By default, the At&T syntax is used.

* To show the disassembly:

```
(gdb) disassemble
Dump of assembler code for function _start:
=> 0x00000000004000b0 <+0>:     mov    eax,0x1
   0x00000000004000b5 <+5>:     mov    edi,0x1
   0x00000000004000ba <+10>:    movabs rsi,0x6000e4
   0x00000000004000c4 <+20>:    mov    edx,0xd
   0x00000000004000c9 <+25>:    syscall 
   0x00000000004000cb <+27>:    mov    eax,0x3c
   0x00000000004000d0 <+32>:    mov    edi,0x0
   0x00000000004000d5 <+37>:    syscall 
End of assembler dump.
```

Displays the assembled code and its place in memory for each instruction. The arrow indicates the instruction in which it is located and has not yet been executed.

* To show variables:

```
(gdb) info variables
All defined variables:

Non-debugging symbols:
0x00000000006000d8  a
0x00000000006000dc  b
0x00000000006000e0  c
0x00000000006000e4  e
0x00000000006000f1  __bss_start
0x00000000006000f1  _edata
0x00000000006000f4  g
0x00000000006000f5  h
0x0000000000600109  i
0x0000000000600430  _end
```

Displays the variables contained in the .data segment and the .bss segment as well as their memory locations.

* Next instruction:

To **execute** the following instruction:

`(gdb) nexti`

To **see** the following instruction:

`(gdb) x/i $pc`

## Commands related to registers

* To show the information of general purpose registers:

```
(gdb) info registers
rax            0x0      0
rbx            0x0      0
rcx            0x0      0
rdx            0x0      0
rsi            0x0      0
rdi            0x0      0
rbp            0x0      0x0
rsp            0x7fffffffdfc0   0x7fffffffdfc0
r8             0x0      0
r9             0x0      0
r10            0x0      0
r11            0x0      0
r12            0x0      0
r13            0x0      0
r14            0x0      0
r15            0x0      0
rip            0x4000b0 0x4000b0 <_start>
eflags         0x202    [ IF ]
cs             0x33     51
ss             0x2b     43
ds             0x0      0
es             0x0      0
fs             0x0      0
gs             0x0      0
```

* To show the information of a specific register

```
(gdb) info registers rax
rax            0x0      0
```

With this command gdb displays the value of the rax register content in hexadecimal and decimal. You can also use **r** instead of **registers**:

```
(gdb) info r rax
rax            0x0      0
```

* To show the information of a specific list of registers:

```
(gdb) info r rax eax ax ah al
rax            0x0      0
eax            0x0      0
ax             0x0      0
ah             0x0      0
al             0x0      0
(gdb) info r rax rbx rcx
rax            0x0      0
rbx            0x0      0
rcx            0x0      0
```

* To show the information of all registers:

`(gdb) info all-registers`

* To have a better formatted output:

`(gdb) set print pretty on`

* To show the information of the SIMD registers:

```
(gdb) p $xmm0
$2 = {
  v4_float = {0, 0, 0, 0}, 
  v2_double = {0, 0}, 
  v16_int8 = {0 <repeats 16 times>}, 
  v8_int16 = {0, 0, 0, 0, 0, 0, 0, 0}, 
  v4_int32 = {0, 0, 0, 0}, 
  v2_int64 = {0, 0}, 
  uint128 = 0
}
(gdb) p $xmm2
$4 = {
  v4_float = {9.14767638e-41, 0, 0, 0}, 
  v2_double = {3.2252605360516574e-319, 0}, 
  v16_int8 = {0, -1, 0 <repeats 14 times>}, 
  v8_int16 = {-256, 0, 0, 0, 0, 0, 0, 0}, 
  v4_int32 = {65280, 0, 0, 0}, 
  v2_int64 = {65280, 0}, 
  uint128 = 65280
}
```

## Commands to show values of memory elements

The syntax for the `print` command is `print expression` or `print/format expression` where format is a letter that defines the format of the data to be displayed. The formats to choose from can be any of the following:

| letter |     format     |
|:------:|:--------------:|
|    d   |     decimal    |
|    x   |   hexadecimal  |
|    u   |    unsigned    |
|    f   | floating point |
|    i   |   instruction  |
|    c   |      char      |
|    s   |     string     |
|    a   |     address    |
|    t   |     binary     |

When using the `print` command on a variable, it is **advisable** to indicate the appropriate data type to display the correct result.

```
(gdb) print a
'a' has unknown type; cast it to its declared type
(gdb) print &a
$11 = (<data variable, no debug info> *) 0x6000d8 <a>
(gdb) print (char) a
$12 = 4 '\004'
(gdb) print (short) a
$13 = 4
(gdb) print (int) a
$14 = 4
(gdb) print (long) a
$15 = 4651317696007241732
(gdb) print (float) b
$16 = 4.4000001
(gdb) print (double) b
$17 = 2.7813688936711431e-309
(gdb) print/x a
'a' has unknown type; cast it to its declared type
(gdb) print/x (int) a
$18 = 0x4
(gdb) print/s (char) e
$19 = 104 'h'
(gdb) print/s (char*) e
$20 = 0x6f77206f6c6c6568 <error: Cannot access memory at address 0x6f77206f6c6c6568>
(gdb) print/s (char) &e
$21 = -28 '\344'
(gdb) print/s (char*) &e
$22 = 0x6000e4 <e> "hello world\n"
```

## Commands to examinate memory positions

The syntax of the command to examine is `x/qfs` address where `q` is the number of elements to examine, `f` is the format, and `s` is the size of each element. The sizes to choose from can be some of the following:

| letter |    size   | number of bytes |
|:------:|:---------:|:---------------:|
|    b   |    byte   |        1        |
|    h   | half word |        2        |
|    w   |    word   |        4        |
|    g   |   giant   |        8        |

```
(gdb) x/1dw &a
0x6000d8 <a>:   4
(gdb) x/1db &a
0x6000d8 <a>:   4
(gdb) x/1dw &a
0x6000d8 <a>:   4
(gdb) x/1fg &b
0x6000dc <b>:   2.7813688936711431e-309
(gdb) x/1fw &b
0x6000dc <b>:   4.4000001
(gdb) x/2xh &c
0x6000e0 <c>:   0x0001  0x0002
(gdb) x/10cb &e
0x6000e4 <e>:   104 'h' 101 'e' 108 'l' 108 'l' 111 'o' 32 ' '  119 'w' 111 'o'
0x6000ec:       114 'r' 108 'l'
(gdb) x/s &e
0x6000e4 <e>:   "hello world\n"
```

## Hooks and custom commands

The gdb debugger will allow you to create hooks, that is how you call a sequence of commands that will be anchored to the command that is indicated at the time of its definition. The hooks can be before and after the command of interest. As an example, a hook will be made for the echo command.

The hook for the previous stage:

```
(gdb) define hook-echo
Type commands for definition of "hook-echo".
End with a line saying just "end".
>echo <<<---
>end
```

The hook for the subsequent stage:

```
(gdb) define hookpost-echo
Type commands for definition of "hookpost-echo".
End with a line saying just "end".
>echo --->>>\n
>end
```

Now, when using the echo command, the following effects are obtained:

```
(gdb) echo Hello World
<<<---Hello World--->>>
(gdb) echo GDB is cool
<<<---GDB is cool--->>>
```
The gdb debugger also allows you to create custom commands, for example, to create a greeting command we use the reserved word `define`.

```
(gdb) define greet
Type commands for definition of "greet".
End with a line saying just "end".
>printf "Hello\n"
>end
```

Now we can use the expression `greet` as if it were a command:

```
(gdb) greet
Hello
```
