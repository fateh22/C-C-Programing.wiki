A variable is a name of the memory location. It is used to store data. Its value can be changed, and it can be reused many times.

**Syntax**
```
type variable_list;  
```
**Example**

```
int a;  
float b;  
char c;  

int a=10,b=20;//declaring 2 variable of integer type  
float f=20.8;  
char c='A';  
```

**Rules for defining variables**
* A variable can have alphabets, digits, and underscore.
* A variable name can start with the alphabet, and underscore only. It can't start with a digit.
* No whitespace is allowed within the variable name.
* A variable name must not be any reserved word or keyword, e.g. int, float, etc.

**Valid variable names:**
```
int a;  
int _ab;  
int a30;  
```
**Invalid variable names:**

```
int 2;  
int a b;  
int long;  
```
### Types of Variables in C
There are many types of variables in c:

1. local variable
1. global variable
1. static variable
1. automatic variable
1. external variable

### Local Variable
A variable that is declared inside the function or block is called a local variable.

It must be declared at the start of the block.
```
void function1(){  
int x=10;//local variable  
}  
```
You must have to initialize the local variable before it is used.

### Global Variable
A variable that is declared outside the function or block is called a global variable. Any function can change the value of the global variable. It is available to all the functions.

It must be declared at the start of the block.
```
int value=20;//global variable  
void function1(){  
int x=10;//local variable  
}  
```

### Static Variable
A variable that is declared with the static keyword is called static variable.

It retains its value between multiple function calls.
```
void function1(){  
int x=10;//local variable  
static int y=10;//static variable  
x=x+1;  
y=y+1;  
printf("%d,%d",x,y);  
}  
```
If you call this function many times, the local variable will print the same value for each function call.
**Example:** 11,11,11 and so on. But the static variable will print the incremented value in each function call, e.g. 11, 12, 13 and so on.

### Automatic Variable
All variables in C that are declared inside the block, are automatic variables by default. We can explicitly declare an automatic variable using **auto keyword**.
```
void main(){  
int x=10;//local variable (also automatic)  
auto int y=20;//automatic variable  
}  
```

### External Variable
We can share a variable in multiple C source files by using an external variable. To declare an external variable, you need to use **extern keyword**.

**myfile.h**
```
extern int x=10;//external variable (also global)  
```

**program1.c**
```
#include "myfile.h"  
#include <stdio.h>  
void printValue(){  
    printf("Global variable: %d", global_variable);  
}
```  

