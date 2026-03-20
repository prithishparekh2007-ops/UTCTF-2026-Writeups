# Hour of Joy

## The Challenge
> This program is very friendly. It just wants to say hello. Nothing suspicious going on here at all. Download the binary and run it locally.  
> — Garv (@GarvK07 on discord)

We are given a Linux binary file called `vuln`.

## Procedure

First, I open WSL and checked the file type. It was a binary file, so first I experimented with basic tools like strings, exiftool, etc. to check if I could get the flag directly. But none of those methods seemed to work, so I decided to investigate the file further using GDB or radare2.

**Step 1: Open the binary in GDB**
```
gdb ./vuln
```
**Step 2: Look at the functions**
```
(gdb) info functions
```
Upon seeing the list of the functions, I saw a function named print_flag. I decided to investigate that further since it seemed that mostly that function would give me the flag.

**Step 3: Pause the program**
```gdb
(gdb) break main
(gdb) run
```
This sets a breakpoint at the main function and starts the program. It pauses execution right at the beginning so that I could check the running of various functions.

**Step 4: Calling the function**
First, I directly tried to run the hidden function
```gdb
(gdb) call print_flag()
```
But GDB threw an error: `'print_flag' has unknown return type; cast the call to its declared return type.`

To fix this, I just had to tell GDB to cast it as a void function (meaning it doesn't return a specific variable type). I updated my command to:
```gdb
(gdb) call (void)print_flag()
```
The call worked, and the flag was printed.

## Flag
utflag{f0rm4t_str1ng_l34k3d}
