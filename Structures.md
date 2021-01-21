### Overview

Structures are custom user-defined types. A structure is a data structure (hence the name structure), that is composed of other types. Those types it stores can be referred to as fields.

### Declaring a Structure

First you must write the structure keyword `structure` followed by the name of the structure and all the structures fields surrounded by braces `{}`, don't forget your trusty semicolon `;`.
```c
structure Person
{
    char* Name;
    int Age;

    int Coolness;
};
```

### Using Structures

Declaring a [variable](Variables) with the [type](Types) of the structure is as simple as putting the name of the structure as the type. An example of declaring a variable of type `Person` (from above) is as so:
```c
Person teddy = Person { "Teddy", 12, 9999 };
```

### Accessing Fields

Structures are useless if you can't access there fields 