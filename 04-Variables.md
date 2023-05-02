The keys in [environment][idgh-shs1st-concepts-proc-env] key/value pairs, are called [environment variables][w-env-var]; or just *variables*. Variables can be ‘private’ to a process, which means child processes do not inherit them. Variables can be marked for ‘export’, which means they *will* be inherited by child processes. Note that bash documentation refers to variables as: *parameters*.

# Features

Variables are case-sensitive (not on Windows though). Traditionally, exported environment variables names are written in all capital letters. Variables we define in scripts, and are not to be exported, we normally name with all lower case letters.

Some variables are used by the operating system and/or shell. They should not be modified without understanding their meaning. Some shells, have their own set of special variables. Third party programs, may also document special environment variables they will recognise.

****
**TERMINOLOGY**: We say a variable is **unset**, if it does not exist. A variable that *does* exist, may contain ‘nothing’; we say such a variable is *empty* or contains *null*.
****


[idgh-shs1st-concepts-proc-env]:
   01-Basic-Concepts#process-environment
   "GitHub — Incus Data / Shell Script First / Basic Concepts / Process
   Environment"
[w-env-var]:
   https://en.wikipedia.org/wiki/Environment_variable
   "Wikipedia — Environment Variable"

# Managing Variables

We can create, inspect, expand and remove variables. They can be set for a command and its child processes on the command-line with the [**`env`**][man7-env1] built-in.

[man7-env1]:
   https://man7.org/linux/man-pages/man1/env.1.html
   "man7/env(1) — Run a program in a modified environment" 

## Creating & Removing

Environment variables can be created with: ‘‹*var*›**`=`**‹*value*›’. If the ‹*var*›iable already exists, its ‹*value*› will be changed. There cannot be spaces around the equal sign (**`=`**). Double quotes can surround the ‹*value*›, but are not stored.

 * **`‹var›=‹value›`**
 * **`‹var›="‹value›"`** 

There are other ways to create variables, for example: by using [**`export`**](#exporting-variables); or by using some shell extensions like **bash**'s **`let`**.

A variable can be removed from the environment with the [**`unset`** built-in][man7-unset1p]: ‘**`unset`** ‹*var*›’. This applies to both ‘private’ and ‘exported’ variables. Assigning null to a variable: ‘‹*var*›`=`’, does not remove it from the environment.

[man7-unset1p]:
   https://man7.org/linux/man-pages/man1/unset.1p.html
   "man7/unset(1p) — Unset values and attributes of variables and functions"

## Finding Variables

We can check if a variable is in the environment using the [**`set(1p)`** built-in][man7-set1p] with no arguments or options. All environment variables and functions are displayed; exported or not.

To find a variable in the environment, we can pipe **`set`**'s output to [**`grep(1)`**][man7-grep1]:

```sh
$ XXXXX=ZZZZZ                #←create unexported variable
$ set | grep XXXXX           #←find variable.
$ unset XXXXX                #←remove variable.
```

The [**`env(1)`**][man7-env1] command without arguments will only show *exported* variables.

```sh
$ XXXXX=ZZZZZ                #←create unexported variable
$ env | grep XXXXX           #←not found.
$ export XXXXX               #←set export attribute.
$ env | grep XXXXX           #←found variable.
$ unset XXXXX                #←remove variable.
```

[man7-set1p]:
   https://man7.org/linux/man-pages/man1/set.1p.html
   "man7/set(1p) — Set or unset options and positional parameters"
[man7-grep1]:
   https://man7.org/linux/man-pages/man1/grep.1.html
   "man7/grep(1) — Print lines that match patterns"

## Exporting Variables

Only exported variables are available in child processes. To export a variable, we have a number of options, all involving the [**`export(1p)`**][man7-export1p] keyword:

 * **`export ‹var›`**
 * **`export ‹var₁› ‹var₂› …`**
 * **`export ‹var›=‹value›`**
 * **`export ‹var₁›="‹value₁›" var₂=‹value₂› …`**

The last will create the ‹*var*›iable, if it does not exist, *and* mark it for export — an all-in-one service.

Shells do not support the concept of *block [scope][w-scope]*. Variables are [dynamically scoped][w-scope-dyn]. This means, for example, that a function can create a variable, which will then be visible after the call in the same script. A function can even export a variable.

[man7-export1p]:
   https://www.man7.org/linux/man-pages/man1/export.1p.html
   "man7/export(1p) — Set the export attribute for variables"
[w-scope]:
   https://en.wikipedia.org/wiki/Scope_(computer_science)
   "Wikipedia — Scope (computer science)"
[w-scope-dyn]:
   https://en.wikipedia.org/wiki/Scope_(computer_science)#Dynamic_scope
   "Wikipedia — Scope (computer science) # Dynamic Scope"

# Variable Expansion

The value of a variable can be obtained, or [expanded][brm-spex], using the dollar sign (**`$`**): ‘**`$`**‹*var*›’. This expansion will also take place if the syntax appears inside double quoted strings; in this case, it might be safer to use a less potentially ambiguous syntax: ‘**`${`**‹*var*›**`}`**’.

The process of expanding variables inside strings, is often called [interpolation][w-str-interpolation] or *string interpolation*.

The expansion of empty (having no value), or non-existent variables, will not be an error — they will simply result in nothing:

```sh
$ echo "|$DONTEXIST|"      #⇒||
$ EMPTY_VAR=
$ echo "|$EMPTY_VAR|"      #⇒||
```

## POSIX Expansions

POSIX provide a limited **`${`**…**`}`** expansion syntax, while **bash** & **zsh** (especially), and potentially other shells; may offer more expansion variations.

 * **`:-`** — **`${‹var›:-‹value›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; expands to ‹*value*›, if ‹*var*› is unset or null (empty); else expands to ‹*var*›:

   ```sh
   $ MYVAR=ABC;   echo ${MYVAR:-DEF}             #⇒ABC
   $ MYVAR=;      echo ${MYVAR:-"DEF GHI"}       #⇒DEF GHI
   $ unset MYVAR; echo ${MYVAR:-"DEF GHI"}       #⇒DEF GHI
   ```

* **`-`** — **`${‹var›-‹value›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; expands to ‹*value*›, only if ‹*var*› is **unset**; else expands to ‹*var*›:

   ```sh
   $ MYVAR=ABC;   echo "|${MYVAR-DEF}|"          #⇒|ABC|
   $ MYVAR=;      echo "|${MYVAR-DEF}|"          #⇒||
   $ unset MYVAR; echo "|${MYVAR-DEF}|"          #⇒|DEF|
   ```

* **`:=`** — **`${‹var›:=‹value›}`** &nbsp;&nbsp; ⇒  &nbsp;&nbsp; expands to ‹*value*› **and** assigns to ‹*var*›, only if ‹*var*› is **unset** or null:

   ```sh
   $ MYVAR=ABC;   echo "|${MYVAR:=DEF}|$MYVAR|"  #⇒|ABC|ABC|
   $ MYVAR=;      echo "|${MYVAR:=DEF}|$MYVAR|"  #⇒|DEF|DEF|
   $ unset MYVAR; echo "|${MYVAR:=DEF}|$MYVAR|"  #⇒|DEF|DEF|
   ```

* **`:?`** — **`${‹var›:?‹value›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; prints ‹*value*› to standard error, only if ‹*var*› is unset or null; otherwise will expand to ‹*var*›'s value.

  Note that `X` below is not set when there is an error (`MYVAR` being unset or null). The `Error` value only ever appears as a message on standard error: `MYVAR: Error`.

   ```sh
   $ MYVAR=ABC;   X="${MYVAR:?Error}"
   $ echo $X                                     #⇒ABC
   $ MYVAR=;      X="${MYVAR:?Error}"            #⇒MYVAR: Error
   $ echo $X                                     #⇒ABC
   $ unset MYVAR; X="${MYVAR:?Error}"            #⇒MYVAR: Error
   $ echo $X                                     #⇒ABC
   ```

 * **`?`** — **`${‹var›?‹value›`}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; prints ‹*value*› to standard error, only if ‹*var*› is unset; otherwise will expand to ‹*var*›'s value.

   ```sh
   $ MYVAR=ABC;   X="${MYVAR?Error}"
   $ echo "|$X|"                                 #⇒|ABC|
   $ MYVAR=;      X="${MYVAR?Error}"
   $ echo "|$X|"                                 #⇒||
   $ X=ABC; unset MYVAR; X="${MYVAR?Error}";     # MYVAR: Error
   $ echo "|$X|"                                 #⇒|ABC|
   ```

 * **`:+`** — **`${‹var›:+‹value›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; expands to ‹*value*› only if ‹*var*› is set *and* non-null (not empty).

   ```sh
   $ MYVAR=ABC;   echo "|${MYVAR:+DEF}|$MYVAR|"  #⇒|DEF|ABC|
   $ MYVAR=;      echo "|${MYVAR:+DEF}|$MYVAR|"  #⇒|||
   $ unset MYVAR; echo "|${MYVAR:+DEF}|$MYVAR|"  #⇒|||
   ```

 * **`+`** — **`${‹var›+‹value›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; expands to ‹*value*› only if ‹*var*› is set (with null or non-empty value). 

   ```sh
   $ MYVAR=ABC;   echo "|${MYVAR+DEF}|$MYVAR|"  #⇒|DEF|ABC|
   $ MYVAR=;      echo "|${MYVAR+DEF}|$MYVAR|"  #⇒|DEF||
   $ unset MYVAR; echo "|${MYVAR+DEF}|$MYVAR|"  #⇒|||
   ```

 * **`#`** — **`${‹var›#‹pattern›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; removes shortest matching prefix ‹*pattern*› from ‹*var*›iable.

   ```sh
   $ MYVAR=ABCDEFCHI; echo "|${MYVAR#A*C}|"     #⇒|DEFCHI|
   ```
 
 * **`##`** — **`${‹var›##‹pattern›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; removes longest matching prefix ‹*pattern*› from ‹*var*›iable.
 
   ```sh
   $ MYVAR=ABCDEFCHI; echo "|${MYVAR#A*C}|"     #⇒|CHI|
   ```
 
 * **`%`** — **`${‹var›%‹pattern›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; removes shortest matching suffix ‹*pattern*› from ‹*var*›iable.
 
   ```sh
   $ MYVAR=ABCDEFCHI; echo "|${MYVAR%C*}|"     #⇒|ABCDEF|
   ```
 
 * **`%%`** — **`${‹var›%%‹pattern›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; removes longest matching suffix ‹*pattern*› from ‹*var*›iable.
 
   ```sh
   $ MYVAR=ABCDEFCHI; echo "|${MYVAR%%C*}|"     #⇒|AB|
   ```

 * **`${#‹var›}`** &nbsp;&nbsp; ⇒ &nbsp;&nbsp; expands to length of ‹*var*›iable.

[w-str-interpolation]:
   https://en.wikipedia.org/wiki/String_interpolation
   "Wikipedia — String Interpolation"
[brm-spex]:
   https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
   "Bash Manual — 3.5.3 Parameter Expansion"

## Bash & Zsh Expansions

Both Bash and Zsh shells have expanded variable or *parameter* expansion syntax that goes beyond the POSIX standard. These expansions are not limited to variables. Here is a description of these extensions.

Variable or *parameter* substitution allows the user to manipulate the values of variables. The syntax for these extended substitutions is:

&nbsp;&nbsp;&nbsp;&nbsp; **`${‹var›/‹flag›‹pattern›/‹string›}`**

where ‹*var*› is the name of a variable, and ‹*flag*› is empty, or one of: **`/`**, **`#`**, **`%`**.

 * **`/`**…**`/`** — **`${‹var›/‹pattern›/‹string›}`**  
   This is performs *pattern substitution*. It substitutes the value of ‹*var*›iable with ‹*string*› after replacing the first occurrence of ‹*pattern*› with ‹*string*›.

   ```sh
   $ var="hello world"
   $ echo ${var/o/u}          #⇒hullo world
   ```

 * **`//`**…**`/`** — **`${‹var›//‹pattern›/‹string›}`**  
   This is similar to the previous extension, but it replaces all occurrences of ‹*pattern*› with ‹*string*›.

   ```sh
   $ var="hello world"
   $ echo ${var//o/u}         #⇒hellu wurld

 * **`/#`**…**`/`** — **`${‹var›/#‹pattern›/‹string›}:`**  
   This form of variable substitution substitutes the value of ‹*var*›iable with ‹*string*› if ‹*pattern*› matches the beginning of the value of ‹*var*›.

   ```sh
   $ var="hello world"
   $ echo ${var/#he/she}      #⇒shello world
   ```

 * **`/%`** — **`${‹var›/%‹pattern›/‹string›}`**  
   This form of parameter substitution substitutes the value of ‹*var*›iable with ‹*string*› if ‹*pattern*› matches the end of the value of ‹*parameter*›.

   ```sh
   $ var="hello world"
   $ echo ${var/%ld/lp}       #⇒hello worlp
   ```

As always, avoid these extensions if portability and POSIX-compliance is a concern.

## Command Variables

It is possible to create environment variables before a ‹*command*› on the command-line, using the **`set`** built-in. There are in fact two options:

 * **`set ‹var›=‹value› ‹command› …`**
 * **`‹var›=‹value› ‹command› …`** 

If **`env`** is a built-in, as it is in most shells, these two command-line are equivalent. They automatically export the ‹*var*›iable for the ‹*command*› process, but not in the current shell session. The ‹*var*›iable will thus be visible in the child process, and its own child processes it may spawn.

More than one variable can be set this way:

```sh
$ env VAR1=VAL1 VAR2=VAL2 sh -c 'echo "$VAR1 $VAR2"'
$ VAR1=VAL1 VAR2=VAL2 sh -c 'sh -c echo "$VAR1 $VAR2"'
```

## Other Options 

In [arithmetic expansions][idgh-shs1st-arith-aexp], variables can also be modified or created. The **bash** and **zsh** shells provide two extensions to the syntax, which can also assign to variables. See the [`let` command][idgh-shs1st-arith-let] and [arithmetic evaluation][idgh-shs1st-arith-aeval] for non-POSIX ways to not only [perform shell arithmetic][idgh-shs1st-arith], but also to define and assign variables.

[idgh-shs1st-arith-let]:
   05-Shell-Arithmetic#bash--z-shell-let
   "GitHub — Incus Data / Shell Script First / Wiki / Shell Arithmetic # Bash & Zsh let"
[idgh-shs1st-arith]:
   05-Shell-Arithmetic
   "GitHub — Incus Data / Shell Script First / Wiki / Shell Arithmetic"
[idgh-shs1st-arith-aexp]:
   05-Shell-Arithmetic#arithmetic-expansion
   "GitHub — Incus Data / Shell Script First / Wiki / Shell Arithmetic # Arithmetic Expansion"
[idgh-shs1st-arith-aeval]:
   05-Shell-Arithmetic#arithmetic-evaluation
   "GitHub — Incus Data / Shell Script First / Wiki / Shell Arithmetic # Arithmetic Evaluation"

