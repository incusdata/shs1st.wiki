You can perform arithmetic in shell, but it is very primitive. Traditionally, shells used external programs like [**`expr`**][man7-expr1p] to evaluate simple integer arithmetic expressions, but using `expr` is now considered ‘archaic’.

On Linux, a typical implementation of `/usr/bin/expr` adds several [extensions][man7-expr1], including some string manipulation ‘operators’ like `match`, `substr`, `index` and `length`.

Another common external program is [**`bc`**][man7-bc1p], which can not only do floating point calculations, but also performs arbitrary precisions arithmetic. It supports input and output in different number [bases][w-radix].

[man7-expr1p]:
   https://man7.org/linux/man-pages/man1/expr.1p.html
   "man7/expr(1p) — Evaluate arguments as an expression"
[man7-bc1p]:
   https://man7.org/linux/man-pages/man1/bc.1p.html
   "man7/bc(1p) — Arbitrary-precision arithmetic language"
[w-radix]:
   https://en.wikipedia.org/wiki/Radix
   "Wikipedia — Radix"
[man7-expr1]:
   https://man7.org/linux/man-pages/man1/expr.1.html
   "man7/expr(1) — Evaluate expressions"

# External Programs

Commonly available external programs that perform arithmetic are [**`expr`**][man7-expr1p], and [**`bc`**][man7-bc1p]. Using `expr` is not recommended, but you may still find it in older scripts; use [arithmetic expansion](#arithmetic-expansion) instead.

While `expr` performs calculations on command-line arguments, `bc` requires a file containing calculations; or read calculations from standard input; or both.

## `expr` Command

The [**`expr`**][man7-expr1p] can be passed arguments, which it treats as operands and operators in an arithmetic ‹*expr*›ession:

 * **`expr ‹expr›`** &nbsp; ⇒ &nbsp; arguments evaluates as an ‹*expr*›ression.

Some of the operators that `expr` supports are shell special characters, and must thus be escaped. Every operand, every operator, and even grouping parentheses, must be separate arguments. The following operators are supported. Shown here with a precedence value, where a smaller number indicates higher precedence:

 1. Grouping: `( ‹expr› )`.
 1. Matching: `‹expr› : ‹regex›`.

 1. Multiplicative: `*` (times), `/` (division), `%` (modulus).
 1. Additive: `+` (addition), `-` (subtraction).
 1. Comparison: `=`, `!=`, `>`, `>=`, `<`, `<=`.
 1. Logical AND: `‹expr₁› & ‹expr₂›` &nbsp; ⇒  &nbsp; returns ‹*expr*₁› if *both* expressions are non-null or `0`, else returns `0`.
 1. Logical OR: `‹expr₁› | ‹expr₂›`  &nbsp; ⇒ &nbsp; returns ‹*expr*₁› if not null or `0`, else returns ‹*expr*₂› if not null, else return `0`.

> **NOTE** — Not well documented, but the unary `-` operator can be applied before integer expressions (not as a separate argument, like all the others).

The matching operator requires a regular expression, but is always anchored at the beginning of the string. The result is the number of characters matched, or `0` for no match.

```sh
$ expr linux : lin                   #⇒3
$ expr Linux : lin                   #⇒0
$ expr Linux : [Ll]in                #⇒3
$ count=$(expr Linux : [Ll]i.\*x)
$ echo $count                        #⇒5
```

The arithmetic operators work as expected, including precedence. You must just remember to escape special characters like `*`.

```sh
$ expr 2 + 3 \* 4                    #⇒14
$ expr \( 2 + 3 \) \* 4              #⇒20
```

The comparison operators return `1` for a logical TRUE, and `0` for FALSE (the reverse of what keywords like `if` and `while` expects).

```sh
$ a=4 ; b=5
$ c=$(expr $a = $b) ; echo $c        #⇒0
$ a=4 ; b=4 
$ c=$(expr $a = $b) ; echo $c        #⇒1
```

## `bc` Command

The [**`bc`** command][man7-bc1p] (basic calculator) can be used interactively, or provided with calculations on its standard input. It also accepts a file containing `bc` calculations as an argument. 

When using the `-l` option, a library containing mathematical functions is loaded and the precision set to `20` (`scale=20`). The library defines these functions:
 
 * **`s`** — Sine.
 * **`c`** — Cosine.
 * **`a`** — Arctangent.
 * **`l`** — Natural logarithm.
 * **`e`** — Exponential.
 * **`j`** — Bessel function.

The sine (`s`) and cosine (`c`) trigonometric functions require arguments in radians.

All versions of `bc` has a built-in `sqrt()` function, while the GNU versions add `scale()` and `length()` to respectively produce the precision, and the total number of digits.

Results of expressions are automatically written to standard output unless they are used in function definitions or variable assignment.

### Piping to `bc`

We can pipe the standard output of any ‹*command*› to the standard input of `bc`:

&nbsp;&nbsp;&nbsp;&nbsp; `‹command› | bc` &nbsp;&nbsp; ‖ &nbsp;&nbsp; `‹command› | bc -l`

To limit the number of decimals in output, you can set the `scale`; or you can use `printf` to round to a limited number of decimal places, e.g.: `%.4f`.

```sh
$ echo "2 + 3 * 4"           | bc        #⇒14
$ echo "2.5 * s(0.5)"        | bc -l     #⇒1.19856384651050750067
$ echo "scale=4; 2.5*s(0.5)" | bc -l     #⇒1.1985
$ printf "%.4f\n" \
…      $(echo "2.5*s(0.5)"   | bc -l)    #⇒1.1986
```

For several line long calculations, you can use [**`cat`**][man7-cat1p] with a [heredoc][w-heredoc], or a heredoc by itself:

```sh
$ (cat <<EOF
… scale=4
… 2.5 * s(0.5)
… EOF
… ) | bc -l
$ bc -l <<EOF
… scale=4
… 2.5 * s(0.5)
… EOF
```

We needed to run `cat` in a *sub-shell*: **`( ‹commands› )`**.

### `bc` Scripts

For persisting calculations, we can place calculations a file, e.g., `calc.bc`, but it is important to add a `quit` command at the end, otherwise it will remain in interactive mode:

```bc
pi=4 * a(1)  #←calculate pi from: `arctangent(1) = pi/4`.
scale=4
2.5 * s(0.5 * pi)
quit
```

Then we can simply run `bc` with `calc.bc` as an argument, adding the `-l` option if needed. You will most likely also want the `-q` option, which suppresses the startup banner.

```sh
$ bc -l calc.bc               #⇒2.4997
$ bc -ql calc.bc              #⇒2.4997
$ bc -q -l calc.bc            #⇒2.4997
$ result=$(bc -ql calc.bc)
```

A `bc` script cannot read other command-line arguments. Some write shell script ‘wrappers’ where script arguments are expanded in a heredoc, and the heredoc piped to `bc`. Assume the following is called `circ_calc.sh`:

```.sh
#!/usr/bin/env sh
if [ -z "$1" ]; then 1>&2 echo "Radius needed"; exit 1; fi
bc -lq << EOF
scale   = 4
pi      = 4 * a(1)
radius  = $1;
circum  = 2.0 * pi * radius
area    = pi * R^2
"Circum="; circum
"Area="; area
EOF
```

Then we can pass an argument (the `radius`) to the script on the command-line. The output of `bc` is written to standard output.

```sh
$ sh circ_calc.sh
⇒ Circum=15.7060
⇒ Area=2289.9348
```

[w-bc]:
   https://en.wikipedia.org/wiki/Bc_(programming_language)
   "Wikipedia — bc (programming langauge)"
[gnu-bc]:
   https://www.gnu.org/software/bc/manual/html_mono/bc.html
   "GNU/bc — An arbitrary precision calculator language"
[man7-cat1p]:
   https://man7.org/linux/man-pages/man1/cat.1p.html
   "man7/cat(1p) — Concatenate and print files"
[w-heredoc]:
   https://en.wikipedia.org/wiki/Here_document
   "Wikipedia — Here document"

# Arithmetic Expansion

Shell arithmetic can be performed on integers, and is supported by most POSIX-compliant shells. POSIX requires integers to be at least 32 bits wide. Arithmetic expansion has this form:

 * `$((‹expr›))` &nbsp; ⇒ &nbsp; expand arithmetic ‹*expr*›ession.

Here is a simple example; note that it is not necessary to expand variables in the ‹*expr*›ession; and that spaces are not significant. Shell special characters like `*`, also do not have to be escaped.

```sh
a=10 ; b=5
c=$((a+b))     ; echo "c=$c"             #⇒15
c=$((a + b))   ; echo "c=$c"             #⇒15
c=$(( a + b )) ; echo "c=$c"             #⇒15
c=$(( a * b )) ; echo "c=$c"             #⇒50
```

In addition to basic arithmetic operations, shell arithmetic also supports a number of other operators, including bitwise and comparison operators.

## Arithmetic Operators

The normal arithmetic operators, including modulus or *remainder* (**`%`**) is supported:
**`+`** (addition), **`-`** (subtraction), **`*`** (multiplication), **`/`** (division), **`%`** (modulus ‖ modulo ‖ remainder).

```sh
a=10 ; b=5

# Arithmetic operators
c=$(( a + b ))  ; echo "$a + $b = $c"   #⇒10 + 5 = 15
d=$(( a - b ))  ; echo "$a - $b = $d"   #⇒10 - 5 = 5
e=$(( a * b ))  ; echo "$a * $b = $e"   #⇒10 * 5 = 50
f=$(( a / b ))  ; echo "$a / $b = $f"   #⇒10 / 5 = 2
g=$(( a % b ))  ; echo "$a % $b = $g"   #⇒10 % 5 = 0
```

The modulus operator performs integer division, but returns the *remainder*.

## Augmentation Operators

There are two augmentation operators: increment (**`++`**) and decrement (**`--`**) operators. Each has a prefix and postfix version. Both the prefix and postfix versions will always increment or decrement their operands. The difference lies only in their results:

 * postfix: return value *before* the augmentation;
 * prefix: return the value *after* the augmentation.

Look closely at the outputs below, and correlate that with the above statements.

```sh
a=5 ; b=5
c=$(( ++a ))    ; echo "a=$a, c=$c"     #⇒a=6 c=6
d=$(( b++ ))    ; echo "b=$b, d=$d"     #⇒b=6 d=5

a=5 ; b=5
c=$(( --a ))    ; echo "a=$a, c=$c"     #⇒a=4 c=4
d=$(( b-- ))    ; echo "b=$b, d=$d"     #⇒b=4 c=5
```

If the *result* of `++` or `--` is not assigned or required for sub-expressions, it is irrelevant whether the prefix or postfix variants are used.

To summarise:

* Either operator will increment or decrement the operand;
* The value they return as their *results*, are however different:
  * The prefix `++`/`--`, will return the incremented/decrement value
  * The postfix `++`/`--`, will return the value *before* the
    increment/decrement.

The only difference is therefore the *result* returned. If you do not assign the result, it does not matter whether the prefix or postfix version is used.

## Comparison Operators

Unlike shell ‘logic’, where `0` represents TRUE, these comparison operators are more C-like: they return `1` for `TRUE` and `0` for FALSE.

 * **`<`** — Less than.
 * **`<=`** — Less than or equal.
 * **`>`** — Greater than.
 * **`>=`** — Greater than or equal.
 * **`==`** — Equality.
 * **`!=`** — Inequality. 

Note below that `4 == 4` is TRUE, thus the result is `1`, and the reverse for `4 != 4`:

```sh
c=$(( a == b ))  ; echo "$a == $b = $c"  #⇒4 == 4 = 1
c=$(( a != b ))  ; echo "$a != $b = $c"  #⇒4 != 4 = 0
```

Logical operators like `&&`, `||` and `!` (NOT), are not supported in arithmetic expansions.

## Bitwise Operators

We can perform bit-by-bit operations using the *bitwise* operators. All the C bitwise operators are supported. In the examples, `1100` is binary for `12` in decimal, and `1010` is `9`, so `1100 & 1010` is written as `12 & 9`.

| op   | description                   | example |
|:----:| :---------------------------- | :------ |
| **`&`**  | Bitwise AND.              | `1100 & 1010 ⇒ 1000` |
| **`\|`** | Bitwise OR.               | `1100 & 1010 ⇒ 1110` |
| **`^`**  | Bitwise XOR.              | `1100 ^ 1010 ⇒ 0110` |
| **`~`**  | Bitwise complement (NOT). | `~1010       ⇒ 0101` |
| **`<<`** | Bitwise left shift.       | `1100 >> 2   ⇒ 0011` |
| **`>>`** | Bitwise right shift.      | `0011 << 2   ⇒ 1100` |

POSIX-compatible shells have no direct syntax for representing binary notation for numbers, nor are conversions available, but we can use external programs like the [**`bc`** command][man7-bc1p]:

```sh
$ b2d() { echo "ibase=2; $1" | bc; }
$ bin=0010
$ dec=$(b2d  $bin) ; echo " $bin = $dec" #⇒ 0010 = 2
$ dec=$(b2d  1111) ; echo " 1111 = $dec" #⇒ 1111 = 15
$ dec=$(b2d 10000) ; echo "10000 = $dec" #⇒10000 = 16 
$ d2b() { echo "obase=2; $1" | bc; }
$ dec=304
$ bin=$(d2b $dec)  ; echo "$bin"         #⇒100110000
$ echo $(d2b 127)                        #⇒1111111
```

That is really the only option you have in POSIX shells. Fortunately, in shell scripts, we seldom get input in binary notation, nor do we regularly output binary values.

## Arithmetic Expansion Operator Precedence

The operators in arithmetic expansions have a precedence, shown here in decreasing order:

 1. Parentheses `(…)`
 1. Exponentiation `**`
 1. Augmentation (prefix & postfix) `++`, `--`
 1. Unary operators `+`, `-`, `!`, and `~`
 1. Multiplicative operators `*`, `/`, and `%`
 1. Additive operators `+` and `-`
 1. Bitwise shift operators `<<` and `>>`
 1. Relational operators `<`, `<=`, `>`, and `>=`
 1. Equality operators `==` and `!=`
 1. Bitwise AND `&`
 1. Bitwise XOR `^`
 1. Bitwise OR `|`
 1. Logical AND `&&`
 1. Logical OR `||`
 1. Ternary operator `?:`
 1. Assignment operators `=` and compound assignments `+=`, `-=`, etc.

The relational, equality, and logical operators, return `1` for TRUE, and `0` for FALSE, just like the [`expr`](#expr-command) command.

### Assignment Operators

Normal assignment is performed with the equal sign (`=`), but in arithmetic expansion,
the compound assignment operators is shorthand for a longer common pattern:

&nbsp;&nbsp;&nbsp;&nbsp; **`‹var› ‹op›= ‹expr›`** &nbsp; ≡ &nbsp; **`‹var› = ‹var› ‹op› ‹expr›`**

Here ‹*op*› is a binary operator (one that takes two operands), like `+`, `-`, `*`, etc.

## Non-POSIX Base Conversions

The **bash** and **zsh** shells support a notation for integer literals in any base from 2 to 32 inclusive:

 * **`$((‹base›#‹digits›))`** &nbsp; ⇒ &nbsp; ‹*base*› ∈  [`2` … `36`].

And, the [**`printf`**][man7-printf1p] command can write integers in decimal (base 10: `%d`), or octal (base 8: `%o`) or hexadecimal (base 16: `%x` or `%X`). Combining these topics, we can, for example, ‘convert’ `01111` to decimal, octal and hex as follows:

```sh
$ printf "%d %o %x\n" $((2#01111)) $((2#01111)) $((2#01111)) 
⇒ 15 17 f
```

[man7-printf1p]:
   https://man7.org/linux/man-pages/man1/printf.1p.html
   "man7/printf(1p) — Write formatted output"

# Bash & Z Shell Extensions

The **bash** and **zsh** syntax adds a `((‹expr›))` syntax, and a `let` command to enhance arithmetic ‹*expr*›essions.

## Arithmetic Evaluation

Shell like **bash** and **zsh** adds the `((‹expr›))` syntax, which is called *arithmetic evaluation*, or *arithmetic evaluation command*. It is similar in operation to [arithmetic expansion](#arithmetic-expansion): `$((…))`.

The major difference between the standard `$((‹expr›))` and `((‹expr›))` syntax forms is that the latter do not produce an expansion. So, `((…))` is only useful if it modifies variables. Other than that, all the operators from [arithmetic expansion](#arithmetic-expansion)'s `$((…))` form, are supported.

```sh
$ $((2 + 3))                    #⇒error: 5 not found
$ ((2 + 3))                     #←no output, no error
$ echo $((2 + 3))               #⇒5
$ echo ((2 + 3))                #⇒no output
$ $((r = 2 + 3))                #⇒error: 5 not found
$ ((r = 2 + 3))                 #←no output, no error.
$ echo $r                       #⇒5
```

In summary, you can use `((…))` when you want to evaluate an arithmetic expression and perform assignments without printing the result, and you can use `$((…))` when you want to perform a calculation and substitute the result in place of the expression.

## `let` Command

The **`let`** built-in in can perform integer arithmetic ‹*expr*›ressions, apart from creating new variables, or assigning new values to existing variables.

&nbsp;&nbsp;&nbsp;&nbsp;**`let ‹expr›`**\
&nbsp;&nbsp;&nbsp;&nbsp;**`let ‹expr₁› ‹expr₂› …`**

Often the ‹*expr*›essions are quoted:

&nbsp;&nbsp;&nbsp;&nbsp;**`let "‹expr›"`**\
&nbsp;&nbsp;&nbsp;&nbsp;**`let "‹expr₁›" "‹expr₂›" …`**

The **`let`** built-in can also create variables, and spaces are even allowed around the equals sign.

```sh
# bash & zsh ───────────────────────────────────
$ let "x = 12" "y = 2 * x";   echo $y     #⇒248
$ let "x=++y";                echo $x     #⇒25
$ let "y = x++";              echo $y $x  #⇒25 26
$ let "x = 25" "x = x ** 2";  echo $x     #⇒625
$ let "x=25" "x **= 2";       echo $x     #⇒625
```

* Note that your shell configuration may not accept the trailing comments.
* Note that inside the ‹*expr*›essions, you do not have to expand variables.

If you are familiar with C-like languages, the expressions will look familiar; although **bash** and **zsh** add the exponentiation (to-the-power) operator: **`**`**.

The syntax allows for *compound assignment*, where

&nbsp;&nbsp;&nbsp;&nbsp; **`let "‹var› = ‹var› ‹op› ‹expr›"`**

is equivalent to the shorthand (compound) form:

&nbsp;&nbsp;&nbsp;&nbsp; **`let "‹var› ‹op›= ‹expr›"`** 

All the operators as found under [Arithmetic Expansions](#arithmetic-expansion) are supported, with the same levels of precedence.

[ss64-bash-let]:
   https://ss64.com/bash/let.html
   "SS64/bash let — Perform arithmetic on shell variables"
