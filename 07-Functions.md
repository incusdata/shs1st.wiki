Functions are ‹*command*›s, but are stored in the [environment][basic-proc-env]. One can think of the function name as the ‹*key*› and the function ‘body’ as the ‹*value*› in the set of ‹*key*›/‹*value*› pairs that constitute an environment.

# Basic Syntax

The basic POSIX-compatible syntax for a ‹*function*› requires a name (‹*ident*›ifier) and a ‹*body*›, separated by empty parentheses:

 * ‹*function*› &nbsp; ⇒ &nbsp; ‹*ident*› **`()`** ‹*body*›
 * ‹*body*› &nbsp; ⇒ &nbsp; **`{`** ‹*command*› … **`}`**

A newline or semicolon must precede the closing curly brace. As with all command-lines, leading spaces are ignored.

The ‹*body*› may be defined as a sub-shell, by using parentheses as delimiters, instead of curly braces:

 * ‹*body*› &nbsp; ⇒ &nbsp; **`(`** ‹*command*› … **`)`**

This is not very efficient, and thus not very common.

An alternative function definition syntax is available in **bash** and **zsh**, but should be avoided if portability is a concern:

 * **`function`** ‹*ident*› **`{`** ‹*command*› … **`}`**

[basic-proc-env]:
   01-Basic-Concepts#process-environment
   "01 Basic Concepts — Process Environment"

# Defining Functions

Typically, functions are not defined on one line, and the ‹*command*›s are indented. The syntax for a typical function, split across lines, is then:

 * ‹*ident*› **`() {`**  
   &nbsp;&nbsp;&nbsp;&nbsp; ‹*command*›  
   &nbsp;&nbsp;&nbsp;&nbsp; …  
   **`}`**

The closing curly brace may be indented, if that is your style. The **bash** shell does allow a `function` keyword before the ‹*ident*›ifier; but this is not recommended.

We do not often define functions on the command line, but there is no reason *not* to, should we want a temporary function:

```sh
$ greet () { echo "Hello, from function!"; }
$ type greet         #⇒greet is a function …
$ greet              #⇒Hello, from function!
```

Even on the command-line, a function can be written on separate lines. Keep in mind that leading spaces are ignored; you can thus use whatever indentation style you prefer (or none at all — choose a style, and remain consistent).

```sh
$ greet () {
…    echo "Hello, from function!"
…    }
$ greet
$ greet ()
… {
… echo "Hello, from function!"
… }
$ greet
$ greet ()
… {  echo "Hello, from function!"
… }
$ greet
```

Function names (‹*ident*›ifiers) are only available in the current shell's environment. More on that [later](#function-exports). Functions can be redefined, just like an existing environment variable can get a new value.

# Removing Functions

A function can be removed from the environment, just like a variable, with the [**unset** built-in][man7-unset1p]. This will not work if a variable with the same name exists — only the variable will be removed. This is **bash**-specific behaviour. POSIX shells, including **bash**, all support the `-f` option.

* [**unset**][man7-unset1p] `-f` ‹*ident*›

> **IMPORANT** — In **zsh**, you *have* to use ‘[**unset**][man7-unset1p] `-f` ‹*ident*›’ to remove the function; otherwise is will have no effect.

It is not common to remove functions, but you may find a need for this.

[man7-unset1p]:
   https://www.man7.org/linux/man-pages/man1/unset.1p.html
   "man7/Linux — unset(1p) — Unset values and attributes of variables and
   functions"

# Function Reuse

A script containing functions can be sourced with ‘**.**’ ([**dot(1p)**][man7-dot1p]) or [**source**][ss64-source] commands — keeping in mind that [**source**][ss64-source] is not defined in the POSIX standard. This way you can create a function ‘library’, which can be sourced by different scripts.

##### libgreet.sh

```sh
# function ‘library’ script. no shebang/hash-bang line.
greet () {
   who="World"
   if [ -n "$1" ]; then who="$1"; fi
   echo "Hello, ${who}!"
   unset who
   }
cursorbar() {
   printf "\x1B[5 q\x1B]12;#00FF00\x1B\\"
   }
termtitle() {
   if [ -n "$1" ]; then
      printf "\x1B]2$1\a"
   fi
   }
```

The [**libgreet.sh**](#libgreetsh) file can be sourced on the command-line. That will make those functions defined in the script available to call. The [**libgreet.sh**](#libgreetsh) script is assumed to be in the current directory. The example session below loads the ‘library’, calls a function, and finally removes all functions. It is not common to immediately remove sourced functions, but we did not want to pollute your environment unnecessarily.

```sh
$ . ./libgreet.sh           #←or: `source ./libgreet.h`
$ greet                     #⇒Hello, World!
$ greet MOON                #⇒Hello, MOON!
$ for f in greet cursorbar termtitle; do unset -f "$f"; done
```

If you set the executable bit on a function library like [**libgreet.sh**](#libgreetsh), and ensure it can be found via the **PATH** environment variable; you can use [**command(1p)**][man7-command1p] with its `-v` option, together with **`.`**, to conveniently source scripts:

```sh
$ chmod a+x $HOME/work/scripts/libgreet.sh
$ cd ~/.local/bin
$ ln -s $HOME/work/scripts/libgreet.sh libgreet.sh
$ cd "$OLDPWD"
$ . $(command -v libgreet.sh)
$ greet WORLD
```

Sourcing scripts containing functions as above, works just as well in a script.

[man7-dot1p]:
   https://man7.org/linux/man-pages/man1/dot.1p.html
   "dot(1p) — . — Execute commands in the current environment"
[ss64-source]:
   https://ss64.com/bash/source.html
   ". ‖ source — Read and execute commands in the current shell context"
[man7-command1p]:
   https://man7.org/linux/man-pages/man1/command.1p.html
   "man7/command(1p) — Execute a simple command"

## Function Exports

Only **bash** supports exporting a function in non-POSIX mode. This is generally not considered a good idea. If a function is [**export**][man7-export1p]ed, (with the `-f` option), it will be available in the environments of sub-shells, or other child processes.

```sh
$ bash                     #¬ensure we are running bash.
$ env | grep 'greet'       #⇒
$ export -f greet
$ env | grep 'greet'       #⇒ … greet() …
$ bash ; greet ; exit      #←greet available in subshell.
$ exit                     #←back to original shell.
```

[man7-export1p]:
   https://man7.org/linux/man-pages/man1/export.1p.html
   "export(1p) — Set the export attribute for variables"

# Function Arguments

Just like scripts, functions can access arguments passed to them. Functions are ‹*command*›s, and arguments passed to them, follow normal command-line argument rules.

Function get their own copies of the special argument variables: **`$#`**, **`$@`**, **`$*`**, and **`$0`**…**`$9`**. The **bash** shell allows: **`${N}`** syntax, where `N` can be used for argument numbers greater than `9`.

The **`$0`** variable contains the name of the script used to call the function.

It is not possible for a function to access the caller's special argument variables. All other variables are available, whether exported or not.

```sh
$ demo () {
…    if [ -n "$1" ]; then
…       echo "Args: (\$#) = $#"
…       for arg in "$@"; do
…          echo "   Arg: $arg"
…       done
…    else
…       echo "No arguments"
…    fi
… }
$ demo                        #⇒No arguments
$ demo ABC "DEF GHI"          #⇒Args: ($#) = 2 …
```

As you can see, calling `demo` is indistinguishable from calling other ‹*command*›s.

# Local Variables

Since the shell command language uses [dynamic scope][w-scope-dyn], it has no concept of ‘block scopes’ or ‘nested scopes’. Defining a variable inside a function body, will make that variable available to all commands following a call to the function. A function may even [**export**][man7-export1p] a variable.

```sh
$ echo $VAR                   #⇒
$ foo () {
…    VAR=123
…    echo "foo: VAR=$VAR"
…    }
$ foo                         #⇒foo: VAR=123
$ echo VAR=$VAR               #⇒VAR=123
```

> **WARNING** — Care should be taken when defining and setting variables inside
  functions. This can easily create difficult to find bugs in larger scripts.

[Several shells][so-sh-local] *do* support the concept of function-scoped, i.e., *local*, variables; but the syntax is not uniform, nor supported by POSIX at all. If portability is not a major concern, take note hat Almquist shells like **ash**, **dash** support the [**local**][ss64-local] keyword, as do **bash**, **zsh** and some Unix shells.

```sh
$ foo () {
…    local lvar=123
…    echo "foo's lvar=$lvar"
…    }
$ foo                                #⇒foo's lvar=123
$ echo lvar                          #⇒
```

The only really portable alternative, is to [**unset**][man7-unset1p] variables created in the function.

```sh
$ foo() {
…    lvar=123
…    echo "foo's lvar=$lvar"
…    unset lvar
…    }
$ foo                                #⇒foo's lvar=123
$ echo lvar                          #⇒
```

If you can risk the non-POSIX-compliance, we recommend you use [**local**][ss64-local]. It works with the **sh** shell on most Linux distributions.

[man7-unset1p]:
   https://man7.org/linux/man-pages/man1/unset.1p.html
   "unset(1p) — Unset values and attributes of variables and functions"
[so-sh-local]:
   https://unix.stackexchange.com/a/493743
   "StackOverflow — List of shells that support `local` keyword for defining
   local variables"
[w-scope-dyn]:
   https://en.wikipedia.org/wiki/Scope_(computer_science)#Dynamic_scope
   "Wikipedia — Scope (computer science) # Dynamic Scope"
[ss64-local]:
   https://ss64.com/bash/local.html
   "SS64 — Bash — local (create local variables)"

# Function Results

A shell function is a bit of a misnomer with respect to how the term *function* is used in programming languages. A shell function does not ‘result’ in, or ‘return’, a value. At most, it can ‘return’ an exit code. To return ‘results’ then, we have limited options:

 * return an exit code as a ‘result’;

 * write ‘result’ text to standard output (must be captured using command
   substitution by the caller);

 * save the ‘result’ in an environment variable.

We shall look at each of these options in turn.

## Exit Code Results

By default: when a function returns after a call, the **`$?`** special variable will contain the exit code of the last command run inside the function. Otherwise: Functions can explicitly ‘return’ an exit code using the [**return**][man7-return1p] built-in:

 * [**return**][man7-return1p]
 * [**return**][man7-return1p] &nbsp; ‹*exit-code*›

Effectively, every function has an implicit [**return**][man7-return1p] at the end; but the syntax allows an explicit [**return**][man7-return1p] command. Without an argument, [**return**][man7-return1p] will return the exit code of the previous command.

```sh
$ demo() { ls xxx; }               #←return `ls` exit code.
$ demo; echo $?                    #⇒2
$ demo() { ls xxx; return; }       #←return `ls` exit code.
$ demo; echo $?                    #⇒2
```

A ‘[**return**][man7-return1p]’ or ‘**[return][man7-return1p]** ‹*exit-code*›’ can appear anywhere; even multiple times, but no commands after a [**return**][man7-return1p] will execute.

[man7-return1p]:
   https://man7.org/linux/man-pages/man1/return.1p.html
   "return(1p) — Return from function or sourced script"

## Standard Output Results

A function can ‘return’ a result by writing it to standard output using commands like [**echo(1p)**][man7-echo1p] or [**printf(1p)**][man7-printf1p]. These commands write text to standard output. We can use command substitution to ‘capture’ the standard output of *any* command, including functions.

```sh
$ demo() { echo "A RESULT"; }
$ echo "Result: $(demo)"           #⇒Result: A RESULT
$ result="$(demo)"
$ echo "Result: $result"           #⇒Result: A RESULT
```

This the technique with the fewest surprises and hidden behaviours; as long as the caller uses command-substitution.

[man7-echo1p]:
   https://man7.org/linux/man-pages/man1/echo.1p.html
   "echo(1p) — Write arguments to standard output"
[man7-printf1p]:
   https://man7.org/linux/man-pages/man1/printf.1p.html
   "printf(1p) — Write formatted result to standard output"

## Result Variables

From the start, we should state that this technique is not a good one. But, you may find use for it in simple scripts, or come across its use in other scripts.

When a variable is defined inside a function ‹*body*›, it has the same behaviour as if it was defined *outside* the function — dynamic scoping at work.

```sh
$ unset MY_VAR                    #←just in case it exists.
$ demo() { MY_VAR="A RESULT"; }   #←create `MY_VAR`.
$ demo; echo "Result: $MY_VAR"    #⇒Result: A RESULT
```

A function can even [**export**][man7-export1p] a variable. Again: this has limited use and can create problems in larger scripts.

You can also decide to pass the name of a variable to a function. The function can then store its result in the variable named. For this to work in POSIX-compliant shells, we need the rather unsafe [**eval**][man7-eval1p] command.

```sh
#!/usr/bin/env sh
demo() { eval "$1"'="A RESULT"' }
demo RES; echo "Result: $RES"     #⇒Result: A RESULT
```

In practice, you must be careful with [**eval**][man7-eval1p] and sanitise any expansions. In the function above, for example, you should make sure that `$1` contains a valid variable name, and not some other code.

The **bash** and **zsh** shells allow for *indirect* variable expansion:

&nbsp;&nbsp;&nbsp;&nbsp; `${!‹varname›}`

The value of ‹*varname*› should contain the name of a variable whose value you want to expand. This cannot however be used for assignment… you still have to use [**eval**][man7-eval1p]. In the example below, we use a regular expression to validate the first argument, which should be a variable name.

```sh
#!/usr/bin/env bash
#
demo() {
   R="$1"
   if [[ $R =~ ^[_a-zA-Z][_a-zA-Z0-9]*$ ]]; then
      eval "$R='A RESULT!'"
   else
      1>&2 echo "Bad variable name: '$R'"
      return 1
   fi
   echo "$R = ${!R}"              #←indirection example.
   }

demo "rm -rf /;X"                 #⇒Bad variable name…
demo RV                           #⇒RV = A RESULT
echo "RV = $RV"                   #⇒RV = A RESULT
```

To get the expansion of a variable whose name is in ‹*varname*› in POSIX shells, you have to use [**eval**][man7-eval1p]. The [**eval**][man7-eval1p] itself does not output anything, so you must evaluate the **echo** command.

```sh
realvar="REAL VALUE"
varname=realvar
eval echo "$varname = \${$varname}"
```

Note that you can pass multiple arguments to [**eval**][man7-eval1p].

[man7-eval1p]:
   https://man7.org/linux/man-pages/man1/eval.1p.html
   "eval(1p) — Construct command by concatenating arguments"

## Exit in Function

It is possible to terminate a script by calling the [**exit(1p)**][man7-exit1p] command; either with a simple ‘[**exit**][man7-exit1p]’, or with ‘[**exit**][man7-exit1p] ‹*exit-code*›’. The script will then terminate, and its exit code will be either the exit code of the previous command, or ‹*exit-code*› if the second variant is used.

```sh
#!/usr/bin/env sh
#
func_exit() { exit 123; }           #←exits script.
echo "Before func_exit call ($?)"
func_exit                           #←call function.
echo "After func_exit call ($?)"    #←never reached.
```

[man7-exit1p]:
   https://man7.org/linux/man-pages/man1/exit.1p.html
   "exit(1p) — Cause the shell or script to exit"

