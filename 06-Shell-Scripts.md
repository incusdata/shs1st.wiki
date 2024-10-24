Shell scripts are simple to write, and has a very flexible structure, though there are some good conventions to follow.

# Basic Components

A shell script contains some basic command language ‘components', mostly command-lines, but can also contain compound statements and [comments][w-comment].

[w-comment]:
   https://en.wikipedia.org/wiki/Comment_(computer_programming)
   "Wikipedia — Comment (programming)"

## Comments

The hash character (`#`) is used to add human-readable documentation and *comments* to scripts. The shell will ignore the `#` and all text that follows, until the end of the line. We call this type of [comment][w-comment] a *line comment*.

A comment can appear at the end of a command-line in most circum&shy;stances, but comments most commonly are the only text on a line; sometimes with whitespace before it. There is little need for comments on the interactive command-line, but is still legal (at least in **bash**).

> **NOTE**: By default **zsh** produces a ‘[bad pattern][so-zsh-comment]’ error message for interactive comments. Comments in the interactive shell can be enabled with: `setopt interactive_comments`. Bash has the same option, but is enabled by default.

```sh
$ # this is a comment
$ echo "Hello"            # another comment
```

[so-zsh-comment]:
   https://unix.stackexchange.com/a/557490
   "StackOverflow — Allowing comments in interactive zsh shells"

## Shebang/Hash-Bang

The first line in a script, may start with a hash character (**`#`**), followed by an exclamation mark, or *bang* (**`!`**). Following the *bang*, we can add a path to the interpreter for the script.

&nbsp;&nbsp;&nbsp;&nbsp; **`#!‹path-to-interpreter›`**

However, it is considered good practice to use the **`env`** command to find the interpreter, which checks the directories in the `PATH` environment variable:

&nbsp;&nbsp;&nbsp;&nbsp; **`#!/usr/bin/env ‹interpreter›`**

If it is necessary to pass arguments to the interpreter, add the `-S` option:

&nbsp;&nbsp;&nbsp;&nbsp; **`#!/usr/bin/env -S ‹interpreter› ‹args›`**

The shebang line by itself, does not make the script executable. For that we need to set [permissions][idgh-wiki-perms], in particular, the `x` ([executable][idgh-wiki-perms-exe]) bit. Here are some examples:

&nbsp;&nbsp;&nbsp;&nbsp; **`chmod a+x ‹script›`** &nbsp;&nbsp;&nbsp; ← for all categories\
&nbsp;&nbsp;&nbsp;&nbsp; **`chmod u+x ‹script›`** &nbsp;&nbsp;&nbsp; ← for all ‘owner’\
&nbsp;&nbsp;&nbsp;&nbsp; **`chmod g+x ‹script›`** &nbsp;&nbsp;&nbsp; ← for all ‘group’\
&nbsp;&nbsp;&nbsp;&nbsp; **`chmod 755 ‹script›`** &nbsp;&nbsp;&nbsp; ≡ `rwx r-x r-x`.

If a ‹*script*› is on your `PATH`, you can now execute it like a ‘normal’ program or *executable* by simply using its name as a ‹*command*›. If it is not on your `PATH`, you must specify the full or relative path to the script. If it is in the current directory, use `./‹script›`.

> **NOTE** — Both the shebang line, as well as the executable bit is necessary to make a script executable.

[idgh-wiki-perms]:
   https://github.com/incusdata/shs1st/wiki/03-Permissions
   "GitHub — Incus Data / Shell Script First / Wiki / Permissions"

[idgh-wiki-perms-exe]:
   https://github.com/incusdata/shs1st/wiki/03-Permissions#executables
   "GitHub — Incus Data / Shell Script First / Wiki / Permissions # Executables"

# Script Output

The primary commands for producing output from scripts are [**`echo(1p)`**][man7-echo1p] and [**`printf(1p)`**][man7-printf1p]. Linux (GNU) versions ([**`echo(1)`**][man7-echo1] and [**`printf(1)`**][man7-printf1]) have extensions over the POSIX versions.

## `echo` Command

The [`echo(1p)` command][man7-echo1p] will print each argument separated with a space, and will automatically add a newline. The GNU version of [**`echo(1)`**][man7-echo1] can be passed a `-n` option to suppress the automatic newline. C-like escape sequences like `\t`, `\n`, `\x1B` etc., are not supported in POSIX, but GNU's `echo` will support them, if passed the `-e` option.

```sh
$ echo Hello, World                      #⇒Hello, World
$ echo "Hello, World"                    #⇒Hello, World
$ echo Hello,         World              #⇒Hello, World
$ echo "Hello,   World"                  #⇒Hello,   World
$ echo "\x1B[2J\x1B[0H"                  #⇒\x1B[2J\x1B[0H
```

If you run the last command-line in **bash** or **zsh**, adding the `-e` option, the escape sequences will be interpreted, and the terminal will clear the screen and home the cursor:

```sh
# bash or zsh
$ echo -e "\x1B[2J\x1B[0H"
```

The **bash** and **zsh** implementations of [**`echo(1)`**][man7-echo1] supports Unicode character codes with `-e` and `\x`, but also allows `\u`, as in `\u1F40C` for Unicode `U+1F40C`: &#x1F40C;

[man7-echo1p]:
   https://man7.org/linux/man-pages/man1/echo.1p.html
   "man7/echo(1p) — Write arguments to standard output"
[man7-echo1]:
   https://man7.org/linux/man-pages/man1/echo.1.html
   "man7/echo(1) — Write arguments to standard output"

## `printf` Command

The [`printf(1p)` command][man7-printf1p] not only supports C-like escape sequences, but its first argument can contain formatting specifiers like C's [`printf(3)` function][man7-printf3]. Subsequent arguments will replace the formatting specifier sequences and will be formatted according to their specifications. A newline is never automatically printed; you must add `\n` at the end of the first argument (or anywhere you want a newline).

```sh
$ printf "\n%d %04d %03X\n" 123 123 123  #⇒ 123 0123 07B
$ printf "|%.4f|-|%9.4f|\n" 1.23 1.23    #⇒ |1.2300|-|   1.2300|
```

Non-format specifier characters are printed ‘as is’. Characters can be entered by ASCII character code. For example, ASCII ‹ESC› is `27` in decimal, but we can enter is using octal: `\033`, or hexadecimal: `\x1B`. Unicode codes are not supported in POSIX, but allowed in **bash** and **zsh** implementations. They also allow `\u‹code›`, e.g.: `\u263A` for Unicode character `U+263A`: &#x263A;

To print a single percentage sign, you must use two: `%%`.

```sh
$ printf "%% gain = %.2f%%" 12.34    #⇒ % gain = 12.34%
```

An interesting feature of the [**printf**][man7-printf1p] command, is that the format string will be *repeated* or *re-applied* for the any remaining arguments not yet accounted for.

```sh
$ printf "%02d " 1 2 3               #⇒ 01 02 03
$ printf "A:%02d " 1 2 3             #⇒ A:01 A:02 A:03
$ printf "%s-%d " A 1 B 2 C 3        #⇒ A-1 B-2 C-3
```

[man7-printf1p]:
   https://man7.org/linux/man-pages/man1/printf.1p.html
   "man7/printf(1p) — Write formatted output"
[man7-printf1]:
   https://man7.org/linux/man-pages/man1/printf.1.html
   "man7/printf(1) — Write formatted output"
[man7-printf3]:
   https://man7.org/linux/man-pages/man3/printf.3.html
   "man7/printf(3) — Write formatted output to standard output"

# Test Command

The [**test**][man7-test1p] command has an alias: **[**, the only difference being that if called as ‘**[**’, the last ‹*arg*›ument must be a ‘**]**’. Apart from error messages, the [**test**][man7-test1p] command produces no output other than an exit code. This command is often used in selection and iteration statements.

```sh
$ test ABC = DEF  ; echo $?               #⇒1
$ [ ABC = DEF ]   ; echo $?               #⇒1
$ test ABC = ABC  ; echo $?               #⇒0
$ [ ABC = ABC ]   ; echo $?               #⇒0
```

The exit code of [**test**][man7-test1p] will be **0** to indicate TRUE and **1**, to indicate FALSE. Its arguments are defined in terms of options called *operators* to resemble some simple syntax.

It distinguishes between string comparisons (**`=`** and **`!=`**) and integer comparisons (**`-eq`**, **`-ne`**). Strings can only be compared for equality or inequality, while integer comparisons also allow for **`-le`** (less or equal), **`-ge`** (greater or equal), **`-lt`** (less than) and **`-gt`** (greater than).

The logical NOT ‘operator’ is an exclamation mark (**!**), and [**test**][man7-test1p] can take a maximum of 4 arguments. Parentheses arguments (which may need to be escaped) can be used for grouping and forcing precedence.

```sh
$ test !                 ; echo $?        #⇒0
$ test \( 12 -eq 23 \)   ; echo $?        #⇒1
$ test ! \( 12 -eq 23 \) ; echo $?        #⇒0
$ [ ! ]                  ; echo $?        #⇒0
$ [ ! \( 1 -eq 2 \) ]    ; echo $?        #⇒0
```

To perform more complex logical AND and OR comparisons, it must be combined with the **`&&`** and **`||`** pipeline operators.

```sh
$ test 1 -eq 2 || test 1 -eq 1  ; echo $? #⇒0
$ [ 1 -eq 2 ] || [ 1 -eq 1 ]    ; echo $? #⇒0
$ test 3 -ge 1 && test 3 -le 10 ; echo $? #⇒0
$ [ 3 -ge 1 ] && [ 3 -le 10 ]   ; echo $? #⇒0
```

The most common mistake is to assume this is some kind of shell language syntax. It simple a *command* taking arguments, returning an *exit code*. The arguments are designed to somewhat resemble a syntax.

Apart from value comparisons, [test][man7-test1p] has several options requiring a single argument. These options ‘test’ the ‘truth’ of their arguments. For example ‘**`-e`** ‹*pathname*›’ tests if ‹*pathname*› exists. There are tests to check if a ‹*pathname*› is a directory, or a normal file, or an executable, or readable, or writeable, etc.

Some of the most useful ‘test’ options are **`-z`** to check if its argument is empty or null, and **`-n`** to check if its argument is *not* empty or null. The argument is most commonly a variable.

An unusual test is ‘**`-t`** ‹*descriptor*› which tests if the file ‹*descriptor*› is a terminal device and is open. Once can use this test to prevent writing terminal escape sequences if the output is redirected or piped, for example.

[man7-test1p]:
   https://man7.org/linux/man-pages/man1/test.1p.html
   "may/test(1p) — Evaluate expressions"

# Selection Statements

Sequentially executed commands lacks flexibility — often we need to implement *logic* in a script to make it more flexible. The most common example is the [**`if`** statement][ss64-bash-if], which *conditionally* executes a sequence of commands (selecting a *branch*). Another option is the [**`case`** statement][ss64-bash-case], which can have multiple branches (often called a *multi-way selection statement* in some programming languages).

[ss64-bash-case]:
   https://ss64.com/bash/case.html
   "SS64/bash — case keyword"

## If Statement

A statement like **`if`**, treats a ‹*condition*› as TRUE or FALSE, and will only execute statements between the **`then`** clause and the terminating **`fi`** clause — the ‹*true-branch*›. An `if` ‹*condition*› is really any ‹*command*›; the [exit code][idgh-shs1st-concepts-exitcode] of which, is treated as TRUE if `0`, or FALSE, if non-zero.

&nbsp;&nbsp;&nbsp;&nbsp; **`if ‹condition›; then`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*true-branch*›  
&nbsp;&nbsp;&nbsp;&nbsp; **`fi`**

* ‹*condition*› &nbsp; ⇒ &nbsp; any ‹*command*›
* ‹*true-branch*› &nbsp; ⇒ &nbsp; commands to execute if exit code of ‹*command*› is `0` (logically TRUE, in other words).

```sh
$ if true; then echo "TRUE BRANCH"; fi
```

The `true` command always returns an exit code of `0`, while the `false` command, returns `1`.

This provides a script with an optional *branch* of processing. The branch will either be executed, or not. Sometimes we need to execute one of two possible branches: the ‹*true-branch*› branch, or the ‹*false-branch*› (one of two sets of commands). For this scenario, you can add an **`else`** clause:

&nbsp;&nbsp;&nbsp;&nbsp; **`if ‹condition›; then`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*true-branch*›  
&nbsp;&nbsp;&nbsp;&nbsp; **`else`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*false-branch*›  
&nbsp;&nbsp;&nbsp;&nbsp; **`fi`**

* ‹*condtion*› &nbsp; ⇒ &nbsp; any ‹*command*›
* ‹*true-branch*› &nbsp; ⇒ &nbsp; commands to execute if exit code of ‹*command*› is `0`.
* ‹*false-branch*› &nbsp; ⇒ &nbsp; commands to execute if exit code of ‹*command*› is **not** `0`.

```sh
$ if true; then echo "TRUE BRANCH"; else echo "FALSE BRANCH"; fi
```

Any semicolon (`;`) can be replaced with a newline, and after any of `then` and `else`, you can optionally add a newline.

### Elif Clause

If the logic (algorithm) requires selection of one branch from more than two, you can add any number of **`elif`** clauses. The **`else`** clause remains optional, but if present, must appear as the last clause.

&nbsp;&nbsp;&nbsp;&nbsp; **`if ‹condition₁›; then`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*true-branch*›  
&nbsp;&nbsp;&nbsp;&nbsp; **`elif ‹condition₂›; then`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*true-branch*›  
&nbsp;&nbsp;&nbsp;&nbsp; …  
&nbsp;&nbsp;&nbsp;&nbsp; **`else`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*false-branch*›  
&nbsp;&nbsp;&nbsp;&nbsp; **`fi`**

```sh
$ myvar=2
$ if test $myvar -eq 1; then
…    echo "$myvar EQUALS 1"
… elif test $myvar -eq 2; then
…    echo "$myvar EQUALS 2"
… elif test $myvar -eq 3; then
…    echo "$myvar EQUALS 3"
… else
…    echo "$myvar is not 1, 2 or 3" 
… fi
```

[ss64-bash-if]:
   https://ss64.com/bash/if.html
   "SS4/bash if statement"
[idgh-shs1st-concepts-exitcode]:
   https://github.com/incusdata/shs1st/wiki/01-Basic-Concepts#process-exit-codes
   "GitHub / Incus Data / Shell Script First / Basic Concepts / Process Exit Codes"

## Case Statement

As an alternative means to create multi-way select branches, you can use the [**`case`** statement][ss64-bash-case]. However, this statement does not have operators like the [**`test`**][man7-test1p] command; instead, it uses [wildcard][w-wildcard-comp] ‹*patterns*›.

Every ‹*pattern*› ends in a right parentheses: **`)`**, followed by any number of ‹*command*›s. This sequence must be terminated by double semicolons: **`;;`**. It is traditional to have a final pattern that is ‘matched’ when none of the prior patterns matched: **`*)`**.

&nbsp;&nbsp;&nbsp;&nbsp; **`case "$‹variable›" in`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*pattern*›<sub>1</sub>**`)`** ‹*commands*›<sub>1</sub> **`;;`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*pattern*›<sub>2</sub>**`)`** ‹*commands*›<sub>2</sub> **`;;`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; …  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **`*)`** ‹*default-commands*› **`;;`**  
&nbsp;&nbsp;&nbsp;&nbsp; **`esac`**

### Case Patterns

The ‹*patterns*› are matched in the order they appear. When a successful match is found, the pattern matching stops. The end of match must always have the **`;;`** terminating sequence; you cannot ‘fall through’ to command in the following pattern. If no pattern matches, none of the commands between `case` and `esac` will run.

 * **`*`** &nbsp; ⇒ &nbsp; matches 0 or more characters.
 * **`?`** &nbsp; ⇒ &nbsp; matches exactly one character.
 * **`|`** &nbsp; ⇒ &nbsp; matches left OR right patterns.
 * **`[…]`** &nbsp; ⇒ &nbsp; character class; matches *one* character from `…` set.
 * **`[!…]`** &nbsp; ⇒ &nbsp; negated character class; matches *one* character NOT from `…` set.

> **NOTE** — Do not confuse case patterns with [regular expressions][w-regex]. These pattern are more like file wildcards or [globs][w-glob], and share similar characters, except no files are matched.

The character classes can utilise a limited set of Unicode character classes:

* `[:alnum:]` &nbsp; ⇒ &nbsp; Alphanumeric characters (letters and decimal digits).
* `[:alpha:]` &nbsp; ⇒ &nbsp; Alphabetic characters.
* `[:blank:]` &nbsp; ⇒ &nbsp; Space and horizontal tab characters.
* `[:cntrl:]` &nbsp; ⇒ &nbsp; Control characters.
* `[:digit:]` &nbsp; ⇒ &nbsp; Numeric decimal digits.
* `[:graph:]` &nbsp; ⇒ &nbsp; Printable and visible characters.
* `[:lower:]` &nbsp; ⇒ &nbsp; Lowercase alphabetic letters.
* `[:print:]` &nbsp; ⇒ &nbsp; Characters that are printable (including space).
* `[:punct:]` &nbsp; ⇒ &nbsp; Punctuation characters.
* `[:space:]` &nbsp; ⇒ &nbsp; Whitespace characters.
* `[:upper:]` &nbsp; ⇒ &nbsp; Uppercase alphabetic letters.
* `[:xdigit:]` &nbsp; ⇒ &nbsp; Hexadecimal digits.

[w-regex]:
   https://en.wikipedia.org/wiki/Regular_expression
   "Wikipedia — Regular Expressions"
[w-glob]:
   https://en.wikipedia.org/wiki/Glob_(programming)
   "Wikipedia — Glob (programming)"

### Case Examples

Here is an simple example from a script, that will exit with an error message to standard error, when the variable `num` does not contain only integer digits. It does not handle negative numbers.

```sh
case "$num" in
   ""|*[!0-9]) >&2 echo "$num is not an integer" ; exit 1 ;;
esac
```

To match an optional `+` or `-` before the integer, you will have to be more creative:

```sh
case "$num" in
   ""|*[!0-9]) 
      >&2 echo "$num is not an integer" ; exit 1
      ;;
   +[0-9]*|-[0-9]*|[0-9]*)
      echo "$num is an integer"
      ;;
   *) >&2 echo "$num is not an integer" ; exit 1 
      ;;
esac
```

The exclamation mark above (`!`), can be substituted for a caret character (`^`), only in **bash**. In **zsh**, it is also possible, if the `EXTENDED_GLOB` option is enabled. But the POSIX standard does not support this.

We could also use the `[:digit:]` Unicode character class instead of `[0-9]`:

```sh
case "$num" in
   *[!+-[:digit:]]*) 
      >&2 echo "$num is not an integer" ; exit 1
      ;;
   +[[:digit:]]*|-[[:digit:]]*|[[:digit:]]*)
      echo "$num is an integer"
      ;;
   *) >&2 echo "$num is not an integer" ; exit 1 
      ;;
esac
```

* `*[!+-[:digit:]]` &nbsp; ⇒ &nbsp; match *invalid* integers (negated: `!`).
* `+[[:digit:]]*` &nbsp; ⇒ &nbsp; match a `+`, followed by one or more digits.
* `-[[:digit:]]*` &nbsp; ⇒ &nbsp; match a `-`, followed by one or more digits.
* `[[:digit:]]` &nbsp; ⇒ &nbsp; match one or more digits.

For fancier pattern requirements, you might be better off using the [**`grep`** command][man7-grep1p], on the understanding that it would be less efficient:

```sh
if echo "$num" | grep -Eq '^[+-]?[0-9]+$'; then
   echo "$num is an integer"
else
   echo "$num is not an integer
fi
```

<!--TODO: Need misc/ example for `case` statement -->

[w-wildcard-comp]:
   https://en.wikipedia.org/wiki/Wildcard_character#Computing
   "Wikipedia — Wildcard Character # Computing"
[man7-grep1p]:
   https://man7.org/linux/man-pages/man1/grep.1p.html
   "man7/grep(1p) — Search file for a pattern"

# Iteration Statements

POSIX-compatible shells have three kinds of iteration statements or *loops* available: `while` loop, `until` loop and the ‘for-each’ loop, simply called `for`. A C-like `for` loop extension is available in **bash** and **zsh**.

## While & Until Loops

The `while` loop, just like an [`if` statement](#if-statement), requires a ‹*command*› that represents a *condition* to determine whether the loop ‹*body*› will be executed, or not. This means we can use *any* command, as long as we understand that the *exit code* of the command becomes the determining factor. Naturally, just as the `test` command and its alias `[` is useful with the `if` statement, so they are with a `while` loop.

&nbsp;&nbsp;&nbsp;&nbsp; **`while ‹condition›; do`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*body*›  
&nbsp;&nbsp;&nbsp;&nbsp; **`done`**

 * ‹*condition*› &nbsp; ⇒ &nbsp; any ‹*command*› returning exit codes.
 * ‹*body*› &nbsp; ⇒ &nbsp; any number of ‹*command*›s.

Here is a `while` loop example that will repeat its ‹*body*› commands 5 times:

```sh
$ i=1
$ while test $i -le 5; do
…   printf "$i "
…   i=$(( i + 1 ))
… done
```

```sh
$ line="ABC DEF GHI"
$ printf "%s\n" $line | while IFS= read -r w; do echo "$w"; done
```

```sh
$ ls | while read line; do echo "$line"; done
```

It is often convenient to pipe text to a `while` loop, or to provide it with a file standard input. A heredoc can also be useful, since it satisfies the requirement. This often combined with the `read` command.

```sh
$ ls | while read entry; do echo "Found: $entry."
$ while read entry; echo "Found: $entry."; done <<EOF
…   $(ls)
… EOF
```

## For Each Loop

The standard POSIX [**`for`** loop][ss64-bash-for] should ideally be called `foreach`, since it abstracts the phrase: ‘for each item in a list, perform ‹*command*›s’.

&nbsp;&nbsp;&nbsp;&nbsp; **`for ‹var› in ‹list›; do`**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ‹*command*›s  
&nbsp;&nbsp;&nbsp;&nbsp; **`done`**

Anywhere a `;` or a `do` appear, we can add a newline. It is thus possible (though not common) to write a `for` loop in one line; or we can split it across lines.

```sh
$ line="ABC DEF GHI"
$ for w in $line; do echo "$w"; done
$ for i in 1 2 3; do printf " %02d" $i; done      #⇒ 01 02 03
$ echo
$ for i in 1 2 3; do
…    printf " %02d" $i
… done                                            #⇒ 01 02 03
$ echo
$ for i in 1 2 3
… do
…    printf " %02d" $i
… done                                            #⇒ 01 02 03
$ echo
```

The ‹*list*› can be generated from a command substitution. The [**`seq`** command][man7-bash-seq] is not POSIX, though *very* convenient; but you can use any command that write to standard output; or even a function.

```sh
$ seq 3                                           #⇒1 2 3 (lines)
$ for i in $(seq 3); do printf " %02d" $i; done   #⇒ 01 02 03
$ for i in $(echo 1 2 3); do
…    printf " %02d" $i
… done                                            #⇒ 01 02 03
$ myseq () { 
…   num=1 ; end=$1
…   while [ $num -le $end ]; do
…      echo $(( num++ ))
…   done
…   }
$ for i in $(myseq 3): do printf " %02" $i; done  #⇒ 01 02 03
$ for file in $(ls): do echo "$file"; done        #⇒ file listing.
```

> **NOTE** — `for` will not deal well with spaces in the last example. There are better solutions for dealing with a list of files. Like:  
> &nbsp;&nbsp;&nbsp;&nbsp; `ls | while read -r file; do echo "$file"; done`

[ss64-bash-for]:
   https://ss64.com/bash/for.html
   "SS64/bash for — Execute a sequence of commands for each member in a list of items"
[man7-bash-seq]:
   https://ss64.com/bash/seq.html
   "SS64/bash seq — Print a sequence of numbers to standard output"

## C-Style For Loop

Again, **bash** and **zsh** provide a C-style `for` loop which is very convenient for situations when you know beforehand how many iterations are required.

&nbsp;&nbsp;&nbsp;&nbsp; **`for (( ‹init› ; ‹condition› ; ‹augment› )); do`**<br/>
&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; ‹*command*›<br/>
&nbsp;&nbsp;&nbsp;&nbsp; **`done`**

 * ‹*init*› &nbsp; ⇒ &nbsp; executed once; used to initialise counter variables.
 * ‹*condition*› &nbsp; ⇒ &nbsp; used to determine if iteration should continue.
 * ‹*augment*› &nbsp; ⇒ &nbsp; executed at end of each iteration; used to modify `‹init›` variables, so that the `‹condition›` eventually becomes FALSE, so that the iteration will stop.
 * ‹*command*› &nbsp; ⇒ &nbsp; any number of commands. 

Each of the above ‘parts’ are optional. If the ‹*condition*› is omitted, it will be treated as constantly TRUE; the loop will thus executed indefinitely, or until a `return` (in a function), or `exit`, or `break`, command is executed.

As with [arithmetic expansion][idgh-shs1st-wiki-arith-aexp] or [arithmetic evaluation][idgh-shs1st-wiki-arith-aeval], spaces between `((` and `))` are not significant.

```sh
$ for (( i = 0; i < 5; ++i )); do printf " %02d" $i; done
⇒ 00 01 02 03 04
$ for ((i=1; i<=5; ++i)); do
…    printf " %02d" $i
… done
⇒ 01 02 03 04 05
$ i=1; while [ $i -le 5 ]; do
…    printf " %02d" $i
… done
⇒ 01 02 03 04 05
```

[idgh-shs1st-wiki-arith-aexp]:
  05-Shell-Arithmetic#arithmetic-expansion
  "GitHub — Incus Data / Shell Script First / Shell Arithmetic # Arithmetic Expansion"
[idgh-shs1st-wiki-arith-aeval]:
  05-Shell-Arithmetic#arithmetic-evaluation
  "GitHub — Incus Data / Shell Script First / Shell Arithmetic # Arithmetic Evaluation"

## Execution Transfer

The [`break`][ss64-bash-break] and [`continue`][ss64-bash-continue] commands can be used to alter the normal flow of command execution; they *transfer* evaluation elsewhere. Commands immediately following one of these commands, will not execute.

### `break` Command

The normal flow in any iteration statement can be interrupted by using the [`break`][ss64-bash-break] command. This will terminate the iteration summarily. It can be given an integer argument (by default `1`) in nested iterations to indicate the level of iteration to ‘break’.
```sh
printf "Number [1..10]?: "
while read num; do
   if [ "$num" -ge 1 ] && [ "$num" -le 10 ]; then break; fi
   >&2 echo "Invalid number. Try again"
done
```

Here is an example that uses `break 2` to terminate the outer loop from within the nested loop.

```sh
#!/usr/bin/env sh
#
# Search for a file in the current directory and its subdirectories.
#
file="file.txt"
for dir in . */; do
  if [ -e "${dir}${file}" ]; then
    echo "Found $file in $dir"
    break
  fi
  for subdir in "${dir}"*/; do
    if [ -e "${subdir}${file}" ]; then
      echo "Found $file in $subdir"
      break 2
    fi
  done
done
```

[ss64-bash-break]:
   https://ss64.com/bash/break.html
   "SS64/bash break — Exit from a while, until, for, or select loop"

### `continue` Command

The [`continue`][ss64-bash-continue] command on the other hand, will immediately cause the logic of the ‘next iteration’ to commence. As with `break`, `continue` accepts an optional positive integer argument, which is useful in nested iterations; the argument indicates which level of iteration to ‘continue’.

**[`count_evens.sh`][idgh-shs1st-snip-count_evens_sh]**

```sh
#!/usr/bin/env sh
#
# Count the number of even numbers in a list of integers.
#
numbers="1 2 3 4 5 6 7 8 9 10"
count=0

for num in $numbers; do
  if [ $(($num % 2)) -ne 0 ]; then continue; fi
  count=$((count + 1))
done

echo "There are $count even numbers in the list"
```

Here is an example that uses `continue 2` to continue the outer loop from within the nested loop.

**[`mult_odds.sh`][idgh-shs1st-snip-mult_odds_sh]**

```sh
#!/usr/bin/env sh
#
# Print the multiplication table for numbers in a range,
# e.g., [1..5], skipping even numbers.
#
nums="1 2 3 4 5"
for i in $nums; do
   for j in $nums; do
      if [ $(($i % 2)) -eq 0 ]; then
         continue 2
      fi
      echo "$i × $j = $(($i * $j))"
   done
done
```

Not particularly useful, but the example does at least show that `continue 2` works.

[ss64-bash-continue]:
   https://ss64.com/bash/continue.html
   "SS64/bash break — Immediately perform next iteration in while, until and for loops" 
[idgh-shs1st-snip-count_evens_sh]:
   https://github.com/incusdata/shs1st/tree/main/snip#count_evenssh--count-even-numbers
   "GitHub — Incus Data / Shell Script First / Snippets / count_evens.sh"
[idgh-shs1st-snip-mult_odds_sh]:
   https://github.com/incusdata/shs1st/tree/main/snip#mult_oddssh--multiply-odd-numbers
   "GitHub — Incus Data / Shell Script First / Snippets / mult_odds.sh"

# Script Input

Not many options exist for a script to read input, but the most versatile is the [**`read(1p)`**][man7-read1p] command. Then non-POSIX [**`read(1)`**][ss64-bash-read] has several more options. The only other POSIX-compliant alternatives would use command substitution in conjunction with the [**`cat`**][man7-cat1p] command.

[man7-cat1p]:
   https://man7.org/linux/man-pages/man1/cat.1p.html
   "man7/cat(1p) — Concatenate and print files"

## `read` Command

The [**`read(1p)`**][man7-read1p] command reads standard input into variables. Some implementation of `read` have several non-POSIX extensions. Do not neglect the ‘classic’ option to store the output of a ‹*command*› into a variable using command substitution:

&nbsp;&nbsp;&nbsp;&nbsp; `‹var›=$((‹command›))`

This will store the standard output of the ‹*command*› into the ‹*var*›iable.

However, `read` is often used for interactive input; normally after some prompt text.

```sh
$ printf "Name?: " ; read name
$ printf "Hello, $name!"
```

There is only one POSIX-compliant option for `read`, which is very common:

 * **`-r`** &nbsp; ⇒ &nbsp; Prevents `read` from interpreting backslash escapes.

```sh
$ printf "Name?: " ; read -r name
$ printf "Hello, $name!"
```

Several shells e.g., **bash** and **zsh**, offer a ‘`-p` ‹*prompt*›’ option, but it is not POSIX. This causes `read` to first run ‘`printf` ‹*prompt*›’, leaving the cursor after the last output character (the *prompt*, in other words).

 * **`-p`** ‹*prompt*› &nbsp; ⇒ &nbsp; write ‹*prompt*› before starting input.

```sh
$ read -p "Name?: " name
$ printf "Hello, $name!"
```

The **bash** and **zsh** shells also provide an option to read from a file descriptor other than standard input (`-u` ‹*fd*›); and a `-t` option to set a timeout, which places a limit on how long `read` will wait for input.

```sh
# bash & zsh
$ exec 3< input.txt            #←open file to descriptor `3`.
$ read -u 3 line               #←read one line from file.
$ echo "1st line: $line"
$ exec 3<&-                    #←close file descriptor `3`.
$ read -t 5 name               #←only wait 5 seconds.
$ if test -n "$name"; then
…    echo "Name: $name."
… fi
```

We can emulate their respective behaviours in POSIX shell, albeit with a lot more code for `-t`. Here is a script fragment as example:
<!--TODO: put these in snip/: emu_read_u.sh and emu_read_t.sh. -->

```sh
# Emulate `read -u` behaviour.
#
exec 3< input.txt                 #←open file to descriptor `3`.
read -r line <&3                  #←read one line from file.
echo "1st line: $line"
exec 3<&-                         #←close file descriptor `3`.

# Emulate ‘`read -t` ‹timeout›’ behaviour:
#
trap 'echo "Timeout! "' ALRM      #←setup signal handler.
(sleep 5 && kill -ALRM $$) &      #←send signal after 5s.
bg_timer_id=$!                    #←background process id.
read -r name
trap - ALRM                       #←cancel signal handler.
kill $bg_timer_id >/dev/null 2>&1 #←kill background process.
if test -n "$name"; then
   echo "Name: $name."
fi
```

We could have used [**`timeout(1)`**][man7-timeout1], for `-t` emulation, but that is also not a POSIX standard command.

<!--TODO: show how to combine `while`, `IFS=‥ and `read` to read
          from standard input, or arbitrary files until EOF with
          reference to `line_by_line.sh` and related. -->

[man7-read1p]:
   https://man7.org/linux/man-pages/man1/read.1p.html
   "man7/read(1p) — Read from standard input into shell variables"
[ss64-bash-read]:
   https://ss64.com/bash/read.html
   "SS64/bash — read — Read one line from standard input to variables"
[man7-timeout1]:
   https://man7.org/linux/man-pages/man1/timeout.1.html
   "man7/timeout(1) — Run a command within a time limit"

# Script Arguments

A script can be passed arguments like any ‹*command*›. This is possible regardless of whether this script is [executable][idgh-wiki-perms-exe] or not. When you pass the ‹*script*› name as argument to a shell, you can still pass arguments to it.

If you *also* want to pass options to the shell before the ‹*script*› name, you must have a single `--` option before the ‹*script*› name. This will cause the interpreting shell to ignore any script options that you may pass to the ‹*script*›.

```sh
$ ‹script› ‹args›
$ sh ‹script› ‹args›
$ bash ‹script› ‹args›
$ sh ‹options› -- ‹script› ‹opts› ‹args›
```

## Argument Variables

Shells provide some special variable or *parameters* a script can use to obtain information about arguments, and to access those arguments.

 * **`$#`** &nbsp; ← &nbsp; Number of arguments. Can be `0`.
 * **`$*`** &nbsp; ← &nbsp; Expand to all arguments.
 * **`$@`** &nbsp; ← &nbsp; Expand to all arguments, quoted.
 * **`$0`** &nbsp; ← &nbsp; Name of the script.
 * **`$1`**…**`$9`** &nbsp; ← &nbsp; Arguments 1 to 9.
 * **`${‹n›}`** &nbsp; ← &nbsp; In **bash** and **zsh** only: access argument ‹*n*›umbers greater than 9.

You can find examples of these variables in the [`misc/showargs.sh`][idgh-shs-misc-showargs_sh] example script, but here is a simple script, that only uses one technique to access and display all the arguments.

```sh
#!/usr/bin/env sh
# Display all arguments passed to script
printf "Script: $0"
if [ $# -eq 0 ]; then
   echo " - No arguments"
   exit
fi
echo " - $# argument(s)"
num=1
for arg in "$@"; do
   echo "Arg $num: $arg"
   num=$((num+1))
done
```

[idgh-shs-misc-showargs_sh]:
   https://github.com/incusdata/shs1st/tree/main/misc#showargssh--show-script-arguments 
   "GitHub — Incus Data / Shell Script First / Miscellaneous / showargs.sh"

## Script Options

[Command-line options][idgh-shs1st-wiki-concepts-clopts] can be passed to a script, since the are ‘just arguments’, but start with a hyphen (*dash*/*minus*:`-`). We can manually check for these options, or use utilities like [**`getopt(1)`**][man7-getopt1], or [**`getopts(1p)`**][man7-getopts1p] (POSIX-compliant).

[man7-getopt1]:
  https://www.man7.org/linux/man-pages/man1/getopt.1.html 
  "man7/getopt(1) — Parse command-line options (enhanced)"
[man7-getopts1p]:
   https://man7.org/linux/man-pages/man1/getopts.1p.html
   "man7/getopts(1p) — Parse short and long options"
[idgh-shs1st-wiki-concepts-clopts]:
   https://github.com/incusdata/shs1st/wiki/01-Basic-Concepts#command-line-options
   "GitHub — Incus Data / Shell Script First / Basic Concepts # Command-Line Options"

### Using `getopt`

We can easily handle [command-line options][idgh-shs1st-wiki-concepts-clopts] using the [**`getopt(1)`**][man7-getopt1] command, which was designed to be used in a loop. Before the loop, you need to set up the valid options. Versions of `getopt` can support long options, while the POSIX [**`getopts(1p)`** command][man7-getopts1p] can only handle short options. 

&nbsp;&nbsp;&nbsp;&nbsp; `‹opt-var›=$(getopt -o ‹options› -- "$@"`)<br/>
&nbsp;&nbsp;&nbsp;&nbsp; `eval set -- "$‹opt-var›"`

* `‹opt-var›` &nbsp; ⇒ &nbsp; arbitrary variable, often called `OPTS`.
* `‹options›` &nbsp; ⇒ &nbsp; list of valid short options; those that require an argument, must be followed by a colon (`:`). 

```shs
OPTS=$(getopt -o vhi:o: -- "$@")
eval set -- "$OPTS"
```

The `vhi:o:` part means that the script will accept 4 valid options:

 * `v` &nbsp; ← &nbsp; a flag, off by default.
 * `h` &nbsp; ← &nbsp; a flag, off by default.
 * `i:` &nbsp; ← &nbsp; requires an option argument.
 * `o:` &nbsp; ← &nbsp; requires an option argument

The next part involves an *infinite loop*, which we can implement with `while true` or `while [ 1 ]`. Inside the loop, we normally use a `case` statement to match options. Take note of these considerations:

 * Combined options are automatically split into separate options.

 * Options that require an argument, will find their argument in `$2`.

 * We must remove a processed option with `shift` for flags, or `shift 2`, if an options used `$2` as an argument.

 * We need to `break` out of the infinite loop when an options matches `--` (either supplied by `getopt`, or by the user).

```sh
while true; do
   case "$1" in
      -v) verbose=false                #←flag.
      -i) input="$2"                   #←options with argument.
      ...                              #←other options.
      --) shift; break ;;              #←stop option parsing.
   esac
done
```

See [**`getopt_demo.sh`**][idgh-shs1st-misc-getopt_demo_sh] for an example script.

[idgh-shs1st-misc-getopt_demo_sh]:
   https://github.com/incusdata/shs1st/tree/main/misc#getopt_demosh--options-example
   "GitHub — Incus Data / Shell Script First / Miscellaneous / Short Options Example"

### Using `getopts`

The POSIX [**`getopts`**][man7-getopts1p] only handles short options, and any command-line arguments not associated with options, must appear *after* any options. It is designed to be used as a ‹*command*› for the `while` loop:

&nbsp;&nbsp;&nbsp;&nbsp; **`while getopts ‹options› ‹var›; do`** …

 * `‹options›` &nbsp; ⇒ &nbsp; short options as [above](#using-getopt).
 * `‹var›` &nbsp; ⇒ &nbsp; arbitrary variable name to contain options.

For each iteration, `‹var›` will contain an option. There is not need to use `shift`, and an option's argument can be found in `$OPTARG`. The `$@` variable is not modified. To remove options in order to access trailing arguments, we need to `shift` by `$OPTIND-1`:

&nbsp;&nbsp;&nbsp;&nbsp; **`shift $((OPTIND-1))`**

See [**`getopts_demo.sh`**][idgh-shs1st-misc-getopts_demo_sh] for an example script.

[idgh-shs1st-misc-getopts_demo_sh]:
   https://github.com/incusdata/shs1st/tree/main/misc#getopt_demosh--posix-options
   "GitHub — Incus Data / Shell Script First / Miscellaneous / POSIX Options"

## True & False

Apart from the commands **`true`** and **`false`**, we also have the colon: **`:`** as an alias for **`true`**. It is often seen in script examples:

```sh
: ; echo $?
if : ; then echo "TRUE"; fi
while :; do
    print "Infinite loop"
done
```

Strangely enough, **`:`** can syntactically be followed by arguments which are ignored, leading to examples like this:

```sh
if : true; then echo "TRUE"; else echo "FALSE"; fi
```
Which is nonsensical, since the following will also output `TRUE`:

```sh
if : false; then echo "TRUE"; else echo "FALSE"; fi
if : blah blah blah; then echo "TRUE"; else echo "FALSE"; fi
```

There seems to be little practical use for the **`:`** being an alias for **`true`**, in addition to ‘consuming’ all arguments; but then, the **`true`** command also ignores any arguments you pass. You can use either to make long ‘comments’:

```sh
: ' This is effectively a comment thats spans
    many lines, but has no practical effect
    otherwise; it is ignored by the shell.'
```
