## Hashing

**What is hashing? Describe in brief**
Hashing is a technique where search time is independent of the number of items or elements, greatly reducing the time to search for items. A hash function is used to generate an address from a key. This address is then used as an address index into an array.
When choosing a hash function, one needs to consider:
* Speed and how easy it is to compute the hash
* It should generate a hash that has a low risk of collisions

**What are different techniques for hash functions?**
- *Truncation method*: The simplest method for computing an address from a key. The address takes the form of a part of the key. This method is relative fast, and simple, but there is a high chance of a collision.
- *Midsquare method*: Here the key is squared and some digits from the middle of this square are taken as the address.
- *Folding Method*: The key is divided into different parts where the length of each part is the same as that of the required address, except possibly the last part. These parts are then summed and the least significant bytes are used as the key.

- *Division Method*: Also known as the modulo-division method. The key is divided by the table size and the remainder is taken as the address of the hash table. In this method, the risk of collisions is reduced if the table size is chosen to be a prime number.

**What are the different methods of collision resolution in hashing?**
A collision occurs whenever a key is mapped to an address that is already occupied. Collision resolution provides an alternate place in a hash table where this key can be placed. Collision resolution can be classified as:
1. Open Addressing (Closed hashing)
    A. Linear Probing
    B. Quadratic Probing
    C. Double Hashing
2. Separate Chaining (Open hashing)

**Describe Linear Probing**
If an address is given by a hash function and is already occupied, the key will be inserted in the next empty position in the hash table.

## Trees

**Describe the following terms in a tree**
A. *Level*: The level of any node is defined as the distance of that node from the root. The level of the root node is always zero.
B. *Height*: The height of a tree is also known as the depth. The height of the root node is one, while the height of the tree is equal to one more than the largest level of the tree. 
C. *Degree*: The degree of a node is the number of children for that node. The degree of a tree is the maximum degree of a node of the tree.

**Describe a binary tree and its properties**
A binary tree is a tree where each node can have a maximum of 2 two children.
Its properties are:
* The maximum number of nodes on any level *i* is 2<sup>i</sup> where i >= 0.
* The maximum number of nodes possible in a binary tree of height *h* is 2<sup>h</sup>-1.
* The minimum number of nods possible in a binary tree of height *h* is *h*.
* If a binary tree contains n nodes then its maximum possible height is *n* and minimum height possible is log<sub>2</sub>(n+1).
* If n is the total number of nodes and e is the total number of edges, then e = n - 1. The tree must be a non-empty binary tree.
* If n<sub>0</sub> is the number of nodes with no child and n<sub>2</sub> is the number of nodes with 2 children, then n<sub>0</sub> = n<sub>2</sub>+1.

**What is the difference between a full binary tree and a complete binary tree.**
A binary tree is called a full binary tree if all the levels have a maximum number of nodes. A full binary tree of height *h* has (2<sup>h</sup>-1) nodes.
In a complete binary tree has all the levels have a maximum number of nodes except possibly the last level.
The minimum number of nodes in a complete binary tree is 2<sup>h-1</sup> and the maximum number of nodes possible is 2<sup>h</sup>-1, where *h* is the height of the binary tree.

**Explain an Extended Binary Tree**
A binary tree can be converted to an extended binary tree by adding special nodes, called external nodes, to leaf nodes and nodes that have only one child. An extended binary tree is also called a 2-tree because all nodes have two children.
The extended binary tree is a strict binary tree, which means each node has either 0 or 2 children. The path length of any node is the number of edges traversed from the that node to the root. The internal path length of a binary tree is the sum of path lengths of all internal nodes and external path length of a binary tree is the sum of path lengths of all external nodes.

**Describe an AVL tree, or height-balanced binary search tree**
An AVL tree is a Binary Search Tree (BST) there the difference in the height of the left and right subtrees of any node can at most be one. This difference in height between the left and right subtrees of a node is called the balance factor. In AVL trees, the possible values of the balance factor are -1, 0 and 1.

## Stacks

**What are different applications of a Stack?**
Some of the applications of a stack are:
* Store the list of arguments in a function call.
* Store the list of functions that are called at run-time in the order in which they are called.
* Reverse the order of data, ie a string.
* Checking the validity of an expression containing nested parenthesis.
* Conversion of infix expressions to postfix.

**How will you check the validity of an expression containing nested parenthesis?**
The expression will be valid if it satisfies the following two conditions:
* The total number of left parenthesis should equal the number of right parenthesis.
* For every right parenthesis, there should be a matching left parenthesis at the same level.
These conditions can be verified using a stack:
1. Create an empty stack.
2. Scan the symbols of the expression from left to right.
3. If the symbol is a left parenthesis the push it on to the stack.
4. If the symbol is a right parenthesis:
    A. If the stack is empty, then the expression is invalid because there is no matching left parenthesis.
    B. If the stack is not empty, pop an element from the stack. If the popped element is not a left parenthesis then the expression is invalid.
5. After scanning all symbols in the expression, if the stack is empty then the expression is valid, otherwise the expression is invalid because there are more left parenthesis than right parenthesis.