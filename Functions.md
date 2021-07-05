### Overview

Functions are a set of instructions you run. They can range from just printing text to the console to creating entire simulations. Each function has a return value, name, and parameters. Functions are used for executing code from a library or just repeating a block of code several times instead of copying and pasting the same code over and over.

### Declaring a Function

Functions are declared with the return type (see [types](Types)), followed by the name then [arguments](Function-Arguments) surrounded by parenthesis `()`, followed by [function modifiers](Function-Modifiers), then the code they run surrounded by braces `{}`, and don't forget the semicolon `;`.

For instance declaring a function that would print text to the console could be laid out as so:
```c
void PrintText(char* text)
{
    puts(text);
}
```

### Calling Functions

To call a function, you just write the name of the function followed by the [arguments](Function%20Arguments) surrounded by parenthesis `()`. For instance, calling the `PrintText` function from earlier would be as so:
```c
PrintText("Hello, world!");
```

### Function Hints

Function hints are hints to the compiler that a function exists; this is useful for when your using from a library, or another source file. For example, if you wanted to use the `PrintText` from earlier in another file, you would use a function hint:
```c
extern void PrintText(char* text);
```
Then you are free to call the function, otherwise the compiler will give you an error.

You can also declare function hints with the external keyword `external`.

### Function Pointers

What the how are function pointers? Well first you should get an understanding of [pointers](Pointers).

With that knowledge in mind, a function pointer is just a pointer to a function. Function pointers can be used to in event managing, and calling functions at runtime. To get a pointer to a function is similar to declaring a normal but instead you put the signature of the function; an example of getting a function pointer of the `PrintText` function from above, is as follows:
```c
@PrintText(char*);
```