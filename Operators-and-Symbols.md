<a name="subject-to-change"></a>
***Note:*** *Any of the following sections marked with \* are subject to updates as features are added to the
compiler*

*Some symbols might be different from what you're used to in other languages*

[//]: # (TODO: Ideally add links to each section at all mentions)
List of other symbols used in ***PLASM***:

## `.`

## `$`

## `#`

## `@`

## `{` `}`

### Comments

Comments in ***PLASM*** begin with `{` and are terminated by `}`:

```
{ This is a comment }
{This is another comment}

{ 
  This is a
  multi-line
  comment 
}
```

## `[` `]`

## `+`

## `-`

## `|`

## `^`

## `=`

## `<`

## `>`

### Comparison/Conditional Operators: `=`, `#`, `<`, `>`, `%CF-`, `%CF+`, `%VF-`, `%VF+`, `%ZF-`, `%ZF+`, `%NF-`, `%NF+`

***PLASM*** supports the following ***unsigned byte*** comparison operators:

```
{ unsigned byte/char/enum values }
v1 = v2  { Tests equality }
v1 # v2  { Tests inequality }
v1 < v2  { <=, >= will be added to Beta }
v1 > v2

%CF-     { Carry Flag Clear }
%CF+     { Carry Flag Set }
%VF-     { Overflow Flag Clear }
%VF+     { Overflow Flag Set }
%ZF-     { Zero Flag Clear }
%ZF+     { Zero Flag Set }
%NF-     { Negative Flag Clear }
%NF+     { Negative Flag Set }
```

## `?`

## `:`

## `;`

### The Semicolon (`;`) in ***PLASM*** vs `C`

In `C`, the semicolon (`;`) is considered a statement _terminator_.

In ***PLASM***, the semi-color (`;`) is a statement _separator_.
It's used to tell where one statement ends and another begins.

## `::`

## `:=`

### Assignments

The `:=` symbol acts as the assignment operator for ***PLASM***.

**Valid Assignments:**

```
{ Variable assignment (unsigned byte) }

v1 := 1;               { Assign a constant value }
v1 := HexConst;
v1 := NumConst;
v1 := MyEnum::Mem1;    { Assign an enum value }

v1 := v2;        { Assign the value of one variable to another }
v1 := mem[$10];  { Assign the value of a memory location }
v1 := p1[];      { Assign dereferenced pointer value }
v1 := p1[%Y];    { Offsets p1 by the contents of the Y register and assigns value of dereferenced pointer }
v1 := a1[0];     { Assigns the value of the first element in array }
v1 := a1[];      { Implicitly assigns the value of the first element in array }
v1 := a1[i];     { Assigns the value of element in array indexed by variable `i` }


{ Variable assignment (unsigned word) }

v1 := 1;         { Assign a constant value }
v1 := 256;
v1 := Hex8Const;
v1 := Hex16Const;
v1 := NumConst;

v1 := v2;        { Assign the value of unsigned word variable to unsigned word variable }
v1 := p1[];      { Assign dereferenced unsigned word pointer value  }
v1 := a1[0];     { Assigns the value of the first element in unsigned word array }
v1 := a1[];      { Implicitly assigns the value of the first element in unsigned word array }
v1 := a1[i];     { Assigns the value of element in unsigned word array indexed by variable `i` }

   
{ Pointer assignment (Same as unsigned byte variable with these additions) }

p1[] := v1;                { Assigns unsigned byte variable to dereferenced unsigned byte pointer }
p1[] := MyEnum::Mem1;      { Assigns enum value to dereferenced unsigned byte pointer }
p1 := @v1;                 { Assign address of unsigned byte variable to unsigned byte pointer }
p1 := AddrConst;           { Same as above but with constant }


{ Pointer assignment (Same as unsigned word variable with these additions) }

p1[] := v1;       { Assigns unsigned word variable to dereferenced unsigned word pointer }
p1 := @v1;        { Assign address of unsigned word variable to unsigned word pointer }
p1 := AddrConst;  { Same as above but with constant }


{ Array assignment (Same as unsigned byte variable with these additions) }

a1[] := v1;      { First element of unsigned byte array assigned unsigned byte variable value }
a1[%X] := v1;    { Array element of type unsigned byte indexed by %X assigned unsigned byte variable value }
a1[i] := v1;     { Array element of type unsigned byte indexed by unsigned byte variable `i` assigned unsigned byte variable value }


{ Array assignment (Same as unsigned word variable with these additions) }

a1[] := v1;      { First element of unsigned word array assigned unsigned word variable value }
a1[i] := v1;     { Array element of type unsigned word indexed by unsigned byte variable `i` assigned unsigned word variable value }


{ Memory assignment (same as unsigned byte variable, with two variations) }

{ NOTE: ONLY u8/char/enum VALUES ARE ASSIGNABLE }
mem[AddrConst] := 1;            { Uses cont as address }
mem[$1000] := v1;               { Uses hard coded value as address }
mem[$1000] := MyEnum::Mem1;     { Uses hard coded value as address }


{ Register Assignment (unsigned byte only) }

%A := 1;
%A := v1;
%A := p1[];
%A := %X;
%A := %Y;

%X := 1;
%X := p1[%Y];
%X := %A;


{ Setting Carry Flag }

%CF := 1;
%CF := 0;
```

### Results Of Arithmetic/Bitwise Logic Operations

#### Unsigned Byte/Char/Enum Values

***PLASM*** only supports the native bitwise/mathematical operations of the CPU.
For the `6502`, this means only the `addition`, `subtraction`, logical `AND`/`OR`/`EOR`, `shift`/`rotate`
`left`/`right`, and `increment`/`decrement` expressions are supported.

The `addition`, `subtraction`, and logical `AND`/`OR`/`EOR` are strictly **binary operations**

The `shift`/`rotate`, `left`/`right`, and `increment`/`decrement` are strictly **unary operations**

#### Binary Operation Examples
&ensp;`addition`, `subtraction`, `AND`/`OR`/`EOR`

```
{ These are expressions allowed }
v1 := v2 + v3;        
%A := v1 - v2;         { +=, -= will be added to Beta version }
%X := v1 & 1;          { Bitwise Logical AND }
v1 := p1[%Y] | p2[%Y]; { Bitwise Logical OR }
%Y := v1 ^ v2;         { Bitwise Logical EOR }

{ These are not }
v1 := v2 + v3 + v4;
v1 := v2 & v3 + v4;
```

#### Unary Operation Examples
&ensp;`shift`/`rotate`, `left`/`right`, `increment`/`decrement`

```
{ This is how to use the unary operators for unsigned byte values }
inc v1;
dec v1;
shl v1;
shr v1;
rol v1;
ror v1;

{ This is also valid }
shl %A;
shr %A;
rol %A;
ror %A;

{ Note: On the vanilla `6502`, there's no `inc A` instruction }
inc %X;
dec %X;
inc %Y;
dec %Y;
```

#### Unsigned Word Values

***PLASM*** has limited support for arithmetic/logical bitwise expressions for unsigned word values.
There's no difference between using the `shift`/`rotate` `left`/`right` and `increment`/`decrement`
operators with unsigned word values and unsigned byte values.

Unsigned word bitwise `and`/`or`/`not`, comparison, and addition/subtraction is implemented with several keywords
with limitations to the operands you can choose.

A full combination of valid operands is demonstrated in `test2.pl0`

### Procedure Calls

```
{ Allowed }

call SomeProcedure;

{ Not Allowed }

v1 := SomeProcedure;
v1 := call SomeProcedure;
```

Any input/output to procedures must be handled manually. It's not possible to assign the result of a procedure call to a `variable`/`data`.

#### Using `goto` For Procedure Tail Call

[//]: # (TODO: add link (https://www.nesdev.org/wiki/6502_assembly_optimisations#Avoid_a_jsr_+_rts_chain))

It's possible to substitute `goto` for `call` to tell the compiler you want to perform a tail call. This also
helps the compiler optimize the program size by omitting `rts` or `bxx`/`jmp` assembly instructions when applicable.

```
{ The following is an example of where the compiler can omit an `rts` instruction }

procedure MyProc;
var v1, v2;
begin
  if v1 = v2 then
    goto SomeProcedure
end;
```

## Register/Flag Access

***PLASM*** allows access to registers/flags as pseudo-variables inside statements or expressions.

### `6502` Registers/Flags `%A`, `%X`, `%Y`, `%CF`, `%ZF`, `%VF`, `%NF`

* Accumulator (A) Register: `%A
* X Index (X) Register: `%X`
* Y Index (Y) Register: `%Y`
* Negative (N) Flag: `%NF`
* Overflow (V) Flag: `%VF`
* Zero (Z) Flag: `%ZF`
* Carry (C) Flag: `%CF`

***Note:*** *The compiler only recognizes `6502` registers. As more processors are added to the back
end, the compiler will recognize registers based on the target CPU*
