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

#TASK 2 -  Putting the shell string in the memory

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

![image](https://github.com/udayk01/Secure_Coding/assets/52235763/0bed7480-c3df-4608-8eec-be9d38e2af8b)

We create printenv.c and compile using  **gcc -32 -g printenv.c -o printenv**

-m32 because vulnerable program **retlib** is a 32-bit program, hence the address of **MYSHELL** env variable should also correspond to a 32-bit program.

-g used to en able the debugging symbols for GDB
   
![image](https://github.com/udayk01/Secure_Coding/assets/52235763/58de99da-a2ff-4896-b352-1218b156135e)

Since we disabled Address Space Randomization executing the same program multiple times gives the same result
