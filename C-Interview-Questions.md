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
