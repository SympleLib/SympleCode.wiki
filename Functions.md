# Usage
Calling a function is very simple:
`name` **(** `arguments` **);**

## Example

`puts("Hello, world!");`

## Reference

### `name`:
Name of the function you are calling.

### `arguments`:
Arguments your passing to the function.

# Declaration

Functions are laid out as they would in any typical language:

`return_type` `name` **(** `arguments` **)** `modifiers`

**{**
    
`body`

**};**

## Example

```
void PrintName(string name) ccall
{
    printf(name);
};
```

## Reference

### `return_type`:
See [Types](./Types).

### `name`:
Name of the function, call this anything you like.

### `arguments`:
Listed as `type` `name` seperated by a `,`.

### `modifiers`:
See [Function Modifiers](./Function%20Modifiers).

### `body`:
Steps to execute while running function.