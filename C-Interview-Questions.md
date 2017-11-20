**What do you mean by sequential access file?**

A sequential access file is one where data in the file is saved in sequential order. One piece of data is added after another.

If you want to access a particular piece of data, every piece of data, from the start of the file, has to be read in order until the piece you are looking for is found.

**Explain Zero-based addressing**

With arrays, a subscript is used to access an element. With zero-based addressing, the subscript of the first element is zero instead of one.

**Are bit fields portable?**

No. Different architectures, and different operating systems use words of different sizes. A computer program written for one system may not compile and run as expected on another system.

**Explain high-order and low-order bytes**

The numbers in a computer system are written from left to right, with the digits on the left being the most significant and the digits on the right being the least significant. This applies to all numbers, decimal, binary and any other formats.

In a 16-bit word, the 8 bits on the right are called the least significant bits, or the low-order byte. Changing the value of these bits has the least effect on the value of the number represented. The 8 bits on the left are called the high-order byte as they are the most significant bits.

**What are the different types of endless loops?**

There are two types of endless loops:
1. A loop that is intentionally designed to run forever until a condition inside the loop is met. Once the condition has been met, the code will break out of the loop.
2. A loop condition that is written in error, causing the loop to run forever.
Endless loops are sometimes called infinite loops.

**Why are all header files not declared in every C program?**
Declaring all header files in every program would lead to an increase in overall file size and load of the program.
The choice of header files that you want to declare depends on the commands and functions you want to use.
Each header file contains different commands and functions.

**Which one would you prefer - a macro or a function?**
Macros are expanded inline. The pre-processor will replace the call to the macro, with the actual code defined by the macro. This means there is no overhead in using a macro.
Using a macro in multiple places, can lead to larger binary file which takes longer to load and is slower to execute.
Macros are usually small, and the syntax used to define larger, multi-line macros can make the code harder to manager.
The choice of macros is determined by the requirements for speed or program size. If there are lots of small, repeated code sections then a macro would be the better choice. If the program requires a large number of unique code lines, then a function is preferred.

**What is a break statement?**
A break statement is found in the body of loop and is used to break out of the loop. This passes control to the statement immediately following the body of the loop.

**Differentiate between the = and == symbols**
The '=' symbol is used to assign a value to a given variable. The '==' symbol is a relational operator, that is used to compare two values.

**What are actual arguments?**
Some functions are created to perform an action on values. In order to use these functions in different places, it is necessary to supply values. These values that are passed into the function are called actual arguments.

**What is a newline escape sequence?**
A newline escape sequence is usually indicated by "\n" on Windows machines, and sometimes by "\n\r" on other systems.
This inserts a new line in output data.

**What are pre-processor directives?"
Pre-processor directives are placed at the beginning of a C program. They begin with a '#' symbol.
This is where library files are specified, and macros are defined.

**What are compound statements?**
Compound statements are made up of two or more program statements which are executed together.
Curly brackets ("{", "}") are placed before and after compound statements.
They are usually used while handling conditions.

**Is it possible to pass an entire structure to functions?**


## Debugging

**How does placing some code lines between the comment symbol help in debugging code?**
~This description needs to be reviewed~
Placing comment symbols /* */ around code isolates code that the coder believes might be causing the errors in the program without deleting it.
If the code is correct, the comments can be removed without needing to retype the code.
IF the code is wrong, you can just remove it.

## Memory Allocation
**What are the different dynamic allocation memory techniques?**
The process of allocating memory at run time is called dynamic memory allocation. This memory is allocated from a region of memory called the heap. Various functions can be used to allow memory, such as malloc(), calloc() and realloc().
* **malloc()**: This function allocates memory dynamically. eg. byte* ptr = (byte*)malloc(1000); The pointer returned must be typecast to ensure it is used correctly. The allocated memory is not automatically set to zero or predefined values and will contain unknown values.
* **calloc()**: The calloc() function is used to allocate multiple blocks of memory. eg. int *ptr = (int*)calloc(4, sizeof(int)). This allocates 4 blocks of memory, each block is the size of an integer. Data in each block is set to zero.
* **realloc()**: Used to increase or decrease the memory previously allocated by either malloc() or calloc(). The memory that was previously allocated is not destroyed. eg. ptr = (int*)realloc(ptr, 2000);. The first parameter is a pointer to the block of memory that was previously allocated by malloc() or calloc(). The second argument is the new size of the memory block.

**What is the different between malloc() and calloc()?**
* calloc() takes two parameters, the number of blocks and the size of each block, while malloc() takes one, the size of the block.
* Memory allocated by calloc() is initialized to zero while memory allocated by malloc() contains garbage.

**How will you free the memory that is allocated at run time?**
The dynamically allocated memory is not automatically released and will exist until the program is terminated. It is the programmer's responsibility to free the memory when it is no longer in use. The free() function is used to release the memory that is allocated at run time. eg free(ptr);