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

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/3a615f11-db03-48a3-b11a-91c1335ce057)

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/889c0a1a-6332-4427-8ec3-cfe41659de65)

 
 