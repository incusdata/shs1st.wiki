Welcome to the ‘[Shell Script First][idgh-shs1st]’ &#x1F40C; &#x2712; &#x1F947; Wiki . Here you may find notes and links regarding [POSIX][w-posix] shell [scripting][w-shell-script], as it applies to [UNIX-like shells][w-unix-shell]. We regularly reference the POSIX [IEEE Std 1003.1-2017][posix-shell] specification (Shell & Utilities). Extensions as found in [**bash**][w-bash] and [**zsh**][w-zsh] (Z-shell), as well as Linux-specifics, are covered.

Shell scripts are used to automate repetitive tasks, managing configurations and performing maintenance. Save time and effort, by automating complex or repetitive tasks with a single command. Create custom tools and utilities to perform specific tasks unique to your requirements.

In summary, shell scripts can help users save time and effort by automating tasks, managing systems and creating custom tools.

<!--🐌 ✒️ 🥇-->

[idgh-shs1st]:
   https://github.com/incusdata/shs1st
   "GitHub — incusdata/shs1st Repository"
[w-posix]:
   https://en.wikipedia.org/wiki/POSIX
   "Wikipedia — POSIX"
[w-shell-script]:
   https://en.wikipedia.org/wiki/Shell_script
   "Wikipedia — Shell Script"
[w-unix-shell]:
   https://en.wikipedia.org/wiki/Unix_shell
   "Wikipedia — UNIX Shell"
[posix-shell]:
   https://pubs.opengroup.org/onlinepubs/9699919799/utilities/contents.html
   "POSIX — Shell & Utilities: Detailed TOC"
[w-bash]:
   https://en.wikipedia.org/wiki/Bash_(Unix_shell)
   "Wikipedia — Bash (UNIX Shell)"
[w-zsh]:
   https://en.wikipedia.org/wiki/Z_shell
   "Wikipedia — Z shell"

# Introduction

This wiki contain several pages which make [assumptions](#assumptions) regarding the knowledge and command-line proficiency of the reader. We use some potentially ‘unusual’ [conventions](#conventions).

## Assumptions

For the most part, we assume that readers can open a shell in a terminal, and are familiar with the shell's interactive [command-line interface][w-cli] ([REPL][w-repl]); but we may mention not-so-common features some may not be aware of. Similarly, we assume an editor is available — preferably a [programmer's editor][w-code-ed], but [nano][w-nano] will suffice.

[w-cli]:
   https://en.wikipedia.org/wiki/Command-line_interface
   "Wikipedia — Command-Line Interface"
[w-repl]:
   https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop
   "Wikipedia — Read-Eval-Print Loop"
[w-code-ed]:
   https://en.wikipedia.org/wiki/Source-code_editor
   "Wikipedia — Source-code Editor"
[w-nano]:
   https://en.wikipedia.org/wiki/GNU_nano
   "Wikipedia — GNU nano"

## Conventions

Where we indicate a placeholder syntax, for example where a command must appear, we use: ‹*command*›. This means that your must replace ‹*command*› with an actual command (executable program name, shell built-in command, shell keyword, alias, or function).

In syntax specifications, optional parts are enclosed in square brackets: […]. A shell interactive command-line, for example, can be represented as:

&nbsp;&nbsp;&nbsp;&nbsp;‹*command*› [ ‹*options*› ] [ ‹*argument*›<sub>1</sub> ‹*argument*›<sub>2</sub> … ]

A complete and actual command-line session will appear as follows, where the dollar sign (`$`) indicates your *prompt* (it is not to be typed). Command continuation lines will have a `…` ‘prompt’. Where useful, output will be shown with `#⇒ ...`

```sh
$ grep -e "$(whoami)" /etc/passwd
$ hi() {                           #←define a function…
…    echo "Hello!"                 # continued…
… }                                # done.
$ hi                               #⇒Hello!
```

When a command is shown as part of paragraph text, and may be ambiguous, it will be enclosed in single ‘curly quotes’, as in ‘`cd` ‹*path*›’.

Some Unicode characters we use as shorthand:

 * ⇒ — Means: ‘*defined in terms of*’ or ‘*means the following*’.
 * ‖ — Means: ‘*alternate*’ / ‘*alternative*’ / ‘*or*’.
 * ≡ — Means: ‘*equivalent to*’.

For example, here we describe a ‹*command*› succinctly:

&nbsp;&nbsp;&nbsp;&nbsp;‹*command*› ⇒ ‹*keyword*› ‖ ‹*built-in*› ‖ ‹*alias*› ‖ ‹*function*› ‹*program*›

Physical keyboard keys to press, for example the tab key, we will show as: ‹TAB› or ‹HT› (for *horizontal tab*); space as ‹SP›; newline as ‹NL›; carriage return as ‹CR›; the ‘q’ key as: ‹Q› (unshifted). Shift and **q** together, will be shown as: ‹Shift+Q›; control key and q: ‹Ctrl+Q›.

# Finding Help

There are several commands and conventions one can use to find information about a particular command. Sometimes the command itself, provides help. The primary tool however, is the [**man** pager][w-manpage]. Less ubiquitous, is the [**info** tool][w-info].

[w-manpage]:
   https://en.wikipedia.org/wiki/Man_page
   "Wikipedia — man page"
[w-info]:
   https://en.wikipedia.org/wiki/Info_(Unix)
   "Wikipedia — info (UNIX)"

## Command Types

Sometimes it is expedient to know the *type* of ‹*command*› we need help for. For this purpose, we can use the [**`type`** command][man7-type1p] built-in command. Another option, is to use the [**`which`** command][w-which] (it will either return a path for a program, or nothing for a built-in).

&nbsp;&nbsp;&nbsp;&nbsp;**`type`** ‹*command*›  
&nbsp;&nbsp;&nbsp;&nbsp;**`which`** ‹*command*›

```sh
$ type type          #⇒type is a shell builtin
$ type uname         #⇒uname is hashed (/usr/bin/uname)
$ which type         #⇒which: no type in ...
$ which uname        #⇒/usr/bin/uname
```

 * The ‘hashed’ above really means that the shell has *cached* its path from a previous lookup. This is more efficient than physically checking the each directory in `PATH`. To clear this cache, use `hash -r`.

Depending on the command, you may get confusing results; for example, using **bash**: `type printf`, will report that it is a built-in, but: `which printf` will show a path to the executable. Similarly, still in **bash**: `help printf` will give a different result than [`man 1 printf`][man7-printf1].

The reason for this apparent anomaly, is that POSIX shells do not have `printf` as a built-in, while **bash** and **zsh** do. When you run your script with **sh**, the `printf` *program* will be used; with **bash** or **zsh**, the built-in will be used.

[man7-type1p]:
   https://man7.org/linux/man-pages/man1/type.1p.html
   "man7/Linux — type(1p)"
[w-which]:
   https://en.wikipedia.org/wiki/Which_(command)
   "Wikipedia — which (command)"
[man7-printf1]:
   https://www.man7.org/linux/man-pages/man1/printf.1.html
   "man7/Linux — printf(1) — Format and print data"

## Built-In & Keyword Help

The **bash** shell has a `help` built-in command, which will display help for any **bash** [built-in command][bash-man-builtin] or [keyword][bash-man-kwd]:

&nbsp;&nbsp;&nbsp;&nbsp;**`help`** ‹*built-in*›‖‹*keyword*›

```sh
$ help help
$ help -d help
$ help while ; help -m while
```

The Z Shell (**zsh**) does not have a built-in `help` command. It does provide a ‘widget’ called **`run-help`**, but is normally aliased to **`man`**. One can `unalias` it, and then execute ‘`run-help` ‹*built-in*›’, which will provide help for Z Shell's built-in commands. This will only work after auto-loading the `run-help` widget:

```sh
$ type run-help        #←should show aliased to `man`.
$ unalias run-help
$ autoload run-help    #←load widget.
$ run-help if          #←get help for the `if` keyword.
```

These command lines can be placed in your `.zshrc`, or `.zshenv` file. See this [StackOverflow answer][so-zsh-help1]; here is [another answer][so-zsh-help2]. Alternatively, you can run ‘`man zshbuiltins`’ for information on all Z Shell's built-ins and keywords.

[so-zsh-help1]:
   https://stackoverflow.com/a/7060716
   "StackOverflow — How can I read documentation about built in zsh commands?" 
[so-zsh-help2]:
   https://superuser.com/a/1563859
   "Superuser — zsh equivalent of bash help built-in"
[bash-man-kwd]:
   https://www.gnu.org/software/bash/manual/bash.html#Reserved-Words
   "Bash Manual — 3.2.1 Reserved Words"
[bash-man-builtin]:
   https://www.gnu.org/software/bash/manual/bash.html#Shell-Builtin-Commands
   "Bash Manual — 4 Shell Builtin Commands"

## Program Help

It is common for many programs to respond to the `--help` [command-line option][idgh-shs1st-wiki-concepts-cmd-help]. Generally, they will then disregard other options and arguments, and display a summary of their available options and command-line syntax.

```sh
$ ssh --help 
```

Some older programs may not accept *long options*, then they may respond to the `-h` option instead.

You might also find documentation for a package or program in `/usr/share/doc`. The documentation is often supplemental, and may be in different formats, like HTML, for example.
```sh
$ less /usr/share/doc/openssl/README
$ less /usr/share/doc/openssl/FAQ
```

[idgh-shs1st-wiki-concepts-cmd-help]:
   01-Basic-Concepts#command-line-options
   "GitHub — Incus Data / Shell Script First / Wiki / Basic Concepts /
   Command-Line Options"

## Man Pager

The primary tool to find information on a ‹*command*›, is the [**man** command][w-manpage] to view [man pages][w-manpage]. Man pages are formatted with [**troff**][w-troff], or on Linux, [**groff**][w-groff], and the output can be text, HTML, or PDF.

```sh
$ groff -Thtml -man ls.1 > ls.html
$ groff -Tpdf -man ls.1 > ls.pdf
```

If **man** is not available in your distribution, you may have to install the **`man-db`** or equivalent package, using your package manager. The basic syntax is:

&nbsp;&nbsp;&nbsp;&nbsp;**`man`** [ ‹*options*›] [ ‹*section*› ] ‹*command*›

If the ‹*section*› (`1`…`9`) is omitted, **man** will show the *first* command found from the first section it appears in. To find all [man pages][w-manpage] relating to a command (search all), use: ‘**`man`** `-k` ‹*command*›’, or ‘**`apropos`** ‹*command*›’.

| section | description |
| :-----: | :----------------------------------------------------- |
| `1`     | User commands |
| `2`     | System calls |
| `3`     | C library functions |
| `4`     | Device drivers |
| `5`     | File formats and conventions |
| `6`     | Games and demos |
| `7`     | Miscellaneous information |
| `8`     | System administration commands and daemons |
| `9`     | Kernel interfaces |

The [full syntax][man7-man1] of the **man** command can be found with `man man`
or `man 1 man`.

If you installed `manpages-posix` and/or `manpages-posix-dev` packages, the sections for a corresponding POSIX ‹*command*› must be suffixed with a `p`, for example: `man 1p type`.

Depending on your shell configuration, it may be possible to press the ‹TAB›
key for completion after the `man` command (possibly after typing the first few
characters of the topic).

Vim and Neovim have a [**Man** plugin][nvd-ft-man]. If it is loaded, you can run ‘**`:Man`** ‹*command*›’ from normal mode. Also, with the cursor on a word, ‹Shift-K› in normal mode will try to run ‘**man** ‹word›’.

### Man Configuration

A few environment variables are available to configure man's behaviour, including:

 * `MANPATH` — This variable specifies the list of directories that man searches for manual pages. If this variable is not set, man uses a default set of directories.

 * `MANWIDTH` — This variable specifies the maximum width of the output when the manual pages are displayed or printed. The default value is 80 columns.

 * `MANPAGER` — Specifies the ‘pager’ program that the man command should use to display the manual pages. Examples are more and less, but Vim or Neovim can also be used as pager.

### Man Options

Here are some commonly used options for the man command:

 * **`-f`** — Displays a short description of the given command or function.

 * **`-k`** — Searches for manual pages that contain the specified keyword or regular expression in their short descriptions.

 * **`-a`** — Displays all the matching manual pages, in the order they are found in the manual page directories. This is useful when there are multiple manual pages with the same name in different sections.

 * **`-w`** — Prints the location of the manual page file, without actually displaying its contents. This is useful when you need to find out where the manual page file is located, but don't need to read its contents.

Here is an example of using the **man** command with the `-k` option to search for manual pages related to topic. It only search the keys and short descriptions of all manpages.

&nbsp;&nbsp;&nbsp;&nbsp; **`man -k`** ‹*topic*›

The apropos command is used to search for manual pages based on a keyword or a regular expression. The **apropos** command searches the short descriptions and the text of manpages for a topic.

&nbsp;&nbsp;&nbsp;&nbsp; **`apropos`** ‹*topic*›

It searches for keywords in the entire manual page text, rather than just the short descriptions. This can be useful if you need to find information on a specific topic, but you're not sure which command or function to use.

[w-manpage]:
   https://en.wikipedia.org/wiki/Man_page
   "Wikipedia — man page"
[w-troff]:
   https://en.wikipedia.org/wiki/Troff
   "Wikipedia — troff"
[w-groff]:
   https://en.wikipedia.org/wiki/Groff_(software)
   "Wikipedia — groff (software)"
[man7-man1]:
   https://www.man7.org/linux/man-pages/man1/man.1.html
   "man7.org — Linux / man(1) — Manual Pager Utils"
[nvd-ft-man]:
   https://neovim.io/doc/user/filetype.html#ft-man-plugin
   "Neovim Docs — Filetype # MAN"

## Info Help Viewer

Available only if you have the [**info** viewer][w-info-unix] installed; it is increasingly rare to have it installed by default. The Info format is hyperlinked, and often used for larger manuals. It takes some getting used to, if you are not familiar with Emacs shortcut keys.

The Info format is typically used to provide documentation for GNU software and other free software projects. Unlike manpages, which are typically limited to plain text and a few simple formatting commands, Info pages can include hyperlinks, menus, and other interactive features.

To view an ‘info’ page, you can use the **`info`** command followed by the name of the file or page. For example, to view the page for the **`ls`** command, you can run the following command:

```sh
$ info ls
```

This will open the **`ls`** Info page in the Info viewer.

The Info viewer is similar to other text-based viewers, such as **`less`**, but it has some additional features for navigating and searching the documentation. Here are some common keys that can be used in the Info viewer:

 * ‹H› ‖ ‹?› &nbsp; ← &nbsp; Displays a help screen with a list of common commands.
 * ‹N› ‖ ‹SP› &nbsp; ← &nbsp; Moves to the next page of the document.
 * ‹P› ‖ ‹DEL› &nbsp; ← &nbsp; Moves to the previous page of the document.
 * ‹U› &nbsp; ← &nbsp; Moves up one level in the document hierarchy.
 * ‹M› &nbsp; ← &nbsp; Displays a menu of nodes to navigate to.
 * ‹S› &nbsp; ← &nbsp; Searches for a string in the document.
 * ‹Q› &nbsp; ← &nbsp; Quits the Info viewer and returns to the command line.
 * ‹HT› ‖ ‹TAB› &nbsp; ← &nbsp; Jump to next link on page.

Info pages are organized into *nodes*, which are similar to sections in manpages. Each node corresponds to a different topic or section of the documentation. To navigate between nodes, you can use the ‹N› and ‹P› keys to move forward and backward through the document, or you can use the m key to display a menu of available nodes.

```sh
$ info bash
$ info info
```

[w-info-unix]:
   https://en.wikipedia.org/wiki/Info_(Unix)
   "Wikipedia — info (UNIX)"

## Online Help

 * [**cht.sh**](http://cht.sh) / [**cheat.sh**](http://cheat.sh) — Community-supplied examples for a ‹*command*›. It can be queried on the command-line using [**cURL**][w-curl]: ‘`curl cht.sh/`‹*command*›’.

 * [**tldr.sh**](https://tldr.sh/) — Community-supplied examples ‹*command*› summaries and examples. Has a Node package one can install to provide a command-line **tldr** command.

 * [**Manned.org**](https://manned.org/) — Huge archive of **man** pages for several Linux distributions, and UNIX variants.

 * [**Linux Man Pages Online**](https://www.man7.org/linux/man-pages/) — Search the Linux **man** database online.

 * [**Man Page Repository**](https://manrepository.com/) — Another collection of Linux-specific Man pages.

 * [**Linux Documentation**](https://linux.die.net/) — Linux documentation, HOWTOs, and **man** pages.

 * [**SS64**](https://ss64.com/bash/) — Several **bash**-specific **man** pages.

One can easily create a function to use as a convenient command to query `cheat.sh`:

```sh
$ cheat() { curl cheat.sh/$1; }
$ cheat curl
```

[w-curl]:
   https://en.wikipedia.org/wiki/CURL
   "Wikipedia — cURL"
