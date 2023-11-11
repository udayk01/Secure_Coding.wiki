K P Uday Krishna

CB.SC.P2CYS23012

# Environment setup
##  1- Address Space Randomization.

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/b2f359a1-a34b-4010-a520-68ee47029e9d)

##  2- The StackGuard Protection Scheme. 

The GCC compiler implements a security mechanism called "Stack Guard" to prevent buffer overflows. In the presence of this protection, buffer overflow will not work. You can disable this protection if you compile the program using the -fno-stack-protector switch. For example, to compile a program example.c with Stack Guard disabled, you may use the following command

```
gcc -fno-stack-protector example.c
```

## 3- Non-Executable Stack.

Ubuntu used to allow executable stacks, but this has now changed: the binary images of programs (and shared libraries) must declare whether they require executable stacks or not, i.e., they need to mark a field in the program header. Kernel or dynamic linker uses this marking to decide whether to make the stack of this running program executable or non-executable. This marking is done automatically by the recent versions of gcc, and by default, the stack is set to be non-executable. To change that, use the following option when compiling programs:

```
gcc -z execstack -o test test.c

gcc -z noexecstack -o test test.c
```

# TASK 1 - Finding out the Addresses of libc Functions

Extract the zip file and run make

we can see retlib.c copiled to root owned Set-UID program retlib

We create a badfile using **touch badfile** command, and start the GDB in quiet mode

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/c59864dd-7c59-4bd1-b8b2-c50fc56b360e)

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/39a06251-e17c-416a-a955-248ebcb93e1d)

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/f151deae-a42a-4f85-b241-599ae85d2bde)

# TASK 2 -  Putting the shell string in the memory

We create an environment variable MYSHELL

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/c60ac392-28a3-4aa1-8d52-5d10c5711ed7)

```
void main(){ 
  char* shell = (char *) getenv("MYSHELL"); 
  if (shell) 
    printf("%x\n", (unsigned int)shell); 
}
```
On compiling and running the above program, we get the address of /bin/sh.

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/807d95d8-f77c-4a4c-a460-d3b83c7efa9b)

We create printenv.c and compile using  **gcc -32 -g printenv.c -o printenv**

-m32 because vulnerable program **retlib** is a 32-bit program, hence the address of **MYSHELL** env variable should also correspond to a 32-bit program.

-g used to en able the debugging symbols for GDB

Since we disabled Address Space Randomization executing the same program multiple times gives the same result

# TASK 3 - Launching the attack

system - 0xf7e0b370

exit - 0xf7dfded0

env var address - 0xffffd3b8

We open gdb using command **gdb -wq retlib_dbg**

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/fb19acbb-22e4-4923-a1bf-973d7db906c9)

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/ca64c834-4f43-4f3c-9680-d3330f4b7d79)

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/fbbf5f14-b921-476a-9b37-4817ccfa4086)

Position of EBP pointer is obtained. We use this as the start of the attacker code, and increment 4 bytes to place each of the required system calls sand the appropriate arguments.

``` 
gedit exploit.py 
```

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/df36b741-ef08-4386-9940-3d48c446860d)

After editing the **exploit.py**, we construct the badfile sand execute the **./retlib** program.

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/6f198275-a0b6-4c5c-8b1d-de8570d1a3a2)

## Attack variation 1

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/42c58826-fd0c-40ac-aa4e-10421d4ed49d)

When the address of the **exit** function is commented from the badfile, we can observe that when the program is terminating, a segmentation fault happened, because the Return Address of the next program was not available

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/c2b6d791-3afa-45cc-958f-66775b780d5d)

## Attack variation 2




