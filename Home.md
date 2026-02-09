Welcome to the PLASM-Compiler wiki!

<a name="subject-to-change"></a>
***Note:*** *Any of the following sections marked with \* are subject to updates as features are added to the
compiler*

## Reserved Keywords[*](#subject-to-change)

(Mostly) Self-explanatory list of reserved keywords in ***PLASM***:

### `const`

There are three types of constants:

* Global Constants
* Local Constants
* External/`.asm` Constants

Currently, constants cannot be an `array` or `pointer` type[*](#subject-to-change)

**Global and Local Constant Declaration:**<br/>
All global and local constant declarations are immediately initialized with a value

```
{ Declaring a single constant }
const myConst = 1;

{ Declaring multiple constants }
const
  const1 = 1,     { numerical constant }
  const2 = $01,   { Hexadecimal/Zero Page Addr constant }
  const3 = $1FFF  { Hexadecimal Address constant }
  ;               { Constant declaration must end with ';' }
```

The compiler adds all global/local constants to a separate `.inc` file so they can be included in other
`.asm` files as needed

**External/`.asm` Constant Declaration:**
External/`.asm` constants are never initialized with a value

```
{ Declaring a single external constant }
extern const myConst;

{ Declaring multiple external constants }

{ Method 1 }
extern const myConst;
extern const myOtherConst;

{ Method 2 }
extern const myConst, myOtherConst;
```

***Note:*** *The compiler assumes any provided external identifier already exists somewhere. The target assembler
is responsible for verifying the constant variable's existence*

### `var`

### `data`

### `enum`

### `call`

### `procedure`

### `begin`

### `end`

### `if`

### `then`

### `else`

### `while`

### `do`

### `repeat`

### `until`

### `inc`

### `dec`

### `rol`

### `ror`

### `shl`

### `shr`

### `add16`

### `sub16`

### `cmp16`

### `and16`

### `or16`

### `eor16`

### `mem`

### `asm`

### `extern`

### `in`

### `ROM`

### `break`

### `exit`

### `u8`

### `u16`

### `char`

