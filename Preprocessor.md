## Preprocessor Support

gsc-tool includes a preprocessor(currently only for Infinity Ward games).

It supports the following statements:

```
#DEFINE
#UNDEF
#IF
#ELSE
#ELIF
#IFDEF
#IFNDEF
#ENDIF
#INLINE
```

## #DEFINE

#Define supports plain names(#DEFINE DEBUG), objects(#DEFINE DEBUG true), and function macros.

## #UNDEF

Undefines a macro(#UNDEF DEBUG).

## #IF, #ELSE, #ELIF, #IFDEF, #IFNDEF, #ENDIF

Used to evaluate plain and/or object macros.

#IF and #ELIF support the following operators:

```?:, &&, ||, |, ^, &, <<, >>, ==, !=, <=, >=, <, >, *, /, +, %, -, !, ~```

and the following types:

```true, false, ints, floats```

## #INLINE

Allows the preprocessor to import macros from a .gsh file(#inline maps\mp\gamelogic;).

## Further Reading

https://learn.microsoft.com/en-us/cpp/preprocessor/preprocessor-directives?view=msvc-170
