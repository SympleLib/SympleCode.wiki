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
Any type, _(ex: **void**, **int**, **bool**, etc)_.

### `name`:
Name of the function, call this anything you like.

### `arguments`:
Listed as `type` `name` seperated by a `,`.

### `modifiers`:
_(flags)_, Can change format, visibility, etc; _(ex: **symplecall**, **ccall**, **static**, etc)_.

### `body`:
Steps to execute while running function.