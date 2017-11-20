**Explain spaghetti programming**
Spaghetti programming refers to coding that tends to get tangled and overlapped throughout the program.
It makes a program complex and analyzing the code becomes difficult.
This usually occurs due to a lack of work experience on the developer's part.
Spaghetti code is usually referred to in conjunction with legacy code.

**How many levels deep can include files be nested?**
There is no physical limit to the number of levels you can nest files, however your compiler may run out of stack space while trying to include a very high number of nested files. This will depend on your compiler and hardware configuration.

Including nested files though should be avoided unless it is necessary. It may lead to problems if files are moved, or are referenced from other folders in the project.