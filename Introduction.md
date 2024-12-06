## Foreword

BMS is a simple statically typed language that borrows elements mostly from C and Rust.
This language exists solely to document bit manipulation operations, so it is intentionally
limited in many ways.
For example, operator associativity doesn't exist because expressions must be nested in
parentheses whenever there would be some ambiguity.

BMS can be used to generate more-or-less equivalent code in other languages.
This is also the motivation for developing a language for this document.
Other languages have their own features and oddities that make them difficult to automatically
translate.


### Example

```js
// Define a function named "reverse".
// This function has a parameter "x" of type "Uint(N)".
// Uint(N) is an unsigned integer with N bits.
// N is a generic constant, so the function is like a template which works for any it size.
// This function returns a Uint(N).
function reverse(x: Uint(N)) -> Uint(N)
  requires true // requires-clause for preconditions (optional, just here for demonstration).
{
    // Copy x into a variable so we can do some modifications.
    let normal = x;
    // Define a local variable of type of type Uint(N), with value zero.
    let reversed: Uint(N) = 0;
    // Defined a local variable fo type Int, with value zero.
    let i: Int = 0;
    // Loop as long as i is less than N.
    while i < N {
        // Assign result to result, bit-shifted to the left by one.
        reversed = reversed << 1;
        // Assign result to result, bitwise-ORed with the bitwise AND of x and 1.
        reversed = reversed | (normal & 1);
        // Assign x to x, (logically) right-shifted by one.
        normal = normal >> 1;
        // Assign i to i, incremented.
        i = i + 1;
    }
    // The result of the function is the current value of result.
    return reversed;
}
```

## Programs

BMS programs contain a sequence of one of the following:

- Comments (can appear anywhere, and won't be mentioned in the rest of this documentation).
- Functions definitions (`function ...`)
- Constants (`const ...`)

## Types

Any value, variable, and constant has a type, which is one of
`Void`, `Bool`, `Int`, or `Uint(N)` where `N` is some constant expression.

### `Void`

`Void` is a type with only only value, namely `Void`.
Values of type `Void` can only be obtained as the result of calling a function returning `Void`
and communicate that the returned value of the function is irrelevant to the caller:

```rust
// this function only tests something, but has no result
function assert_positive(x: Int) -> Void {
    assert(x >= 0);
    // return statement can be omitted when the return type is Void
}
```

### `Bool`

There are two values of type `Bool`: `true` and `false`.
Such values can be used as the condition of if statements and loops:
```rust
let a = true;
let b = false;
let c = a || b; // c is true

if c {
    // do something conditionally
}
```

It is also possible to obtain a `Bool` by combining other `Bools` through `&&`, `||`, `==`, and other operators.

### `Int`

`Int` simultaneously represents infinite precision integers and minimal precision integers, ... it's a bit paradoxical.
You can think of it as an "unspecified precision" integer.
During constant evaluation and in the compiler's internal analysis,
a very large type is used to hold values of `Int`.

However, during conversion to languages like C, it is mapped onto the language's "natural integer type",
which could be `int` in the case of C.
Therefore, it shouldn't be relied on that `Int` has unlimited precision.
As long as all values of `Int` are known or constant, it can be treated as quasi-infinite.
If they are unknown, they should only be used for very small integers, such as loop indices.
For example:
```rust
function awoo(x: Uint(32)) -> Uint(32) {
    // bad: i could be mapped onto int in C,
    // and int is only required to be at least 16-bit
    let i: Int = 3000000;
    return x * i;
}
```

### `Uint(N)`

`Uint(N)` (where `N` is some constant expression of type `Int`)
is an unsigned integer type.
All arithmetic operations between values of type `Uint(N)` are performed modulo `2^N`,
exactly as it works in typical languages like C or Rust which support unsigned integers.

## Literals

Values either come from function inputs, or stem from literals one way or the other.
`Bool` values can be `true` or `false`.
`Int` can be defined using any integer literal:
- `0b101010` for binary literals.
- `073` for octal literals. (notice the leading zero)
- `123` for decimal literals.
- `0xff` for hexadecimal literals.

All integer literals are implicitly of type `Int`.

## Type conversions

`Int` can be implicitly converted to `Uint`.
However, it is *erroneous* to convert an `Int` to a `Uint` if the result cannot be represented
in the destination.
For example:
```js
const x = 1000;
const big: Uint(16) = x; // OK
const small: Uint(8) = x; // erroneous
```
If the BMS interpreter spots such an erroneous conversion, it halts.


## Variables and constants

Constants can be of the following form:
```js
const x = EXPRESSION;
const x: TYPE = EXPRESSION;
```
Variables can be defined like constants, just with `let` instead of `const`.
Unlike constants, variables can be re-assigned to a different value,
and they aren't required to be known prior to evaluation.

`const` means that the declared object is a constant, i.e. its value must be known
prior to the evaluation of the function.

Furthermore, variables can be left uninitialized:
```js
let x: Int;
x = 1; // assign later
```
Reading the value of a variable that has not been initialized is *erroneous*.

Here are some more examples:
```js
const x = N / 2; // OK, x depends on generic parameter
const x: Uint(32) = 0; // OK, y is initialized by a literal
let y = /* ... */;
const z = y;    // error: z must be initialized by a constant expression
```

## Assignments

Variables (but not parameters) can be assigned using the syntax
```js
x = /* expression */;
```
Multi-assignments are **not allowed** (`x = y = ...`).

#### Functions

The main unit of interest is a function.
A function takes some amount of inputs and produces one output as a result.

### Parameters and return types

```js
function f(x: Int, y: Bool) -> Bool // ...
```
This function takes two inputs `x` and `y` of types `Int` and `Bool` respectively.
It returns a value of type `Bool`.

The values of function parameters can be accessed within the function body.
However, parameters cannot be assigned.

**Rationale:** Not every language has mutable function parameters by default, which makes the
act of assigning them possibly surprising.

### Bit-generic functions

If a parameter has type `Uint` where the width of the integer is an identifier that is not yet
defined, the function is bit-generic:
```js
const M = 8;
// not bit-generic because M is a constant
function f(x: Uint(M)) -> Void // ...

// bit-generic because N is not yet defined
function g(x: Uint(N)) -> Void
```
`N` can be used as a constant expression within the function.

Most functions in this document are bit-generic.
By substituting the bit-generic parameter for a concrete constant,
non-generic code in other languages can be generated.

**Rationale:** Bit-generic functions are necessary to express operations for any bit width.
This is the minimum degree of generics that the language needs.

### Requires-clauses

A function can have a requires-clause to document constraints.
These constraints are preconditions which must be met for a function to be called.

```js
function f(x: Uint(N)) -> Uint(N)
  requires is_power_of_two(N)
{ /* ... */ }
```

**Rationale:** A lot of algorithms only work for bit-widths of powers of two, and a standardized
way of constraining them is convenient.

## Expressions

To actually perform computations, you need expressions.
For example:
```js
let x = a + 1;
```
Expressions in BMS are extremely limited so as to not surprise the reader.
Almost all operators from C are supported, however:
- There are no pointers, so there is no address-of or indirection.
- Operators cannot be chained. For example, `10 + 20 + 30` is ill-formed and must be written as
  `(10 + 20) + 30`.
  Therefore, there is no associativity and there is no precedence between different binary
  or unary operators.
- There is no compound assignment or increment (`++x`, `x += 1`, etc.).
  The only way to change the value of a variable is to use an assignment.
- Assignments are not expressions, i.e. `x + (y = 0)` is illegal.
- There is no comma operator.

**Rationale:** Every language has its own quirks when it comes to precedence, the specific
operators supported, etc.
BMS must be easily understood, and this very basic form is a common subset found in all modern
languages.

Furthermore, certain operators can only be applied to values of certain types:
- Bitwise operators can only be applied to `Uint`.
- Logical operators (`not`, `or`, `and`) can only be applied to `Bool`.
  There is no type coercion like in C, i.e. `if 0` is not the same as `if false`.

**Rationale:** Each language has its own quirks when it comes to mixed-sign comparisons,
type coercions, etc.
It is important to prevent any confusion by making the behavior explicit.

### If-expressions

Most languages have some form of conditional operator.
In BMS, a Python-style form is used:
```js
// BMS
let x = a if /* condition */ else b;
// C
int x = /* condition */ ? a : b;
// Rust
let x = if /* condition */ { a } else { b };
```

**Rationale:** The syntax is concise and can be nicely pronounced in English.
Since the condition is sandwiched between two keywords, there is also no confusion as to
precedence.
By comparison, C's `1 + 0 ? a : b` could be either `a` or `b` depending on the precedence of `?:`
in relation to `+`. 

### Nesting and chaining if-expressions

If-expressions can be chained, but not nested:
```js
let x = a if a_condition // OK
   else b if b_condition
   else c;

let y = a if true if /* condition */ else false else b; // not allowed
```

Using parentheses, it is still possible to write:
```js
let x = a if (true if /* condition */ else false) else b;
```
A parenthesized expression can be used instead of `a` or `b` as well.