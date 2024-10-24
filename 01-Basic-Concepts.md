Here we discuss basic concepts and terminology as it relates to operating systems, shells, command-lines, and scripting.

# Terminals

[Terminals][w-cmp-term], as a means to [interact](#commmand-line) with a computer, have a long history, starting with [teleprinters][w-teletype] or *teletypes* (TTY). The Linux [console][w-linux-con] emulates a [VT-102][w-vt100] terminal. Today, we mostly use [terminal emulators][w-term-emu] like [xterm][w-xterm], [Kitty][kitty-home], [WezTerm][wezterm-home], [Alacritty][critty-home], [iTerm2][iterm-home] (macOS only), [PuTTY][putty-org], or [Windows Terminal][w-wt].

All Linux GUI distributions, will bundle a default terminal emulator. For distributions based on [GNOME][w-gnome], you will most likely get [GNOME Terminal][w-gnome-term]. For [KDE][w-kde]-based distributions, you should get [Konsole][w-konsole]. If you have **X** installed, you will most likely have **xterm**.

## Terminal Control

Apart from some [control characters][w-ascii-cc], terminals are controlled with [escape sequences][w-ansi-esc], that start with the ASCII ‹ESC› character, followed by other characters. A common sequence starts with ‘‹ESC›[’, called a CSI (Control Sequence Introducer).

Some important configurable [control keys][w-ctrl-keys] that your terminal and/or your shell's command-line editor, may respond to are:

| key  | description |
| :--: | :---------- |
| ‹Ctrl+C› | `^C` Sends `SIGINT` (interrupt signal) |
| ‹Ctrl+D› | `^D` Sets EOF (end-of-file) condition |
| ‹Ctrl+H› | `^H` Deletes character to left (baskspace) |
| ‹Ctrl+L› | `^L` Clears the screen and homes the cursor |
| ‹Ctrl+Q› | `^Q` Un-pause output when paused with ‹Ctrl+S› |
| ‹Ctrl+S› | `^S` Pause output (program continues running) |
| ‹Ctrl+V› | `^V` Enter following character literally |
| ‹Ctrl+Z› | `^Z` Place foreground process in the background |

The key sequence: ‘‹Ctrl+V› ‹Esc›’, for example, will insert an ASCII ESC character, displayed as `^[`. It will not be interpreted by the terminal. If that character appears as *output* of a script, it will be interpreted.

This will clear the screen, and home the cursor, for example.

```sh
$ echo "^[[2J^[[0H"
```

You cannot copy and paste the above code; we only show how it will appear on the screen, if for every instance of `^[`, you typed: ‘‹Ctrl+V› ‹Esc›’. It might be easier to use [**printf**][man7-printf1], and use `\x1B` as the escape character. 

```sh
$ printf "\x1B[2J\x1B[0H"
```

Non-POSIX [**echo**][man7-echo1] implementations have a `-e` option that will cause [**echo**][man7-echo1] to also interpret such sequences.

```sh
$ # non-POSIX:
$ echo -e "\x1B[2J\x1B[0H" 
```

Many terminal settings can be inspected or changed, with the [**stty(1)** command][man7-stty1]. Try ‘[**stty**][man7-stty1] **-a**’, to see all settings.

Terminals can be reset to its normal mode with the **reset** command, which is useful when its settings became corrupted. Also try ‘[**stty**][man7-stty1] **sane**’.

[w-cmp-term]:
   https://en.wikipedia.org/wiki/Computer_terminal
   "Wikipedia — Computer Terminal"
[w-teletype]:
   https://en.wikipedia.org/wiki/Teleprinter
   "Wikipedia — Teleprinter"
[w-linux-con]:
   https://en.wikipedia.org/wiki/Linux_console
   "Wikipedia — Linux Console"
[w-vt100]:
   https://en.wikipedia.org/wiki/VT100
   "Wikipedia — VT100"
[w-term-emu]:
   https://en.wikipedia.org/wiki/Terminal_emulator
   "Wikipedia — Terminal Emulator"
[w-xterm]:
   https://en.wikipedia.org/wiki/Xterm
   "Wikipedia — xterm"
[kitty-home]:
   https://sw.kovidgoyal.net/kitty/
   "Kitty — The fast, feature-rich, GPU based terminal emulator"
[wezterm-home]:
   https://wezfurlong.org/wezterm/
   "WezTerm — Powerful cross-platform terminal emulator and multiplexer"
[critty-home]:
   https://alacritty.org/
   "Alacritty — Linux/BSD, maOS & Windows terminal emulator"
[iterm-home]:
   https://iterm2.com/
   "iTerm2 — Replacement terminal emulator for macOS Terminal"
[w-wt]:
   https://en.wikipedia.org/wiki/Windows_Terminal
   "Wikipedia — Windows Terminal"
[putty-org]:
   https://putty.org/
   "Simon Tatham's PuTTY Terminal emulator for Windows"
[w-gnome]:
   https://en.wikipedia.org/wiki/GNOME
   "Wikipedia — GNOME"
[w-gnome-term]:
   https://en.wikipedia.org/wiki/GNOME_Terminal
   "Wikipedia — GNOME Terminal"
[w-kde]:
   https://en.wikipedia.org/wiki/KDE
   "Wikipedia — KDE"
[w-konsole]:
   https://en.wikipedia.org/wiki/Konsole
   "Wikipedia — Konsole"
[w-ctrl-keys]:
   https://en.wikipedia.org/wiki/Control_key
   "Wikipedia — Control Key"
[man7-stty1]:
   https://www.man7.org/linux/man-pages/man1/stty.1.html
   "man7/Linux — stty(1) — Change and print terminal line settings"
[w-ascii-cc]:
   https://en.wikipedia.org/wiki/C0_and_C1_control_codes
   "Wikipedia — C0 and C1 control codes"
[w-ansi-esc]:
   https://en.wikipedia.org/wiki/ANSI_escape_code
   "Wikipedia — ANSI Escape Code"

## Terminal Configuration

All terminal emulators will document the necessary files and formats to use for the purpose of configuration and customisation.

Most modern terminal emulators support 256 or more colours; but may have to be enabled. Setting the *palette* of 256 colours, is called a *colour scheme* — the internet if full of custom colour schemes for all sorts of terminal emulators.

The **TERM** environment variable must be set properly, for your terminal to function correctly. Since so many terminal emulators support [**xterm**][w-xterm] sequences, you can try the following if not sure:

```sh
$ export TERM=xterm-256color
```

This might be useful if your distribution's [**terminfo** database][w-terminfo] does not contain an entry for your terminal emulator.

GUI terminal emulators generally support [TrueType fonts][w-ttf] (TTF) or [OpenType][w-otf] fonts (OTF), and can display any Unicode character, provided the configured font contains its glyph.

Some terminal emulators support [ligatures][w-ligature] (if the font contains any). Several mono-spaced fonts are ‘patched’ to contain many ligatures and other symbols by way of the [Nerd Fonts][nerdfonts] patcher. Using ligatures in programming code, is a divisive topic.

[w-xterm]:
   https://en.wikipedia.org/wiki/Xterm
   "Wikipedia — xterm"
[w-terminfo]:
   https://en.wikipedia.org/wiki/Terminfo
   "Wikipedia — Terminfo"
[w-ttf]:
   https://en.wikipedia.org/wiki/TrueType
   "Wikipedia — TrueType"
[w-otf]:
   https://en.wikipedia.org/wiki/OpenType
   "Wikipedia — OpenType"
[w-ligature]:
   https://en.wikipedia.org/wiki/Ligature_(writing)
   "Wikipedia — Ligature (writing/typography)"
[nerdfonts]:
   https://www.nerdfonts.com/
   "Nerd Fonts — Iconic font aggregator, collection, and patcher"

## Terminal Multiplexers

Well-known [terminal multiplexers][w-term-mux] are [GNU Screen][w-screen], and [**tmux**][w-tmux]; with the latter being arguably more popular. The [WezTerm][wezterm-home] terminal emulator has a built-in multiplexer.

A multiplexer allows one to have multiple virtual windows on the same terminal. Furthermore, any window can be divided into panes (tiled windows). Each pane or window, runs a different shell session. Multiple instances (multiplexer sessions) can exist. Each will have a unique number or name.

One major advantage of a multiplexer, is that it will keep sessions intact, even if a connection is broken. One can simply reconnect, login, attach to a running multiplexer session, and continue where one left off. Programs (like long backups or compilations), will continue running, even if a terminal is not connected, or detached from the multiplexer.

Terminal multiplexer sessions can be shared, provided the necessary ports are open and accessible.

[w-term-mux]:
   https://en.wikipedia.org/wiki/Terminal_multiplexer
   "Wikipedia — Terminal Multiplexer"
[w-screen]:
   https://en.wikipedia.org/wiki/GNU_Screen
   "Wikipedia — GNU Screen"
[w-tmux]:
   https://en.wikipedia.org/wiki/Tmux
   "Wikipedia — tmux"

# Shells

Operating system [command-line shells][w-cli] are character-based interfaces to the operating system. When used interactively, they exhibit ‘Read-Eval Print Loop’ ([REPL][w-repl]) behaviour. However, the ‘Print’ part is not a given — output depends on the ‹*command*› executed.

Many shells are available, but the default on many [Linux distributions][w-linux-distro] (distros), is the ‘[Bourne Again SHell][w-bash]’: **bash**. It is based on the [Bourne Shell][w-bsh], but adds many extensions and enhancements.

On modern macOS (a [BSD][w-bsd] UNIX derivative), the default shell is the [Z Shell][w-zsh] (**zsh**). Many Linux users, for one reason or another, prefer **zsh**. On many UNIX and BSD systems, the [Korn Shell][w-ksh] (**ksh**) is the default.

> **NOTE** — Not so popular on Linux (for ‘reasons’), [PowerShell 7][w-pwsh] (AKA PowerShell Core) is a very capable object-based and portable shell. It runs on macOS, Linux, FreeBSD and Windows. It comes bundled with a .NET runtime, to which it has full access.

[w-cli]:
   https://en.wikipedia.org/wiki/Command-line_interface
   "Wikipedia — Command-Line Interface"
[w-repl]:
   https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop
   "Wikipedia — Read-Eval-Print Loop"

## Default Login Shell

The default *login* shell for a user is the last entry of the user's ‘record’ in the **/etc/passwd** file. This can be edited to change the default login shell, but it would be safer to use the [**chsh** command][man7-chsh1] (if available).

The user's login shell is maintained in the **SHELL** environment variable. It is not necessarily the same as the [system shell](#system-shell). It is also not necessarily the same [shell executing](#script-shell) a script. The *current* interactive shell's name, should be in **$0**.

```sh
$ echo $SHELL                    #←user's login shell.
$ echo $0                        #←current shell name.
$ echo "$(which $0)"             #←get full path.
$ grep "$(whoami)" /etc/passwd   #←login shell in passwd file.
```

> **NOTE** — In this context, the `$0` variable is only useful on the command-line. In a script, it will contain the name of the script.

[w-linux-distro]:
   https://en.wikipedia.org/wiki/Linux_distribution
   "Wikipedia — Linux Distribution"
[w-bash]:
   https://en.wikipedia.org/wiki/Bash_(Unix_shell)
   "Wikipedia — Bash (UNIX Shell)"
[w-zsh]:
   https://en.wikipedia.org/wiki/Z_shell
   "Wikipedia — Z shell"
[w-pwsh]:
   https://en.wikipedia.org/wiki/PowerShell#PowerShell_7
   "Wikipedia — PowerShell # PowerShell 7"
[w-bsh]:
   https://en.wikipedia.org/wiki/Bourne_shell
   "Wikipedia — Bourne Shell"
[w-bsd]:
   https://en.wikipedia.org/wiki/Berkeley_Software_Distribution
   "Wikipedia — Berkeley Software Distribution"
[w-zsh]:
   https://en.wikipedia.org/wiki/Z_shell
   "Wikipedia — Z Shell"
[w-ksh]:
   https://en.wikipedia.org/wiki/KornShell
   "Wikipedia — KornShell"
[man7-chsh1]:
   https://www.man7.org/linux/man-pages/man1/chsh.1.html
   "man7/Linux — chsh(1) — Change your login shell"

## System Shell

The *system* default shell will be aliased as **sh**. In Debian and derivative systems, this will be aliased to the [**dash** shell][w-dash]. On other distributions, the **sh** alias may simply point to the **bash** executable. To see the alias on your distribution, try:

```sh
$ ls -l $(which sh)
```

When **bash** is executed with the name **sh**, it will operate in [POSIX mode][bash-man-posix-mode]. This means that it will not allow non-POSIX syntax.

In general then, if you run scripts with **sh**, it will be interpreted using POSIX-compliant rules; any shell extensions used, will cause errors.

 * **sh** ‹*script*›

This will also be true if a) the script is executable, and b) has ‘**#!/usr/bin/sh**’ as its [shebang][w-shebang] (hash-bang) line, and c) is executed as a ‹*command*› and not as an argument to a shell.

## Script Shell

The shell interpreting a script, is not necessarily the [system shell](#system-shell), or the user's [login shell](#login-shell). It will be either:

 * the shell specified in the [shebang][w-shebang] line, or
 * the shell to which the script was passed as argument.

The special **$$** variable contains the shell's process ID (PID), and the [**/proc/**‹PID›][lkd-procfs-pid] pseudo file-system contains information relevant to the process. This means that we can read the **exe** entry to get the shell executable name, which also works well in a script.

```sh
$ readlink -f /proc/$$/exe
```

See the [**whichshell.sh**][idgh-shs1st-whichshell_sh] script for examples obtaining the various shells.

[w-dash]:
   https://en.wikipedia.org/wiki/Almquist_shell#Dash
   "Wikipedia — Almquist Shell # Dash"
[bash-man-posix-mode]:
   https://www.gnu.org/software/bash/manual/bash.html#Bash-POSIX-Mode
   "Bash Manual — 6.11 Bash POSIX Mode"
[w-shebang]:
   https://en.wikipedia.org/wiki/Shebang_(Unix)
   "Wikipedia — Shebang (UNIX)"
[idgh-shs1st-whichshell_sh]:
   https://github.com/incusdata/shs1st/tree/main/misc#whichshellsh--show-system-login--script-shells
   "GitHub — Incus Data / Shell Script First / Miscellaneous / whichshell.sh"
[lkd-procfs-pid]:
   https://www.kernel.org/doc/html/latest/filesystems/proc.html#process-specific-subdirectories
   "Linux Kernel Docs — The /proc Filesystem"
[man7-readlink1]:
   https://man7.org/linux/man-pages/man1/readlink.1.html
   "man7/Linux — readlink(1) — Print resolved symbolic links or canonical file
   names"

## Shell Expansions

Some of the shell special characters indicate *expansions* are to be performed; unless quoted or escaped, of course. One set of special characters perform *wildcard* expansion or [globbing][w-glob] (which is not a [regular expression][w-regex]).

There are several types of shell expansion, including above-mentioned pathname expansion ([globbing][w-glob]), tilde expansion (not valid in a script), brace expansion, parameter/variable expansion, command substitution, and arithmetic expansion.

Most types of shell expansions are POSIX-compatible and can be used in any POSIX-compliant shell. For example:

 * **Pathname expansion**<br/>
   Expands [wildcards][w-glob] like ‘__*__’ and ‘__?__’ into a list of matching filenames. Some shells also support character classes with ‘**[**‹*chars*›**]**’.

 * **Tilde expansion**<br/>
   Expands **~** (tilde) into the current user's home directory. Use **\$HOME** in scripts!

 * **Variable expansion**<br/>
   Either with ‘**\$**‹*var*›’, or ‘**\${**‹*var*›**}**’, or **\${**‹*var*›‹*operator*›‹*value*›**}**’, where the ‹*operator*› is from a set of characters like: ‘**=**’, and ‘**:**’ (or a combination).

 * **Command substitution**<br/>
   Allows you to embed the standard output of a command within an argument, by enclosing it in ‘**\$(** ‹*command*› **)**’.

 * **Arithmetic expansion**<br/>
   POSIX shells support arithmetic with: ‘**\$((** ‹*expr*› **))**’.

Bash also includes some expansions that are specific to it and not part of the POSIX standard. For example:

 * Brace expansion generates strings from patterns containing braces **{**…**}**.
 * Indirect variable expansion using ‘**\${!**‹*word*›**}**’.
 * Positional parameters beyond **\$9** using ‘**\${**‹*num*›**}**’.

The ‘__*__’ (asterisk) character will expand in a list of file and directory names in the current directory, for example. The [**echo**][man7-echo1] command below, will not see the ‘__*__’ — only a list of arguments, which was the result of shell expansions *before* [**echo**][man7-echo1] was called:

```sh
$ echo *                    #⇒‹list of files› (& directories)
$ echo ABC * DEF            #→ABC ‹list of files› DEF
```

Variable expansions involving the dollar sign (**\$**), are discussed [elsewhere][idgh-wiki-concepts-varexp].

[w-glob]:
   https://en.wikipedia.org/wiki/Glob_(programming)
   "Wikipedia — glob (programming)"
[w-regex]:
   https://en.wikipedia.org/wiki/Regular_expression
   "Wikipedia — Regular Expression"
[idgh-wiki-concepts-varexp]:
   https://github.com/incusdata/shs1st/wiki/04-Variables#variable-expansion
   "GitHub — Incus Data / Shell Script First / Wiki / Variables # Variable Expansion"

## Special Characters

Shells define some meta-characters or *special characters*, which have syntactic meaning. In some instances, some special characters are loosely called ‘operators’. Either way, to remove their special meaning, they must be [escaped](#escaping) or [quoted](#quoting). The special characters are:

 * `` |  &  ;  <  >  (  )  $  `  \  "  '  ‹SP› ‹HT› ‹LF›``
 * ` *  ?  [  ]  #  ~  =  %` &nbsp; ← &nbsp; may depend on context to be special.
 * ` { } ` &nbsp; ← &nbsp; may sometimes be necessary to quote or escape.

Where ‹SP› is [ASCII][w-ascii] space, ‹HT› is ASCII horizontal tab, sometimes shown as ‹TAB›, and ‹LF› is ASCII linefeed, sometimes called *newline* and shown as ‹NL›.

See [**special_chars.sh**][idgh-shs1st-misc-special_chars_sh] for an example script that uses all the options below to render these special characters.

[w-ascii]:
   https://en.wikipedia.org/wiki/ASCII
   "Wikipedia — ASCII"

### Escaping

The backslash (**\\**) is a special character, which in a shell means ‘escape character’. If you place a backslash before any of the above special characters, the character will lose its ‘special’ meaning — it has been ‘escaped’. For a backslash to lose its meaning we need two backslashes: ‘**\\\\**’.

```sh
$ echo \"Hello\ there\",\ World!
$ echo \'Hello\ there\',\ World!
$ echo It\'s a \"nice\" day.
$ echo \| \; \> \< \( \) \$ \\ \" \'
```

### Quoting

Shells provide two forms of quoting:

 * **single quote delimiters** &nbsp; $\Rightarrow$ &nbsp; **`' ... '`**
 * **double quote delimiters** &nbsp; $\Rightarrow$ &nbsp; **`" ... "`**

> **NOTE** — Sometimes these are called *strings*, because we often need spaces as part of an argument, and will then often quote the argument because ‹SP› is a special character.

Inside single quote delimiters, no character is special; not even backslash (**\\**). This means that you cannot embed a single quote between the two delimiters with `'it\'s'`. You may have to do something like this: `'it'\''s' fine`, or `'it'"'s fine"` (compound strings). Both are still treated as *one* argument, since arguments are delimited by spaces.

```sh
$ echo "\"Hello there\", World!"
$ echo '"Hello there", World!'
$ echo 'It'\'s a "nice" day.'
$ echo "It's a \"nice\" day."
$ echo \| \; \> \< \( \) \$ \\ \" \'
$ echo \| \; \> \< \( \) \$ \\ \" \'
$ echo \| \; \> \< \( \) \$ \\ \" \'
```

The dollar sign (**\$**) expansion character retains its meaning inside double quotes. This applies to all the [expansions][idgh-shs1st-wiki-vars-exp] or *substitutions* that uses **\$**, even command substitution: ‘**\$(** ‹command› **)**’.

```sh
$ name="World"
$ echo "Hello, $name!"           #⇒Hello, World!
$ echo 'Hello, $name!'           #⇒Hello, $name!
$ echo "$(echo \"HI\") World!"   #⇒"HI" World!
$ echo '$(echo \"HI\") World!'   #⇒$(echo \"HI\") World!
$ echo "2 * 3 = $(expr 2 * 3)"   #⇒2 * 3 = 6
```

### Compound Strings

A compound string arises when we use two quoted strings without separation between them, that is to be treated as *one* string (e.g., one argument):

```sh
echo 'A"B"C'"D'E'F"
```

The `echo` command gets *one* argument: `A"B"CD'E'F`. Normally the two strings use different delimiters, but is entirely possible to use the same delimiter for both, though not particularly useful:

```sh
echo "ABC""DEF"
echo 'ABC''DEF'
```

Variable and command expansion is performed *first*, so will only work as expected with the double quoted part.

[idgh-shs1st-wiki-vars-exp]:
  03-Variables#variable-expansion
  "GitHub — Incus Data / Shell Script First / Wiki / Variables # Variable Expansion"
[idgh-shs1st-misc-special_chars_sh]:
   https://github.com/incusdata/shs1st/tree/main/misc#special_charssh--show-shell-special-characters
   "GitHub — Incus Data / Shell Script First / Miscellaneous / special_chars.sh"

## Command Continuations

A command is not necessarily complete when you press the ‹CR› key; it can be *continued* on the next physical line under some conditions. Only when the shell considers the command-line to be syntactically complete, will it start evaluation the command-line.

### Explicit Command Continuation

A command can be continued on the next physical screen line, by ending it with a backslash and newline (linefeed) sequence (‹LF› or ‹NL›). This sequence will effectively be deleted during parsing. Your shell will display a continuation prompt, which in bash, comes from the **PS2** variable, which is commonly just: ‘\>␣’ (greater-than and ‹SP›ace).

```sh
$ echo "|abc\
> def|"                            #⇒|abcdef|
```

### Compound Statement Continuations

The shell will recognise when you, for example, started an [**if**][ss64-if] statement, and have not yet entered the closing [**fi**][ss64-if] keyword. Interactively, you will see the continuation prompt on the next line after you pressed ‹CR›. This continuation also applies to: [**for**][ss64-for], [**while**][ss64-while], [**until**][ss64-until], and [**case**][ss64-case].

[ss64-if]:
   https://ss64.com/bash/if.html
   "SS64 — Bash / if — Conditionally perform commands when a condition is true"
[ss64-for]:
   https://ss64.com/bash/for.html
   "SS64 — Bash / for — Repeat commands for each item in a list"
[ss64-while]:
   https://ss64.com/bash/while.html
   "SS64 — Bash / while — Repeat command while a condition is true" 
[ss64-until]:
   https://ss64.com/bash/until.html
   "SS64 — Bash / until — Repeat command until a condition is false" 
[ss64-case]:
   https://ss64.com/bash/case.html
   "SS64 — Bash / case — Conditionally perform commands based on pattern matching"

### Delimiter Continuation

The shell will also not consider a command-line complete when ‹CR› is pressed between delimiters like: **"**…**"**, **'**…**'**, **(**…**)**, **[**…**]**, and **{**…**}**. In the case of the single and double quote delimiters, the effect will be to add embedded newline characters.

```sh
$ echo "\
> Hello, there
> dear World!"
⇒ Hello, there
⇒ dear World!
```

Strings (sequence of words) can be continued between [here documents][w-heredoc] (heredoc) delimiters:

```sh
$ cat << EOF
> Hello, there
> dear World!
> EOF
⇒ Hello, there
⇒ dear World!
```

As an aside, most shells support *indented* here documents starting with `<<-`. This means that all leading *hard* ‹TAB› characters will be removed. Leading spaces remain. See the example snippets in [indented_heredoc.sh][shs1st-snip-indented_heredoc_sh]. But here is simple example:

```sh
cat  <<- EOF
		first line
		second line
		EOF
```

The terminating `EOF` did not have to be indented as well, or could have been indented at a different level.

[w-heredoc]:
   https://en.wikipedia.org/wiki/Here_document
   "Wikipedia — Here Documents"
[shs1st-snip-indented_heredoc_sh]:
   https://github.com/incusdata/shs1st/tree/main/snip#indented_heredocsh--indented-here-documents 
   "GitHub — Incus Data / Shell Scripting First / Snippets / indented_heredoc.sh"

# Processes

[Process][w-process] is a more formal term for *program*. This is simply because we do not normally think of a service (daemon) as a *program*; hence the more technical: *process*. The OS kernel documents behaviour in terms of processes, not programs.

The kernel loads processes, provides memory for them, starts processes, and reclaims memory and other resources after process termination. Most processes are *user-land* processes; which mean they do not have low-level access to the kernel and hardware. Device drivers are typical *kernel-level* processes (Ring-0).

The kernel makes sure that processes cannot access each other's memory; and schedule processor cores and processor time for each process based on priority (multi-tasking). This means processes can run *asynchronously*. The priority of a process can be changed with the [**nice** command][man7-nice1].

Communication between processes (inter-process communication or IPC) can take several forms. One common method, is via sending *signals* (interrupts), which a target process can choose to ignore, or respond to. Other methods include named pipes, memory mapped files, and network or UNIX sockets.

Via a command-line or GUI shell, users can start and stop processes — given appropriate permissions. GUI utilities or command-line commands can inspect running processes; send them *signals*; change there priority (or *niceness*); and even terminate them.

Every process has an ID (unique integer number). All processes have a *parent process* — except for the *initial process*, traditionally called **init** on SysV initialisation systems),

Also associated with a process, is the effective user ID (UID) and group ID (GID) under which permissions the process operates. All process information can be inspected with the [**ps**][man7-ps1] and [**top**][man7-top1] commands. The [**top**][man7-top1] program runs full-screen, is interactive, and must be terminated by pressing the ‹Q› key.

Processes do not necessarily have to be ‘connected’, or have access to, a terminal. Such processes run in the *background*; running asynchronously with other processes. It is possible to start a process in the background from the foreground process (the shell), which is called a *job*, with a trailing ampersand (**&**):

 * ‹*command*› &nbsp; [ ‹*options*› ][ ‹*args*› ] &nbsp; **&**

Job control commands include [**fg**][man7-fg1p], [**bg**][man7-bg1p] and [**jobs**][man7-jobs1p].

If the parent process of a set of background processes terminate, all background processes for the shell session, will be send a ‘hangup’ signal (SIGHUP), which by default means, they will terminate. The [**nohup**][man7-nohup1] can run background processes which will not be send this signal. The [**disown**][ss64-jobs] shell built-in can remove a job from the list of background jobs.

Any process can ‘spawn’ a child processes, which inherits a copy of the parent's environment, the file descriptors for the standard I/O handles, and the current working directory. It is possible on UNIX and Linux, to ‘fork’ the current process (make a copy of itself in memory). The ‘forked’ copy can then, for example, use [**exec(1p)**][man7-exec1p] to replace itself with another process.

Child processes that are still running when a parent process has already terminated, are called *zombies*. This is unusual, and definitely not desirable.

[ss64-jobs]:
   https://ss64.com/bash/syntax-jobs.html
   "SS64 — Bash / Jobs"
[man7-nice1]:
   https://man7.org/linux/man-pages/man1/nice.1.html
   "man7/Linux — nice(1) — Run a program with modified scheduling priority"
[man7-fg1p]:
   https://www.man7.org/linux/man-pages/man1/fg.1p.html
   "man7/Linux — fg(1p) — Run jobs in the foreground"
[man7-bg1p]:
   https://man7.org/linux/man-pages/man1/bg.1p.html 
   "man7/Linux — bg(1p) — Run jobs in the background"
[man7-jobs1p]:
   https://man7.org/linux/man-pages/man1/bg.1p.html
   "man7/Linux — jobs(1p) — Display status of jobs in the current session"
[man7-nohup1]:
   https://man7.org/linux/man-pages/man1/nohup.1.html
   "man7/Linux — nohup(1) — Run a command immune to hangups, with output to a non-TTY"
[man7-ps1]:
   https://www.man7.org/linux/man-pages/man1/ps.1.html
   "man7/Linux — ps(1) — Report a snapshot of current processes"
[man7-top1]:
   https://man7.org/linux/man-pages/man1/top.1.html
   "man7/Linux — top(1) — Display processes"
[man7-exec1p]:
   https://man7.org/linux/man-pages/man1/exec.1p.html
   "man7/Linux — exec(1p) — Execute commands and open, close, or copy file descriptors"

## Process Environment

Each [process][w-process] has an *environment*. This is a *copy* of an environment that it inherits for its parent process. The environment is a set of key/value *pairs*. The key is case-sensitive in POSIX environments; on Windows they are not.

One consequence of this inherited copy, is that a child processes cannot modify the environment of its parent process. This applies to scripts as well, since they are normally run in a sub-shell process. If a script is *sourced*, on the other hand, it runs in the current shell's process, and can thus affect the environment.

Apart from environment variables, the environment may contain *functions*. The name of the function is the ‘key’ and body of the function, is the ‘value’. We can view them as ‘special’ key/value pairs.

A parent process can also control the nature of the standard I/O handles a child process inherits. On the command-line, or in scripts, we do that with shell redirection and piping operators.

[w-process]:
   https://en.wikipedia.org/wiki/Process_(computing)
   "Wikipedia — Process (computing)"

## Process Exit Codes

All processes return an [exit code][w-exit] or *status code* to their parent processes when they terminate. This exit code is an integer value, and according to the POSIX standard, should only be in the range [1…255].

A C program, for example, can return any **int** value, but it may be truncated to one byte, on UNIX or Linux operating systems. On Windows, it is not truncated.

The exit code of the *last* command, can be obtained from the special shell variable: **\$?**. This can be inspected in an interactive shell, or in a script.

An exit code of **0**, is normally return on ‘successful completion’; and any *other* value (as the program saw fit) to indicate ‘abnormal termination’. Most of the time, we care only if a process returned **0** or non-**0**. Programs may document which exit codes they return, depending on the kind of error encountered.

By default a shell running a script, will return the exit code of the last command. The [**exit(1p)**][man7-exit1p] built-in command, can be used in one of two forms:

 * [**exit**][man7-exit1p] &nbsp; $\Rightarrow$ &nbsp; terminate script immediately; returning the exit code of the last prior command;
 * [**exit**][man7-exit1p] ‹*exit-code*› &nbsp; $\Rightarrow$ &nbsp; terminate script immediately; returning the ‹*exit-code*› argument.

If the script containing an [**exit**][man7-exit1p] command is *sourced*, it will also terminate the shell, even if it is an interactive shell. If that is a possibility, then one can put the [**exit**][man7-exit1p] command in a *sub-shell* (at the expense of efficiency).
 
 * **(**[**exit**][man7-exit1p]**)** &nbsp; $\Rightarrow$ &nbsp; terminate script from sub-shell; which returns exit code of last command before **`exit`**.
 * **(**[**exit**][man7-exit1p] ‹*exit-code*›**)** &nbsp; $\Rightarrow$ &nbsp; terminate script from sub-shell; which returns the ‹*exit-code*› argument.

See [**exitcode.sh**][idgh-shs1st-exitcode-sh] for an example script.

[man7-exit1p]:
   https://man7.org/linux/man-pages/man1/exit.1p.html
   "exit(1p) — Terminate shell or script"

### Test Command

The [**test(1p)** command's][man7-test1p] primary purpose is to produce exit codes. It has an alias **[**, which is more often used. The arguments to [**test**][man7-test1p] may resemble an expression as found is some languages. Some arguments may start with a hyphen (**-**), in which case, they are called *operators*.

The operators and their arguments will result in an exit code, which will either be **0**, if the expression is considered to be ‘TRUE’, or **1** otherwise, which then logically means ‘FALSE’. Here are some common ‘operators’ where we also show the exit code (**\$?**):

 * **-e** ‹*file/dir*› &nbsp; $\Rightarrow$ &nbsp; checks if a file or directory file exists.

   ```sh
   $ test -e /etc/passwd && echo "$?: File exists"
   ```

 * **-f** ‹*file*› &nbsp; $\Rightarrow$ &nbsp; Checks if file exists and is a regular file.

   ```sh
   $ test -f /etc/passwd && echo "$? — Regular file"
   ```

 * **-d** ‹*dir*›e &nbsp; $\Rightarrow$ &nbsp; checks if ‹*dir*›rectory exists and is a directory.

   ```sh
   $ test -d /etc && echo "$? — Directory exists"
   ```

 * **-r** ‹*file*› &nbsp; $\Rightarrow$ &nbsp; checks if ‹*file*› exists and is readable.

    ```sh
    $ test -r /etc/passwd && echo "$? — File is readable"
    ```
 * **-w** ‹*file*› &nbsp; $\Rightarrow$ &nbsp; checks if ‹*file*› exists and is writeable.

    ```sh
    *  test -w /tmp && echo "$? — Directory is writable"
    ```

 * **-x** ‹*file*› &nbsp; $\Rightarrow$ &nbsp; checks if ‹*file*› exists and is executable.

    ```sh
    $ test -x /bin/sh && echo "$? — File is executable"
    ```

 * ‹*string₁*› **=** ‹*string₂*› &nbsp; $\Rightarrow$ &nbsp; compares *strings* for equality.

    ```sh
    $ test "hello" = "hello" && echo "$? — Strings are equal"
    ```

 * ‹*string₁*› **!=** ‹*string₂*› &nbsp; $\Rightarrow$ &nbsp; compares *strings* for inequality.

    ```sh
    $ test "hello" != "world" && echo "$? — Strings not equal"
    ```

Note that [**test**][man7-test1p] does not provide a way to check if strings are greater or smaller (no *ordering* operators). The following command-line examples focus on the exit codes only:

```sh
$ test -f /etc/passwd       ; echo $?      #⇒0 (TRUE)
$ test -f /not_there        ; echo $?      #⇒1 (FALSE)
$ test "hell"  = "hell"     ; echo $?      #⇒0 (TRUE)
$ test "hell" != "hell"     ; echo $?      #⇒1 (FALSE) 
$ test "hell"  = "ello"     ; echo $?      #⇒1 (FALSE)
$ test "hell" != "ello"     ; echo $?      #⇒0 (TRUE)
```

To compare integers as numbers and not as a sequence of characters, you can use **-eq** (equal-to), **-ne** (not-equal-to), **-gt** (greater-than), **-lt** (less-than), **-ge** (greater-or-equal-to), and **-le** (less-than-or-equal-to), operators.

The only difference between [**test**][man7-test1p] and its alias ‘**[**’, is that the latter requires its last argument to be ‘**]**’.

```sh
$ [ -f /etc/passwd      ]  ; echo $?      #⇒0 (TRUE)
$ [ -f /not_there       ]  ; echo $?      #⇒1 (FALSE)
$ [ "hell"  = "hell" ]     ; echo $?      #⇒0 (TRUE)
$ [ "hell" != "hell" ]     ; echo $?      #⇒1 (FALSE) 
$ [ "hell"  = "ello" ]     ; echo $?      #⇒1 (FALSE)
$ [ "hell" != "ello" ]     ; echo $?      #⇒0 (TRUE)
```

This alias exists mostly for cosmetic reasons and offers no additional value or behaviour.

Commands like **true** always return an exit code of **0**, and **false** always returns and exit code of **1**. The colon (**:**) built-in command is equivalent to **true**, but in addition ignores any arguments passed to it.

[idgh-shs1st-exitcode-sh]:
   https://github.com/incusdata/shs1st/tree/main/misc#exitcodesh--control-exit-codes
   "Shell Script First — incusdata/shs1st/misc/exitcode.sh"
[w-exit]:
   https://en.wikipedia.org/wiki/Exit_status
   "Wikipedia — Exit Status"
[man7-test1p]:
   https://man7.org/linux/man-pages/man1/test.1p.html
   "may/test(1p) — Evaluate expressions"

## Subshells

A subshell is a child process initiated with: ‘**(**‹command›**)**’. Like all child processes, a subshell process inherits exported environment variables, current working directory, and standard I/O handles from the parent process (shell).

Changes to the environment and current working directory, do not affect the parent process. Since standard output is inherited, any output of commands in the subshell will appear on the standard output of the parent process.

```sh
# assuming `pwd` is `~/work/scripts`...
$ ( cd /tmp; echo "subshell: pwd=$(pwd)" ) ; pwd
⇒ subshell: pwd=/tmp
⇒ ~/work/scripts
```

The standard output and/or standard error streams of subshells can be directed like any command.

```sh
$ ( echo "ABC" ; echo "DEF" ; echo "GHI" ) > result.txt
$ ( read A ; read B ; read C
…   echo $A $B $C 
… ) < result.txt                      #⇒ABC DEF GHI
```

Any variables created in the subshell, will not be available in the parent shell.

### Subshell Extensions

Shells like **bash** and **zsh** allows for [process substitution][w-proc-subs], which can be used instead of a file for commands that require files for input. It can be combined with redirection and piping operators.

&nbsp;&nbsp;&nbsp;&nbsp; **<(** ‹command› **)**

The [**diff(1p)** command][man7-diff1p] normally require two files. We can use process substitution to run commands that write to standard output instead. In the example below, we use this feature to compare two directories with [**ls(1p)**][man7-ls1p] and command substitution:

```sh
$ diff <(ls ‹dir₁›) <(ls ‹dir₂›)
$ cmdA () { echo A; echo B; echo C; echo D; }
$ cmdB () { echo B; echo C; echo D; echo E; }
$ diff <(cmdA) <(cmdB)
```

The output of the last [**diff**][man7-diff1p] command-line will show:

```
1d0
< A
4a4
> E
```

which means that **A** does not exist in the second ‘file’, and that **E** is extra.

A named pipe (FIFO) is created for each process substitution. Named pipes act like files, meaning normal file input/output operations works on named pipes.

A shell will wait for commands in subshells to complete before it continues with the next command, i.e., they are *synchronous* commands.

## Background Jobs

Background processes, or *jobs*, are child processes that are *asynchronously*  running in the background. A background job relinquishes control of the keyboard. The shell do not wait for them to complete. A background process can be created with:

 * ‹command› **&** &nbsp; $\Rightarrow$ &nbsp; run ‹*command*› in the background.
 * [**nohup**][man7-nohup1p] ‹command› **&** &nbsp; $\Rightarrow$ &nbsp; run ‹*command*› in the background, but will not terminate when the parent process terminates.
 * ‹Ctrl-Z› &nbsp; $\Rightarrow$ &nbsp; suspend a foreground process in the background.

The [**nohup(1p)** command][man7-nohup1p] will have two effects:

 * Output will be appended  to a **nohup.out** file by default; and
 * It will prevent SIGHUP (**HUP**) to be send to the background process.

The SIGHUP signal is normally send to background processes when their parent process terminates. Their default behaviour is to terminate normally.

A [subshell](#subshells) can be placed in the background, but not functions (since functions live in the environment of the parent shell, and are not exported).

Other commands that affect jobs are:

 * [**jobs(1p)**][man7-jobs1p] &nbsp; $\Rightarrow$ &nbsp; list background jobs.
 * [**fg(1p)**][man7-fg1p] &nbsp; $\Rightarrow$ &nbsp; bring background job to foreground.
 * [**bg(1p)**][man7-bg1p] &nbsp; $\Rightarrow$ &nbsp; resume a stopped job in background.
 * [**kill(1p)**][man7-kill1p] &nbsp; $\Rightarrow$ &nbsp; send signal to background process.
 * [**wait(1p)**][man7-wait1p] &nbsp; $\Rightarrow$ &nbsp; wait for background process to complete.

[man7-diff1p]:
   https://man7.org/linux/man-pages/man1/diff.1p.html
   "man7/diff(1p) — Compare two files"
[man7-ls1p]:
   https://man7.org/linux/man-pages/man1/ls.1p.html
   "man7/ls(1p) — List directory contents"
[w-proc-subs]:
   https://en.wikipedia.org/wiki/Process_substitution
   "Wikipedia — Process Substitution"
[w-named-pipe]:
   https://en.wikipedia.org/wiki/Named_pipe
   "Wikipedia — Named Pipe"
[man7-nohup1p]:
   https://man7.org/linux/man-pages/man1/nohup.1p.html
   "man7/nohup(1p) — Invoke command immune to hangups"
[man7-jobs1p]:
   https://man7.org/linux/man-pages/man1/jobs.1p.html
   "man7/jobs(1p) — Display status of jobs in current session"
[man7-fg1p]:
   https://man7.org/linux/man-pages/man1/fg.1p.html
   "man7/fg(1p) — Run jobs in foreground"
[man7-bg1p]:
   https://man7.org/linux/man-pages/man1/bg.1p.html
   "man7/bg(1p) — Resume jobs in background"
[man7-kill1p]:
   https://man7.org/linux/man-pages/man1/kill.1p.html
   "man7/kill(1p) — Terminate or signal process"
[man7-wait1p]:
   https://man7.org/linux/man-pages/man1/wait.1p.html
   "man7/wait(1p) — Await process completion"


## Standard I/O

UNIX-like operating systems provide each process with at least three abstract [stream][w-stream] devices, which at low level, are represented with integer [file descriptors][w-file-desc], namely: *standard input* or ‘stdin’ (**0**); *standard output* or ‘stdout’ (**1**); and *standard error* or ‘stderr’ (**2**). This is also true for Windows console applications, but not GUI programs.

Many programs will write text to standard output by default, which they treat as a text *file* (stream). This convention also applies to shell output commands like [**echo**][man7-echo1], [**printf**][man7-printf1], [**cat**][man7-cat1], and many others.

Error messages are normally written to standard error, but will appear alongside standard output text on the same terminal display, unless redirected. The [**echo**][man7-echo1] and [**printf**][man7-printf1] commands can be force to write to standard error (**2**), by tying it to standard output (**1**):

 * **`1>&2`** ‹*command*› &nbsp; ‹*arg*› …
 * **`>&2`** ‹*command*› &nbsp; ‹*arg*› …

The **1** (for standard output), is the default descriptor, and can thus be omitted as shown in the second variant. This sequence can also appear at the end. See the [Redirection][brm-redir] chapter of the Bash Reference Manual for more detail.

Some programs will read from a file, which they require as an argument. By tradition, they will read from the standard input file stream, when not provided a filename as argument. Examples are [**cat**][man7-cat1] and [**sort**][man7-sort1].

[w-stream]:
   https://en.wikipedia.org/wiki/Stream_(computing)
   "Wikipedia — Stream (computing)"
[w-file-desc]:
   https://en.wikipedia.org/wiki/File_descriptor
   "Wikipedia — File Descriptor"
[man7-printf1]:
   https://www.man7.org/linux/man-pages/man1/printf.1.html
   "man7/Linux — printf(1) — Format and print data"
[man7-cat1]:
   https://man7.org/linux/man-pages/man1/cat.1.html
   "man7/Linux — cat(1) — Concatenate files and print on standard output"
[man7-echo1]:
   https://man7.org/linux/man-pages/man1/echo.1.html
   "man7/Linux — echo(1) — Display a line of text on standard output"
[man7-sort1]:
   https://www.man7.org/linux/man-pages/man1/sort.1.html
   "man7/Linux — sort(1) — Sort lines of a text file"
[brm-redir]:
   https://www.gnu.org/software/bash/manual/html_node/Redirections.html 
   "Bash Manual — Redirections"

# Here Documents

Although we can split quoted strings across physical lines, shells provide another way to provide text spanning lines called [here documents][w-heredoc] (as do some other languages). Abstractly, a here document creates an ‘in-memory’ temporary file which is made available on the standard input of a ‹*command*›.

The basic syntax involve: ‘‹*command*› **`<<`** ‹*ident*› … ‹*ident*›’ where the last ‹*ident*›ifier must be on a line by itself, and must be identical to the first. Between these two delimiters, several lines of text may appear. Command expansion and variable expansion is supported like in double quote delimited strings.

Expansion can be prevented with: ‘‹*command*› **`<<`** **`**‹*ident*›**`** … ‹*ident*›’. Do not add the single quotes around the last ‹*ident*›ifier.

Many use `EOF` or `EOS` as the ‹*ident*›ifiers.

```sh
$ NAME="ABC DEF"
$ cat << EOF
$ This is some text that 
$ continues here. NAME=$NAME
$ EOF
```
 
Note that we use **`cat`** (which reads from standard input), and not **`echo`** (which does not read from standard input).

Using the [**exec(1p)**][man7-exec1p] command's ability to create (open) new file descriptors, and the fact that here documents create logical file streams, we can create ‘in-memory heredocs’.

```sh
exec 3<< EOF
Some text that is buffered in memory,
attached to file descriptor 3.
EOF
# now we can read from 3 any time.
content=$(cat <&3)
echo "$content"
# close 3 when done.
exec 3<&-
```

We can thus read from the in-memory heredoc with file descriptor 3 just like we can read from standard input or other file descriptor. But it is not associated with any physical or temporary file.

Once read from, it will be in end-of-file (EOF) state, and further reading will have no effect. It is considered good practice to close any file descriptor once we are done with it, and here it is no exception.

[w-heredoc]:
   https://en.wikipedia.org/wiki/Here_document
   "Wikipedia — Here Documents"
[man7-exec1p]:
   https://man7.org/linux/man-pages/man1/exec.1p.html
   "exec(1p) — Execute commands and open, close, or copy, file descriptors"
