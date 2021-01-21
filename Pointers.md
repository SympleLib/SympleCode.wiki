### Overview

Memory is an important part of programming, it allows you store data. But how can you can access memory? Say hello to pointers! Pointers are, as the name implies, an object that points to a specific place in memory.

Pointers can be used for storing an array of data (see [lists](Lists)), or for [type punning](Type%20Punning).

### Declaring Pointers
Declaring a pointer is easy, just put an asterisk `*` after a type. For instance, if you want a pointer to point to an integer, you would declare like so: `int*`. As you can see pointers are a type in this language.

To get a pointer from another variable is also simple, just put an at `@` before the variable name. For example, if you want a pointer to a variable named `jake`, just write `@jake`.

To allocate a pointer from memory, you can use the `malloc` function from the c standard library, just make sure to include `libc/memory.sy`. Also, when you do that be sure to free the memory.

### Using Pointers
A pointer is useless if you can't do anything with the memory, so that is where dereferencing comes in. You can do that by putting an ampersand `&` before the pointer.

Another way to dereference a pointer is by giving it an offset (determined by the size of the type it is pointing to). An example of getting the fifth element of a pointer called `myPointer` is `myPointer[5]`.