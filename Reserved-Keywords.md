<a name="subject-to-change"></a>
***Note:*** *Any of the following sections marked with \* are subject to updates as features are added to the
compiler*

(Mostly) Self-explanatory list of reserved keywords in ***PLASM***:

## `const`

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

## Variable/Data Distinction for the `6502` Family Only

The main reason the difference between variables and data exists in ***PLASM*** is to account for the `Zero Page` when targeting `6502` platforms.
`data` is for anything that doesn't need to take up `Zero Page` space (like `arrays`), while only `var` can be pure `pointers` (to take advantage of
the `.Y` index
register). Therefore, an `array` cannot be declared inside a `var` block.

The other rationale is giving the programmer the ability to better separate what belongs in `RAM`/`ROM` for cartridge based systems and making it easy
to embed
binary/`.asm` data exported from any of the popular retro gamedev tools inside ***PLASM***.

## `var`

[//]: # (TODO: Discuss the differences between being able to initialize var/data pointers/arrays with values or not)

**Variable Declaration:**<br/>
Variables are never initialized with a value. The `array`/`pointer` type is always indexed starting at 0 with a default size of 1

```
{ Variable Types }
var byteVar;        { Declares a variable with implicit default type of unsigned byte }
var byteVar: u8;    { Declares a variable with explicit type of unsigned byte }
var byteVar: u16;   { Declares a variable with explicit type of unsigned word }
var byteVar: char;  { Declares a variable with explicit type of unsigned char (byte) }
var ptrVar[];       { Declares a pointer to any 8-bit type }
var ptrVar[]: u8;   { Declares a pointer to explicit type of unsigned byte }
var ptrVar[]: u16;  { Declares a pointer to explicit type of unsigned word }
var ptrVar[]: char; { Declares a pointer to explicit type of unsigned char (or string) }

{ Declaring Multiple Variables }
var
  var1,
  var2: u8,
  var3: u16,
  var4: char,
  ptrV1[],
  ptrV2[]: u8,
  ptrV3[]: u16,
  ptrV4: char;

{ Declaring External Variables }
extern var v1, v2[], v3: u8, v4: u16, v5:char, v6[]: u8, v7[]: u16, v8[]: char;
```

*A proper typing system with multiple data types is planned for a future version of the compiler*

## `data`

[//]: # (TODO: Discuss with Jon the differences between being able to initialize var/data pointers/arrays with values or not)

Data declarations are similar to variable declarations with a key difference regarding arrays.

**Data Declaration:**<br/>
Pointers/byte values are never initialized with a value and the `array`/`pointer` type is still always indexed starting at 0 with a default size of 1 for byte values and 2 for word values.
Arrays can optionally be initialized with the `%incbin` and `%incasm` directives and the syntax for more traditional array initialization for
non-strings is a planned feature for
the Beta version.

```
{ Declaring an Array (size in bytes) }
data myArray[];                     { Default size: 1, Default type: unsigned byte }
data myArray[10];                   { Size: 10,  Default type: unsigned byte }

data myArray[]: u8;                 { Default size: 1, Declared Type: unsigned byte }
data myArray[10]: u8;               { Size: 10,  Declared Type: unsigned byte }

data myArray[]: u16;                { Default size: 2, Declared Type: unsigned word }
data myArray[10]: u16;              { Size: 20,  Declared Type: unsigned byte }

data myArray[]: char;               { Default size: 1, Declared Type: unsigned char }
data myArray[10]: char;             { Size: 10,  Declared Type: unsigned char }
data myArray[]: char = "String";    { Default size: 7 (6 char bytes + '\0'), Declared Type: unsigned char string }

{ Initialize with `.asm`/`.bin` data (typing is optional for maximum access control) }
data
  myArray[] = %incbin:SomeBinFile.bin,
  array2[] = %incasm:SomeAsmData.asm,
  romArr[] = %incbin:File.bin in ROM    { `in ROM` tells the compiler that the data is expected to be `READ ONLY` }
;

{ External declaration }
extern data myData, myArray[], array[] in ROM, otherArray[] in ROM; 
```

*A proper typing system with multiple data types is planned for a future version of the compiler*


## `enum`

Equivalent to enumerated values in other languages, but are declared at the global level only and are limited to unsigned byte values

**Enum Declaration:**

By default, members of an `enum` start at 0 and count up, but this value can be explicitely modified at any point in the
declaration as shown below.

```
{ Declaring an Enum }
enum MyEnum:
  val1,          { Implicitly starts at 0 and counts up }
  val2,
  val3;

{ Declaring an Enum with explicit start value }
enum StartDefEnum:
  val1 = 3,      { Explicitly starts at 3 and counts up }
  val2,
  val3;

{ Declaring an Enum with explicit next value }
enum NextValEnum:
  val1,          { Implicitly starts at 0 and counts up }
  val2,
  val3 = 4,      { Explicitly sets value to 4 }
  val4,          { val4 = 5 }
  val5 = 10;     { Explicitly sets value to 10 }

```

## `call`

## `procedure`

Equivalent to functions/subroutines in other languages, procedures are blocks of code that can be called from
other parts of the program

**Procedure Declaration:**

```
{ Procedure declaration }
procedure SomeProcedure;

{ Local constant declaration }
const localConst = 1;

{ Local variable declaration } 
var localPtr[];

{ Local data declaration }
data localArray[4];

{ CODE BLOCK BEGINS HERE }
```

***Note:*** ***PLASM*** *Doesn't have any explicit syntax for declaring/passing arguments to
procedures.* ***However*** *you're free to use local/global variables/data and/or registers to pass arguments
to the procedure or return as many values as you want*

### The `main` Procedure

By default, ***PLASM*** doesn't assume there will be a `main` procedure in the file it's currently compiling in the sense most programmers are used to.

In a handwritten assembly program, the compiler's default assumption is to use the assembly code generated
by the compiler elsewhere. This makes it as easy as possible to integrate ***PLASM*** code

Currently, **there is no mechanism to change the default assumption**. I'm in the process of implementing a compiler directive to address this
limitation and automate this step. It's the top of my priority list. 

[//]: # ([See it on the Roadmap]&#40;#main-directive&#41;)

The syntax for telling the compiler to treat the current `.pl0` file [`begin ... end`](#beginend) block as the `main` procedure:

```
{ Directive }
%main(...)   { (...) -> comma seperated list of files to include in the `.asm` output file }
```


## `begin`...`end`

Contrary to other C-like languages, ***PLASM*** doesn't utilize `{...}` to organize blocks of code. Instead, the
keywords `begin`...`end` are used

[//]: # (TODO: Jon definitely double check this bc I had copilot auto populate this lol)

```
{ Single line statement (no begin...end needed) }
if v1 = v2 then
  v1 := 1
else
  v1 := 0;

{ Multi-line statement (begin...end needed) }
if v1 = v2 then
begin
  v1 := 1;
  v2 := 2
end
else
begin
  v1 := 0;
  v2 := 0
end;

{ 'main' procedure begin...end block }
begin

{ Code goes here }

end. { Note that the 'main' procedure block must be terminated by '.' }
```

## `if`...`then`...`else`

These statements work the same as they do in other languages (minus the single conditional constraint)

**`if`...`then`...`else` Examples:**

```
if v1 = v2 then
begin
  { Do something }
end
else if %CF+ then
  { Do something in one line }
else
begin
  { Do something else }
end;
```

## `while`...`do`

Works the same as a `while` loop in `C` or any other C-like language.

**`while`...`do` Example:**

```
%X := 0;
while %X < 5 do
begin
  a1[%X] := 0;
  inc %X
end;
```

## `repeat`...`until`

Works the same as a `do`...`while` loop in `C` or any other C-like language.

**`repeat`...`until` Example:**

```
%Y := 0;

repeat
 inc %Y
until %Y = 20;
```

## `inc`

## `dec`

## `rol`

## `ror`

## `shl`

## `shr`

## `add16`, `sub16`

```
{ Note that the operation performed is equivelant to: v1 := v1 (+/-) v2 }
add16 v1 v2;
sub16 v1 v2;

```

## `cmp16`

```
{ Note that the CPU flags are set as if a byte comparison was just made }
cmp16 v1 v2;

{ Example usage of flag result }
if %ZF+ then
  { Handle v1 = v2 }
else
  { Handle v1 # v2 }

```

## `and16`, `or16`, `eor16`

```
{ Note that the operation performed is equivelant to: v1 := v1 (&/|/^) v2 }
and16 v1 v2;
or16 v1 v2;
eor16 v1 v2;
```

## `mem`

***PLASM*** provides a similar concept to [`BASIC`](https://en.wikipedia.org/wiki/BASIC)'s `PEEK`/`POKE` with the `mem[]` keyword.

[//]: # (TODO: I don't have time right now, but add links to the variable and data sections at all mentions)
`mem[]` acts as a pseudo variable that allows you to treat memory like a giant `array`.
This means you can load/store ***unsigned byte*** `variables`/`data` from anywhere in memory.

## `asm`

## `extern`

## `in`

## `ROM`

## `break`

Works the same as `break` in C or any other C-like language.

**`break` Examples:**

```
%X := 0;
while %X < 5 do
begin
  if a1[%X] = 0 then
    break
  else
    inc %X
end;

%Y := 0;
repeat
  if p[%Y] = $FF then
    break
  else
    inc %Y
until %Y = 20;
```

## `exit`

Works the same as `return` in C or any other C-like language to exit a procedure early.

**`exit` Examples:**

```
%X := 0;
while %X < 5 do
begin
  if a1[%X] = 0 then
    exit
  else
    inc %X
end;

%Y := 0;
repeat
  if p[%Y] = $FF then
    exit
  else
    inc %Y
until %Y = 20;
```

## `u8`

## `u16`

## `char`

## `asm {`...`} end` (AKA Inline Assembly)

Validation of an `asm {...} end` block is completely deferred to the target assembler. ***PLASM*** doesn't
attempt to parse or validate any assembly code inlined between the `asm {...} end` blocks.

This frees you to do anything the language doesn't support, including accessing `const`/`var`/`data` from outside the
block or even from your hand written assembly code (***PLASM*** will not alter/mangle names, so you can use them 1-1).
The downside is **any assembly syntax errors won't get caught until invoking the assembler**.

```
{ Allowed }
asm {
  ldx #$00
  sty $0200
} end

{ Allowed }
asm
{
  ldx #$00
  sty $0200
}
end

{ Not Allowed (inline assembly code must start on a new line) }
asm { rts } end
```


