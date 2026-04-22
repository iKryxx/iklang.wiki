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