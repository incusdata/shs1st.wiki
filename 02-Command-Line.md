In an interactive shell, a [command-line][w-cli] is roughly equivalent to a *statement* as found in programming languages. A command-line is only interpreted by the shell when it is complete (not a continuation), and the ‹ENTER› (or ‹CR›) key is pressed — the position of the cursor is not relevant.

The shell will normally display a *prompt* to indicate it is ready for your input. This is configurable (`PS1` & `PS2` variables); and each distribution has its own default prompt. By tradition, the last character will be a dollar sign (`$`) for normal users, and a percentage sign (`%`) for the `root` user. For some, a customised prompt is a very big deal — especially if has several colours, and use Unicode symbols. See [starship.rs][starship] and [OhMyZsh][gh-omz-themes] for examples (you'll need a [Nerd Font][nerdfonts]).

[w-cli]:
   https://en.wikipedia.org/wiki/Command-line_interface
   "Wikipedia — Command-Line Interface"
[starship]:
   https://starship.rs/
   "Starship — The minimal, blazing-fast, and infinitely customizable prompt for any shell!"
[gh-omz-themes]:
   https://github.com/ohmyzsh/ohmyzsh/wiki/Themes
   "GitHub — Oh My Z Shell / Themes"
[nerdfonts]:
   https://www.nerdfonts.com/
   "Nerd Fonts — Iconic font aggregator, collection, and patcher"

# Command-Line Editing

Before the ‹CR› key is pressed, the user has the option to edit the command-line. At minimum, the backspace key (‹BS› or ‹Ctrl›+‹H›) will erase one character to the left of the cursor. Modern shells generally use the [**readline** library][w-readline], or some equivalent, for more advanced editing options.

Command-line editing is configurable. GNU Readline in particular, can be set to either use [Emacs][w-emacs]: **`set -o emacs`**; or [Vi][w-vi]; **`set -o vi`**; key bindings. Arrow keys normally work as expected.

[w-readline]:
   https://en.wikipedia.org/wiki/GNU_Readline
   "Wikipedia — GNU Readline"
[w-emacs]:
   https://en.wikipedia.org/wiki/Emacs
   "Wikipedia — Emacs"
[w-vi]:
   https://en.wikipedia.org/wiki/Vi
   "Wikipedia — vi"

## Control Codes

The ‹Ctrl+V› key can be used to create ‘verbatim’ control codes. The shell will wait for the next key to be pressed, and enter that literally, without immediate interpretation. Here are examples of ASCII control codes you can generate after pressing ‹Ctrl-V›:

* ‹Ctrl+A› &nbsp; ← &nbsp; ASCII control code ‹SOH› (Start of Header, 0x01)
* ‹Ctrl+B› &nbsp; ← &nbsp; ASCII control code ‹STX› (Start of Text, 0x02)
* ‹Ctrl+C› &nbsp; ← &nbsp; ASCII control code ‹ETX› (End of Text, 0x03)
* ‹Ctrl+M› &nbsp; ← &nbsp; ASCII control code ‹CR›  (Carriage Return, 0x0D)
* ‹Ctrl+J› &nbsp; ← &nbsp; ASCII control code ‹LF›  (Line Feed/Newline 0x0A)
* ‹Ctrl+I› &nbsp; ← &nbsp; ASCII control code ‹HT›  (Horizontal Tab, 0x09)
* ‹Ctrl+[› &nbsp; ← &nbsp; ASCII control code ‹ESC› (Escape, 0x1B)

Take note that shells and terminals on Unix and Linux, are by default set up to translate ‹CR› to ‹LF› (more commonly referred to as ‹NL›, or *newline*). The practical *effect* is to a) move the cursor down one line (‹LF›), and b) move the cursor to the far left (‹CR›).

## Command-Line Completion

Most shells use the ‹TAB› key to perform [completion][w-cli-compl]. Completion can be quite intelligent, depending on configuration. Completions are thus *extensible*.

The shell will for example only expand commands, if it recognises that the cursor is in a context where a ‹*command*› is expected. If the cursor is after a ‹*command*›, it will only expand arguments; or options, if a `-` (dash) is before the cursor — but only if the command has programmable completions installed).

We generally type in the first few characters of an argument, and then press ‹TAB›. The shell will complete the argument (a file name or path, for example) if it is unique; if not unique, it may display a list of potential matches. It is almost never necessary to type a full path; just use completion to save time.

[w-cli-compl]:
   https://en.wikipedia.org/wiki/Command-line_completion
   "Wikipedia — Command-Line Completion"

## Command-Line Editing

Most shells provide editing capabilities that allow users to edit commands before executing them. The most common editing keys are the arrow keys, which allow users to move the cursor, and the backspace and delete keys, which allow users to delete characters.

Command-line editing in a shell provides an interactive way to modify the command you are currently typing, allowing you to move the cursor, delete characters, insert text, and recall previous commands, among other features. A typical implementation of command-line editing in Unix-like systems is the GNU Readline library, which is used by various shells, such as bash, and other command-line tools, like the Python REPL and GDB (GNU Debugger).

Here are some common features, shortcut keys:

 * ‹Ctrl+A› ‖ ‹Home› &nbsp; ← &nbsp; Move to the beginning of the line.
 * ‹Ctrl+E› ‖ ‹End› &nbsp; ← &nbsp; Move to the end of the line.
 * ‹Ctrl+B› ‖ ‹Left› &nbsp; ← &nbsp; Move one character backward (left).
 * ‹Ctrl+F› ‖ ‹Right› &nbsp; ← &nbsp; Move one character forward (right).

### Deleting and Inserting Text

 * ‹Ctrl+D› ‖ ‹Del› &nbsp; ← &nbsp; Delete the character under the cursor.
 * ‹Ctrl+H› ‖ ‹BS› (backspace): &nbsp; ← &nbsp; Delete the character before the cursor.
 * ‹Ctrl+K› &nbsp; ← &nbsp; Cut (kill) text from the cursor to the end of the line.
 * ‹Ctrl+U› &nbsp; ← &nbsp; Cut (kill) text from the cursor to the beginning of the line.
 * ‹Ctrl+W› &nbsp; ← &nbsp; Cut (kill) the word before the cursor.
 * ‹Ctrl+Y› &nbsp; ← &nbsp; Paste (yank) the last cut (killed) text.

### Recalling Previous Commands

 * ‹Ctrl+P› ‖ ‹Up› &nbsp; ← &nbsp; Recall the previous command from history.
 * ‹Ctrl+N› ‖ ‹Down› &nbsp; ← &nbsp; Recall the next command from history.
 * ‹Ctrl+R› &nbsp; ← &nbsp; Search backward in command history (incremental search).
 * ‹Ctrl+S› &nbsp; ← &nbsp; Search forward in command history (incremental search, if enabled).

### Miscellaneous Keys

 * ‹Tab› &nbsp; ← &nbsp; Autocomplete file names, command names, or variable names, depending on the context.
 * ‹Ctrl+C› &nbsp; ← &nbsp; Interrupt the current command or process.
 * ‹Ctrl+D› &nbsp; ← &nbsp; Signal EOF (end-of-file) on standard input. 
 * ‹Ctrl+L› &nbsp; ← &nbsp; Clear the screen and redraw the current line.
 * ‹Ctrl+Z› &nbsp; ← &nbsp; Suspend the current foreground process and return control to the shell.
 * ‹Ctrl+S› &nbsp; ← &nbsp; Pause the output scrolling on the terminal (XOFF).
 * ‹Ctrl+Q› &nbsp; ← &nbsp; Resume the output scrolling on the terminal (XON).
 * ‹Ctrl+\› &nbsp; ← &nbsp; Send a SIGQUIT signal to the current foreground process, which typically causes the process to terminate and produce a core dump.

### GNU Readline Library

The **readline** library provides a set of functions for command-line editing, history manipulation, and text completion in interactive command-line programs. It is designed to be used by various shells and command-line applications and offers a consistent interface for command-line editing across different tools. Most of the features and shortcuts mentioned above are provided by the Readline library, and it can be customized by editing the `.inputrc` file in a user's home directory.

These are just a few examples of command-line editing features and shortcut keys available in many POSIX shells, primarily when using the Readline library. You can find a more comprehensive list in the Readline documentation or the documentation of your specific shell.
## Vi Mode

Some shells, such as bash and zsh, provide ‘vi mode’ for command-line editing, but the default is Emacs-like keybindings as above. This mode allows users familiar with the vi or vim text editors to use similar keybindings and commands for navigating and editing the command line. To enable vi mode in bash or zsh, you can use: set -o vi.

You can temporarily switch to **vi** mode while in Emacs mode in shells that use the Readline library, such as bash. To do this, use the following keybinding:

 * ‹Ctrl+X›‹Ctrl+V›: This keybinding toggles between Emacs and vi command mode.

When you press ‹Ctrl+X›‹Ctrl+V›, you will enter **vi** *normal mode*. You can then use the **vi** commands for navigating and editing the command line. To switch back to Emacs mode, press ‹Ctrl+X›‹Ctrl+V› again.

Keep in mind that this temporary switch may not be available in all shells or Readline configurations. Additionally, some shells might require a different keybinding or command to toggle between modes.

When **vi** mode is active, the command line operates in two different modes: normal mode (also called command mode) and insert mode.

### Normal Mode

In this mode, you can navigate and manipulate the text using 'vi'-style commands. Here are some common commands:

 * ‹H› ‖ ‹Left› &nbsp; ← &nbsp; Move one character backward (left).
 * ‹L› ‖ ‹Right› &nbsp; ← &nbsp; Move one character forward (right).
 * ‹0› ‖ ‹Home› &nbsp; ← &nbsp; Move to the beginning of the line.
 * ‹$› ‖ ‹End› &nbsp; ← &nbsp; Move to the end of the line.
 * ‹W› &nbsp; ← &nbsp; Move to the beginning of the next word.
 * ‹B› &nbsp; ← &nbsp; Move to the beginning of the previous word.
 * ‹D›‹D› &nbsp; ← &nbsp; Cut (delete) the entire line.
 * ‹Shift+D› &nbsp; ← &nbsp; Cut (delete) from the cursor to the end of the line.
 * ‹U› &nbsp; ← &nbsp; Undo the last change.
 * ‹Ctrl+R› &nbsp; ← &nbsp; Redo the last undone change.
 * ‹Shift+K› &nbsp; ← &nbsp; Recall the previous command from history.
 * ‹Shift+J› &nbsp; ← &nbsp; Recall the next command from history.
 * ‹/› &nbsp; ← &nbsp; Search backward in command history.
 * ‹i› &nbsp; ← &nbsp; Enter Insert mode before the current cursor position.
 * ‹a› &nbsp; ← &nbsp; Enter Insert mode after the current cursor position.

### Insert Mode

In this mode, you can insert text just like in any other text editor. To switch from Insert mode to Normal mode, press ‹Esc› or ‹Ctrl+[›.

Remember that the **vi** mode uses different keybindings and commands than the default Emacs-style editing mode. To switch back to the default Emacs-style mode, you can use the following command: `set -o emacs`.

These are some basic **vi** mode commands for command-line editing in shells like **bash** and **zsh**. Note that the specific commands and keybindings may vary depending on the shell and the version of the Readline library being used. Consult your shell's documentation for a complete list of available commands and keybindings in **vi** mode.

# Command-Line History

If configured, the shell will maintain a persistent history of command-lines entered. Where the history file is stored, and its name, depends on the shell, and configuration. Here are some possible locations:

 * `$HOME/.history` &nbsp; $\leftarrow$ &nbsp; unlikely, but possible.
 * `$HOME/.bash_history` &nbsp; $\leftarrow$ &nbsp; default for **bash**.
 * `$HOME/.zsh_history` &nbsp; $\leftarrow$ &nbsp; default for **zsh**.
 * `$HOME/.config/zsh/.zsh_history` &nbsp; $\leftarrow$ &nbsp; customized location.

## Bash History Configuration

The number of lines retained, is also configurable. Some **bash**-specific environment variables controlling history are: 

 * `HISTFILE` &nbsp; $\leftarrow$ &nbsp; Controls location and name of history file.

 * `HISTFILESIZE` &nbsp; $\leftarrow$ &nbsp; Controls the maximum number of lines stored in the `HISTFILE`. Default is `500`. 

 * `HISTSIZE` &nbsp; $\leftarrow$ &nbsp; Controls the maximum number of commands stored in memory during a session. Default is `500` 

 * `HISTCONTROL` &nbsp; $\leftarrow$ &nbsp; Colon-separated list of options affecting how commands are saved. For example, `ignorespace` ignores commands starting with a space, and `ignoreboth` combines `ignorespace` and `ignoredups` (ignores duplicate commands). 

## Zsh History Configuration

Configuring **zsh** history requires different options, and use (some) different environment variables for configuration. Add the following to your `.zshrc` file:

```sh
SAVEHIST=1000
HISTFILE=$HOME/.zsh_history
setopt INC_APPEND_HISTORY
setopt SHARE_HISTORY
```

The **zsh** shell uses these environment variables:

 * `SAVEHIST` — Sets the maximum number of commands to be saved in the history file.
 * `HISTFILE` — Specifies the file path for storing the command history.
 * `INC_APPEND_HISTORY` — Appends each command to the history file immediately after it is executed.
 * `SHARE_HISTORY` — Loads and shares the command history across all active sessions.

## Dash & Ash History

In **dash**, the command history is usually stored in `~/.dash_history`. It reads the file when it starts and writes to it when it exits. Unlike **bash** and **zsh**, **dash** does not support many of the advanced history features or environment variables. The command history in dash is more limited and primarily intended for interactive use.

While **ash** from [BusyBox][w-busybox] doesn't have built-in support for persisting command-line history, you can add a simple workaround to save and load the history manually. To achieve this, you can add the following lines to your `~/.ashrc` or `/etc/profile` file, depending on whether you want to apply the changes for a specific user or system-wide:

### Persistent history workaround:

```sh
# Specify the history file path
HISTFILE="${HOME}/.ash_history"

# Set the maximum number of commands stored in the history file
HISTSIZE=1000

# Load the history file when the shell starts
if [ -r "${HISTFILE}" ]; then
    while read -r line; do
        history -s "$line"
    done < "${HISTFILE}"
fi

# Save the history file when the shell exits
ash_save_history() {
   history -w "${HISTFILE}"
   history -c
   history -r "${HISTFILE}"
}
trap ash_save_history EXIT
```

After adding these lines, restart your shell session to apply the changes. This will enable ash shell to load and save the command history across sessions, similar to bash and other more feature-rich shells. Keep in mind that this is a workaround and might not cover all advanced history management features available in other shells.

[w-busybox]:
   https://en.wikipedia.org/wiki/BusyBox
   "Wikipedia — BusyBox"

## History Command

The [**`history`** command][ss64-history] (**bash** [**`history`**][bash-man-history]) will by default display a numbered list of previous commands. It has options to modify the history.

> **WARNING** — Persistent history can be a security issue, especially if you are in the habit of passing clear-text passwords to programs. Just don't; there are always alternative ways to pass passwords.

Normally, the cursor up (‹UP›) and cursor down (‹DOWN›) keys will scroll through the command-line history. Any command-line can be selected this way; edited if necessary; and re-executed by pressing ‹ENTER›.

In some places on a command-line, the exclamation mark (**`!`**) can be used for [history expansion][bash-man-hist-exp]. For example **`!!`** will expand and execute the previous command-line in the history; while **`!`**‹TAB›, will start history *completion* (if enabled).
 
[ss64-history]:
   https://ss64.com/bash/history.html 
   "ss64 — bash/history"
[bash-man-history]:
   https://www.gnu.org/software/bash/manual/bash.html#index-history
   "Bash Manual — 9.2 Bash History Builtins"
[bash-man-hist-exp]:
   https://www.gnu.org/software/bash/manual/bash.html#History-Interaction
   "Bash Manual — 9.3 History Expansion"

## Manipulating Command-Line History

In addition to history persistence, most shells provide mechanisms for browsing and searching the command history. Some common operations include:

 * Use the up and down arrow keys to navigate through the command history.

 * Search for a previously executed command by pressing ‹Ctrl+R› and typing a search string. Press ‹Ctrl+R› again to cycle through matches.

 * In **bash** and **zsh**, use the exclamation mark (**`!`**) character (sometimes called bang), followed by a string to re-execute the most recent command that starts with that string (e.g., **`!ls`** would execute the last `ls` command).

 * **`!!`** — Re-executes the last command.

 * **`!`**‹*number*› — Re-executes the command with the specified history ‹*number*›.

The **`history`** command displays the command history in **bash** and **zsh**. You can use options like `-c` to clear the history, `-w` to immediately save the current history, or `-d` followed by a number to delete a specific entry. In **dash**, the **`history`** command is not available.

These features make it easier to work with the command-line history, allowing you to quickly access and reuse previously executed commands.

# Command-Line Arguments

Following a ‹*command*›, separated by [whitespace][w-whitespace], ‹*arg*›ugments for the ‹*command*› may appear:

 * ‹*command*› &nbsp; ‹*arg*›<sub>1</sub>[ &nbsp; ‹*arg*›<sub>2</sub> … ‹*arg*›<sub>n</sub> ]

Below, **`echo`** is a ‹*command*› (a *built-in* command), follow by one or more ‹*arg*›uments:

```sh
$ echo ABC                       #⇒ABC
$ echo "ABC"                     #⇒ABC
$ echo  ABC    DEF    GHI        #⇒ABC DEF GHI
$ echo "ABC   DEF"   GHI         #⇒ABC   DEF GHI
$ echo 'ABC DEF GHI'             #⇒ABC DEF GHI
```

 * Note that quoting delimiters are ‘consumed’ by the shell.
 * Note that several spaces count as one (unless quoted or escaped).

If an ‹*arg*›ument contains special characters, including spaces or tabs, they must be escaped, or the whole argument must be quoted.

# Command-Line Options

Arguments that start with a dash (**`-`**) or two dashes (**`--`**) are ‘special’ arguments: called *options*. They are respectively, called *short options*, and *long options*. See [Script Options][idgh-shs1st-wiki-scripts-opts] for dealing with options in scripts.

[idgh-shs1st-wiki-scripts-opts]:
   06-Shell-Scripts#script-options
   "GitHub — Incus Data / Shell Script First / Shell Scripts # Script Options"

## Short Options

By [convention][posix-util-conv], and later defined by POSIX, arguments that start with a single dash (**`-`**), is called a *short option* or *switch* (and sometimes the term *flag* may be used instead of *switch*). The dash must be followed by a single letter; though some programs also accept a decimal digit after the dash. 

Initially most programs only supported short options; and options had to be passed before any additional non-option arguments; but many modern programs are flexible about that. More than one option is commonly allowed:

```sh
$ ls -l -a -t -r /etc
```

More than one character can follow the dash. If several characters follow the single dash, each character will be considered an option. This command-line has the same effect as the one above:

```sh
$ ls -latr /etc
```

This ‘collapsing’ if options is only valid if an option does not require an argument. Options requiring an argument, will often allow the argument to directly follow the option character, but most programs will allow whitespace separation between the option character and its argument. 

One example, is the **`-f`** option of the [**`tar`** command][man7-tar1]; it expects a **tar** file as argument. The following command-lines are all equivalent, assuming the `abc.tar` file exists:

```sh
$ tar -t -v -f abc.tar
$ tar -v -f abc.tar -t
$ tar -t -v -fabc.tar
$ tar -tv -f abc.tar
$ tar -tv -fabc.tar
$ tar -tvfabc.tar
```

As long as **`-f`** is last in a collapsed short option sequence, it still works. We recommend always adding a space before an option's argument (simply more readable).

Some programs will accept a single dash character only, which generally means ‘read from standard input’. An example is **`vim`**; here the command-line is piping the output of **`ls`** to the standard input of the **`vim`** editor. Normally, **`vim`** expects a file name as argument, but the single **`-`** tells it to read from standard input.

```sh
$ ls -la | vim -
```

> **NOTE** — Many programs use the [**getopt** library][w-getopt], or some equivalent; which explains the relatively consistent behaviour across so many programs. The C `getopt()` function is declared in the `<unistd.h>` header. GNU's C library adds extensions, and [**`getopt_long()`**][man7-getopt3].

See [**`getopt_demo.sh`**][idgh-shs1st-misc-getopt_demo_sh] for an example script.

[idgh-shs1st-misc-getopt_demo_sh]:
   https://github.com/incusdata/shs1st/tree/main/misc#getopt_demosh--short-options-example
   "GitHub — Incus Data / Shell Script First / Miscellaneous / Short Options Example"

## Long Options

Modern or more updated programs, also allow for *long options*, where options start with two dashes (**`--`**), normally followed by a *word*, e.g.: `--help`.

 * ‹*lopt*› &nbsp; $\Rightarrow$ &nbsp; **`--`**‹*word*›

When two dashes appear by themselves, further option processing will cease. Any argument that follow, even if they use option syntax, will simply be treated as arguments. This allows us, for example, to deal with files that start with a dash character:

```sh
$ touch -- -deleteme                #←create `deleteme` file.
$ echo -- "ABC DEF" >> -deleteme    #←add a line of text.
$ cat -- -deleteme                  #⇒ABC DEF
$ rm -- -deleteme
$ printf -ABC                       #⇒…invalid option…
$ printf -- -ABC                    #⇒-ABC
```

Some long options may require an argument. The argument can be whitespace separated from the option. Many implementations allow an equal sign (**`=`**) to separate the long option (‹*lopt*›) and its ‹*arg*›ument:

 * ‹*command*› &nbsp; ‹*lopt*›**`=`**‹*arg*›
 * ‹*command*› &nbsp; ‹*lopt*› &nbsp; ‹*arg*›

Many long options, have a short option equivalent. For **`tar`**, **`-f`** and **`--file`** are equivalent. We tend to use short options interactively, and use the long options in scripts to aid comprehension.

```sh
$ tar -tv --file=abc.tar
$ tar --file abc.tar -t -v
```

It is not guaranteed for a long option to have short option equivalent; nor the other way around — it all depends on the programs. Check its documentation.

[w-whitespace]:
   https://en.wikipedia.org/wiki/Whitespace_character
   "Wikipedia — White Space"
[posix-util-conv]:
   https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html#tag_12_01
   "POSIX — 12. Utility Conventions"
[man7-tar1]:
   https://man7.org/linux/man-pages/man1/tar.1.html
   "man7/Linux — tar(1) An archiving utilitiy"
[w-getopt]:
   https://en.wikipedia.org/wiki/Getopt
   "Wikipedia — getopt"
[man7-getopt3]:
   https://www.man7.org/linux/man-pages/man3/getopt.3.html
   "man7/Linux — getopt(3) (also getopt_long, etc.)"

## Sub-Command Options

Many command-line programs have grown to be so complex, that a single set of options will make it too complicated to use. One such program is **`git`**; another **`dotnet`**.

These programs have a set of ‘global options’ (`--help`), but must be generally be supplied with a *sub-command*. A sub-command in turn, has it owns set of options. These command-lines will have different results:

```sh
$ git --help
$ git add --help
$ git commit --help
```

In the above command-lines, the sub-commands are **`add`** and **`commit`**. They each have their own response to the `--help` option. Only one sub-command can be supplied at a time.

