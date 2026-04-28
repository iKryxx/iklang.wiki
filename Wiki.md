# Wiki

## List of operants:

### `OP_PUSH_INT` 
Pushes a signed 64-bit integer onto the stack:
```
1
2
3
4
5
; stack = [1, 2, 3, 4, 5]
```

### `OP_PLUS`
Pops two elements off the stack, adds them and pushes the result back:
```
1 1
+
; stack = [2]
```

### `OP_MINUS`
Pops two elements off the stack, subtracts them and pushes the result back:
```
5 2
-
; stack = [3]
```

### `OP_STAR`
Pops two elements off the stack, multiplies them and pushes the result back:
```
4 2
*
; stack = [8]
```

### `OP_SLASH`
Pops two elements off the stack, divides them and pushes the result back:
```
51 17
/
; stack = [3]
```

### `OP_EQUALS`
Pops two elements off the stack, compares them and pushes 1 if they are equal, 0 if otherwise:
```
2 2 =
2 0 =
0 2 =
; stack = [1, 0, 0]
```

### `OP_GREATER`
Pops two elements off the stack, compares them and pushes 1 if the first is greater than the second, 0 if otherwise:
```
2 2 >
2 0 >
0 2 >
; stack = [0, 1, 0]
```

### `OP_GREATER_EQUALS`
Pops two elements off the stack, compares them and pushes 1 if the first is greater than or equal to the second, 0 if otherwise:
```
2 2 >=
2 0 >=
0 2 >=
; stack = [1, 1, 0]
```

### `OP_LESS`
Pops two elements off the stack, compares them and pushes 1 if the first is less than the second, 0 if otherwise:
```
2 2 <
2 0 <
0 2 <
; stack = [0, 0, 1]
```

### `OP_LESS_EQUALS`
Pops two elements off the stack, compares them and pushes 1 if the first is less than or equal to the second, 0 if otherwise:
```
2 2 <=
2 0 <=
0 2 <=
; stack = [1, 0, 1]
```

### `OP_NOT`
Pops one elements off the stack, compares it to zero and pushes 1 if it's equal, 0 if otherwise:
```
2 !
0 !
; stack = [0, 1]
```

### `OP_NOT_EQUALS`
Pops two elements off the stack, compares them and pushes 1 if the first is not equal to the second, 0 if otherwise:
```
2 2 !=
2 0 !=
0 2 !=
; stack = [0, 1, 1]
```

### `OP_DUMP`
Pops one item off the stack and dumps it to `stdout`:
```
1
2
3
dump
; >> 3
; stack [1, 2]
```

### `OP_DUP`
Pops one item off the stack and pushes it back twice:
```
1 dup
; stack = [1, 1]
```

### `OP_IF`, `OP_ELSE`, `OP_END`
Executes a block if the item on the top of the stack is non-zero and jumps to the next `OP_ELSE` or `OP_END` operator if otherwise.
```
1 1 =
if
    1
end

1 2 =
if
    2
else
    3
end
; stack = [1, 3]
```