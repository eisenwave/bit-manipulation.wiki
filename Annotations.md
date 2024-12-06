# Annotations

Generating code has certain limitations when it comes to expressiveness.
Furthermore, there are many minor properties that the user would want to verify about their code,
but which don't deserve a full language feature.

BMS solves these issues with *annotations*, which are attached to other language constructs.
For example:
```rust
@immutable // applies to following variable declaration
let x = 0;
x = 1; // error, x is marked immutable
```

Annotations can optionally be provided with arguments,
which may be named or provided sequentially.

## Variable control

### `@immutable`

`@immutable` marks a variable as immutable.

**Applies to:** Variables.

**Parameters:** None.

#### Example

```rust
@immutable // applies to following variable declaration
let x = 0;
x = 1; // error, x is marked immutable
```

### `@inline` (on variables and constants)

`@inline` replaces usages of variables and constants with their value.
This transformation only takes place when a variable's or constant's value is known at the point where its value is accessed.

Furthermore, if inlining eliminates all uses of a variable, the variable itself is not emitted.

**Applies to:** Variables and constants.

**Parameters:** None.

#### Example

```rust
// @inline
let x = 10;
let y = x * x;
// @inline
let z = y * y;
```
Without the use of `@inline` here, this code is transformed into C:
```cpp
int x = 10;
int y = x * x;
```
When uncommenting both occurences of `@inline` the resulting code looks as follows:
```cpp
int y = 10 * 10;
```

Note: inlining does not always eliminate a variable completely.
Consider the following example:
```rust
function f(x: Int) -> Void {
    @inline
    let i = 0;
    let j = i;
    i = x;     // assign unknown parameter x to variable i here
    let k = i;
}
```
The resulting C code would look something like:
```cpp
void f(int x) {
    int i = 0;
    int j = 0;
    i = x;
    k = i;
}
```
Notice that the use of `i` in the initialization of `j` has been replaced with a constant `0`,
but `i` still exists.

## Loop control

### `@loop_variable`

`@loop_variable` marks a variable a *loop variable*.
Such a variable should immediately precede a loop.
This affects codegen, where languages that support `for` loops will treat this variable specially.

A program is erroneous if a loop variable is modified outside of the loop which immediately follows it.

**Applies to:** Variables.

**Parameters:** None.

#### Example
```rust
@loop_variable
let i = 0;
while i < 5 {
   @loop_step // see below
   i = i + 1;
}

i = 10; // error: cannot modify loop variable outside loop
```
Not considering `i = 10`, this program would be translated into the following C99:
```cpp
for (int i = 0; i < 5; ++i) { }
```

### `@loop_step`

`@loop_step` marks an assignment as a *loop step*.
A loop step shall be located within a loop, and shall be the last statement in its containing loop.

**Applies to:** Assignments.

**Parameters:** None.

See above for an example.

### `@unroll(n)`

Demands that a loop should be unrolled, up to a certain amount of iterations `n`.
The condition of the loop shall have a known value throughout every iteration,
and its amount of iterations shall not exceed `n`.

**Applies to:** Loops.

#### Parameters
- `n` (integer) the maximum amount of loop iterations to unroll

#### Example

Loop unrolling is a language-agnostic transformation, meaning that all language back-ends benefit from it.
```rust
let x = 1;
let i = 0;
@unroll(2)
while i < 2 {
    x = x << 1;
    i = i + 1;
}
```
This code is transformed into:
```rust
let x = 1;
let i = 0;
// i == 0
x = x << 1;
i = i + 1;
// i == 1
x = x << 1;
i = i + 1;
```
Note that `i` is now totally useless here, and we should use `@inline` to remove it:
```rust
let x = 1;
@inline
let i = 0;
@unroll(2)
while i < 2 {
    x = x << 1;
    i = i + 1;
}
```
... is translated into:
```rust
let x = 1;
x = x << 1;
x = x << 1;
```
Note that the value of `x` is also obviously known after this point,
and it would make sense to mark it `inline`.

## Foreign equivalents

When translating BMS into other languages, there are often direct equivalents via compiler intrinsics or standard library functions which abstract those.
For example, a `reverse_bits` function has a direct equivalent through an `rbit` ARM instruction, through `Integer.reverse` in Java, etc.
For high-quality codegen, it therefore makes no sense to not simply emit calls to such equivalents.

Equivalent annotations are always applied to a function which matches the signature of the foreign equivalent exactly,
with types obviously remapped (e.g. `Uint(32)` onto `int` in Java).

### `@java_equivalent(method)`

Specifies an equivalent method in the Java language.

**Applies to:** Functions.

#### Parameters
- `method` (string) specifies the foreign equivalent method, of the form `Class.method`.

#### Example
```rust
// with no package name provided, java.lang.Integer is assumed
@java_equivalent(Integer.reverse)
function reverse_bits(x: Uint(32)) -> Uint(32) {
    // TODO: implement in BMS
}

function f(x: Uint(32)) -> Uint(32) {
    return reverse_bits(x) + 1;
}
```
When generating Java, this would result in:
```java
static int f(int x) {
    return Integer.reverse(x) + 1;
}
```
Notice that the call to `reverse_bits` has been replaced entirely with `Integer.reverse`.

### `@c_equivalent(function, include, since)`

Specifies an equivalent function in the C language.

**Applies to:** Functions.

#### Parameters
- `function` (string) specifies the foreign equivalent function name.
- `include` (string) specifies the header which the function is located in.
  This argument can and should be omitted for compiler intrinsic functions.
- `since` (integer) specifies the minimum C version required for this equivalent.

#### Example
```rust
@c_equivalent(stdc_count_ones, include=stdbit.h, since=23)
function count_ones(x: Uint(32)) -> Uint(32) {
    // TODO: implement in BMS
}

function f(x: Uint(32)) -> Uint(32) {
    return count_ones(x) + 1;
}
```
When generating C23 with headers, this would result in:
```cpp
#include <stdint.h>
#include <stdbit.h>

uint32_t f(uint32_t x) {
    return stdc_count_ones(x) + 1;
}
```

## Generics

### `@instantiate(n...)`

Explicitly instantiates a generic function in language back-ends that don't support generics with a set of bit-widths.

**Applies to:** Functions.

#### Parameters
- `n...` a list of integers specifying the widths to instantiate with.

#### Example
```rust
@instantiate(32, 64)
function plus(x: Uint(N), y: Uint(N)) -> Uint(N) {
    return x + y;
}
```
When transforming into C code (which does not support generics that could express `plus`), this results in:
```c
uint32_t plus_u32(uint32_t x, uint32_t y) {
    return x + y;
}

uint64_t plus_u64(uint64_t x, uint64_t y) {
    return x + y;
}
```

## Function inlining

### `@inline` (on functions calls)

Marks a function call as an *inline call*.
If all arguments in the call are known,
the function call is replaced with a literal representing its result.
Otherwise, if the call is made with partially known arguments,
an optimized version of the function is generated on the fly and possibly inserted into the caller.

**Applies to:** Functions (among other constructs).

**Parameters:** None.

#### Example

```rust
function square(x: Int) -> Int {
    return x * x;
}

function f(y: Int) -> Void {
    let c = square(2);
    let a = square(2) @inline;
    let b = square(y) @inline;
}
```
In this example, the code is transformed as follows:
```rust
function square(x: Int) -> Int {
    return x * x;
}

function f(y: Int) -> Void {
    let c = square(2); // unchanged
    let a = 4;         // fully known, substitution with constant
    let b = y * y;     // unknown value, but substitution with returned expression possible
}
```

### `@remove_if_unkown`

During codegen, if the value of the condition is known, the if statement is optimized away as unconditional code.
Otherwise, the if statement is removed entirely.
In either case, no code dedicated to the if statement is emitted, only to its contents.

Note: this annotation has no effect on if-statements during constant evaluation.

**Applies to:** If-statements.

**Parameters:** None.

#### Example

The main purpose of this annotation is to handle special cases and alternative implementations
when certain conditions hold true.
However, because additional branches make the output code longer and may actually result in worse performance,
some of these special case checks should only be performed when it is "free" to do so.

```rust
function ceil_pow2(x: Uint(32)) -> Uint(32) {
    @remove_if_unknown
    if is_pow2_or_zero(x) {
        return x;
    }
    // TODO: implement ceiling to the next power of two
}

function f(s: Int) -> Void {
    ceil_pow2((1 as Uint(32)) << s) @inline;
}
```
In this example, `x` is never known within `pow` locally.
Therefore, the entirety of `if is_pow2_or_zero(x) { /* ... */ }` is removed.
However, if an *inline call* to `ceil_pow2` is made,
and say, `ceil_pow2(...) @inline` is optimized during function inlining,
the statement would be unconditionally entered because `is_pow2_or_zero(2)` is true,
and the function would be an identity function.


### `@remove_if_unused`

If a function with this attribute is not used anywhere, it is removed.

**Note:** A function is also removed when it is unused as the result of function inlining (see above).

**Applies to:** Functions.

**Parameters:** None.

#### Example

This attribute is most often used on smaller helper functions that
aren't relevant to the reader, such as `square` in the following example:

```rust
@remove_if_unused
function square(x: Int) -> Int {
    return x * x;
}

function f(y: Int) -> Void {
    let z = square(2) @inline;
}
```
This would result in the following C code:
```cpp
// note: square is not emitted
void f(int y) {
    int z = 4;
}
```