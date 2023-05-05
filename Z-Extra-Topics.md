Eclectic collection of Unix-like OS and shell scripting topics not appearing elsewhere.

# Concepts

Some topics for clarification of concepts and shell terminology. 

## Strings

Shells do not have strict data types like strings or integers. Effectively, *everything* is just ‘text’. What we generally mean with *strings* are basically text enclosed in delimiters like single quotes and double quotes.

From the shell's perspective, a string like this is really just ‘one thing’, often called a ‹*word*› syntactically. Replacements and expansions within double quoted strings take place before the string is used (passed as argument, for example).

String delimiters do not have to appear on the same line. This means that a string can contain embedded newline characters. With double quoted strings spanning lines, this newline can be suppressed by ending a line with a backslash (normal explicit command continuation).

```sh
$ echo "ABC\
… DEF\
… GHI"
⇒ ABCDEFGHI
```

We often also think of a here document as a string potentially spanning multiple lines. By default, variable and command expansions still take place. When the ‹*marker*› is enclosed in single or double quotes, no expansions will occur. Using double quotes around the marker is confusing, so refrain from using them.

## Bashisms

Arguably, the most popular shell is **bash**. It is mostly POSIX-compliant but also includes numerous extensions and additional features that are not part of the POSIX standard. When **bash** is run as **sh** (e.g., by creating a symlink to **`bash`** with the name **`sh`** or by invoking **`bash`** with the command `bash --posix`, or `bash -o posix`), it enters [POSIX mode][gbm-posix-mode]. In this mode, Bash disables some of its extensions and tries to behave as a POSIX-compliant shell to maximize compatibility.

Here are some common ‘[bashisms][chk-bashisms]’ — features or syntax specific to **bash** that may not work in a POSIX-compliant shell, or in **bash*'s own POSIX mode:

 * **`[[`** … **`]]`** — Double brackets are used for conditional expressions in **bash**, offering more features than the standard single brackets (**`[`** … **`]`**), such as regular expression matching and improved handling of strings with spaces or special characters.

   &nbsp;&nbsp;&nbsp;&nbsp; **`if [[ "$‹variable›" == "‹value›" ]]; then …`**

 * **`<(‹command›)`** — Process substitution allows you to use the output or input of a command as if it were a file.

   ```{.sh}
   diff <(‹command1›) <(‹command2›)
   ```

 * Associative arrays — **bash** supports associative arrays.

   ```{.sh}
   declare -A array
   array=( ["key1"]="value1" ["key2"]="value2" )
   ```

 * **`$(( ‹expression› ))`** (arithmetic expression) — **bash** supports more advanced arithmetic expressions than POSIX-compliant shells.

   ```{.sh}
   result=$(( ++a + b++ * --c ))    #←increment & decrement.
   result=$(( a ^ b & c | ~d ))     #←bitwise operators.
   result=$(( a << b | b >> c ))    #←left/right shift.
   result=$(( a ? b : c ))          #←conditional operator.
   result=$(( !a ))                 #←variable indirection.
   ```

 * C-style for loops — **bash** supports C-style for loops, which are not part of the POSIX standard. Spaces nor special characters are significant between the double parentheses.

   ```{.sh}
   for ((i = 0; i < 10; ++i)); do
      ... 
   done
   ```

 * The **`function`** keyword — In **bash**, you can use the **`function`** keyword to define a function, but this is not POSIX-compliant.

These are just a few examples of ‘bashisms’. When writing shell scripts that need to be portable, it is essential to avoid using these **bash**-specific features. To ensure that a script is POSIX-compliant, you can use [**shellcheck**][shellcheck] to analyse your script and check for compatibility issues.

[gbm-posix-mode]:
   https://www.gnu.org/software/bash/manual/html_node/Bash-POSIX-Mode.html
   "Bash Manual — 6.11 Bash POSIX Mode"
[chk-bashisms]:
   https://www.mankier.com/1/checkbashisms
   "checkbashisms(1) — Check for bashisms in /bin/sh scripts"
[shellcheck]:
   https://www.shellcheck.net/
   "ShellCheck — Find bugs in your shell scripts"

## SIGHUP Signal

Processes can receive the SIGHUP signal under a few different conditions, but it is most commonly sent when the terminal or session controlling the process is closed. Specifically, the SIGHUP signal is sent to all processes in a session when the session parent terminates, either due to a user logging out or a network connection being dropped.

### Reload Configuration

In addition to session termination, the SIGHUP signal may also be sent by some services or daemons to indicate that they should reload their configuration or restart themselves. This is because conventionally, the SIGHUP signal is intended to indicate that a process should re-read its configuration or restart itself in a clean state.

Overall, it's important to note that the exact behaviour of SIGHUP can vary depending on the specific program or process receiving the signal. While many programs may respond to SIGHUP by reloading configuration or restarting, others may ignore the signal entirely or interpret it differently.

### Process Termination

When a parent process terminates, the operating system will send a SIGHUP signal to any child processes that are still running. This includes any background jobs that were started by the parent process.

The SIGHUP signal is typically used to indicate that a process should terminate, but in the case of a background job, the default behaviour is often to simply stop the job. This can be problematic if the job was performing some critical task or if it was in the middle of a long-running operation. To prevent this behaviour, it's common to use the `nohup` command to run background jobs that will continue running even if the parent process terminates.

### SIGHUP & nohup

Using `nohup` will detach the job from the terminal and redirect its input and output to files, allowing it to continue running even if the terminal is closed or the parent process terminates. When a job is started with `nohup`, the SIGHUP signal will still be sent to the job, but it will be ignored by default. This allows the job to continue running without being interrupted or terminated by the signal.

It's important to note that a process started with `nohup` may still generate standard output or standard error text that will be redirected to `nohup.out` by default. To prevent this, it's common to redirect the output to a file when using `nohup`, as in:

```sh
$ nohup command > logfile 2>&1 &
```

### Zombies

A zombie process is a process that has completed execution but its parent process has not yet called `wait()` or `waitpid()` to retrieve its exit status. In this state, the process still exists in the process table, but it is not actively executing and its exit status has not yet been reported to the parent process or the system.

In contrast, a process started with `nohup` will continue running even if its parent process has terminated. The process will be inherited by the system's `init` or equivalent process, which will eventually call `wait()` or `waitpid()` to retrieve its exit status and remove it from the process table. Therefore, a process started with `nohup` will not become a zombie process.

A process started with `nohup` that continues running after its parent has terminated is thus not a zombie process.

## Bash vs Zsh

[Bash][w-bash] (Bourne-Again SHell) and [Zsh][w-zsh] (Z Shell) are both Unix shells, which are command-line interfaces (CLIs) for interacting with an operating system. While they share many features, there are some key differences between the two:

[w-bash]:
   https://en.wikipedia.org/wiki/Bash_(Unix_shell)
   "Wikipedia — Bash (Unix Shell)"
[w-zsh]:
   https://en.wikipedia.org/wiki/Z_shell
   "Wikipedia — Z Shell (Zsh)"
[w-cli]:
   https://en.wikipedia.org/wiki/Command-line_interface
   "Wikipedia — Command-Line Interfaces (CLI)"

### Interactivity & Customization

Zsh is known for its advanced interactive features, allowing users to heavily customize their shell experience. For example, Zsh supports themes and plugins, which can be managed by various frameworks like Oh My Zsh or Prezto.

Bash, on the other hand, is more conservative when it comes to customization, with fewer built-in interactive features.

### Autocompletion

Zsh has superior autocompletion capabilities compared to Bash. It can suggest completions based on context, such as files in a directory, command history, or even command options.

Bash also supports autocompletion, but its features are more basic, typically limited to file and command name completion.

### Command History

Zsh can search the command history using incremental pattern matching and allows users to share command history across multiple sessions.

Bash also maintains command history, but it lacks some of the advanced search and sharing features found in Zsh.

### Globbing & Expansion

Zsh provides advanced file globbing features, such as recursive globbing (e.g., **/*.txt) and qualifiers for filtering results.

Bash supports basic file globbing, but it does not have the same level of advanced features as Zsh.

### Scripting

Both Bash and Zsh are powerful scripting languages. However, Zsh has a more advanced and consistent syntax, which can make it easier to write complex scripts.

Bash scripts are generally more portable, as Bash is the default shell on many Linux distributions and macOS (prior to version 10.15 Catalina). If you need a script to run on multiple systems, Bash might be a better choice.

### Startup Files

Zsh and Bash have different startup files (`.zshrc` and `.bashrc`, respectively), which are used to configure the shell environment. This means that you may need to migrate or adapt your configuration if you switch between the two shells.

Zsh always loads `$HOME/.zshenv` if present for both interactive, and non-interactive shells.

### Compatibility:

Zsh is mostly compatible with Bash, which means that most Bash scripts will run without modification in Zsh. However, there might be some edge cases where specific Bash syntax or features are not supported in Zsh.

If you have existing Bash scripts and want to switch to Zsh, it is generally recommended to test them for compatibility before making the switch.

# Signals & Traps

[Signals][w-signal] or *interrupts* is a form of [inter-process communication][w-ipc] (IPC), which involves sending a *signal* to a process given a process ID (PID). Signals are often send with the [**kill(1p)**][man7-kill1p] command. A process can elect to [**trap(1p)**][man7-trap1p] or *handle* any given signal, ignore it, or let the shell handle it.

[w-signal]:
   https://en.wikipedia.org/wiki/Signal_(IPC)
   "Wikipedia — Signal (IPC)"
[man7-kill1p]:
   https://man7.org/linux/man-pages/man1/kill.1p.html
   "kill(1p) — Terminate or signal process"
[man7-trap1p]:
   https://www.man7.org/linux/man-pages/man1/trap.1p.html
   "trap(1p) — Trap/Handle signals"
[w-ipc]:
   https://en.wikipedia.org/wiki/Inter-process_communication
   "Wikipedia — Inter-Process Communication"

## Signals

Signals have numerical values, but many tools accept a named value. For example, **INT** (often documented as **SIGINT**), has numerical value **2**. This signal is send to the foreground process when ‹Ctrl+C› is pressed.

Here is a list of some important POSIX-compliant signals, some of which can be instigated from the terminal keyboard (assuming it is not in [raw mode][w-term-mode]).

#### Table: POSIX-Compliant Signals
| signal | description                                                 |
|:-------|:------------------------------------------------------------|
| **ABRT**&nbsp;(6)  | Abort signal from C [**abort(3)**][man7-c-abort] API function. |
| **ALRM**&nbsp;(14) | Timer signal from C [**alarm(2)**][man7-c-alarm] function. |
| **CONT**&nbsp;(18) | Continue if stopped with **SIGSTOP** (‹Ctrl+Q›). |
| **HUP**&nbsp;(1)   | Hangup detected on controlling terminal or death of controlling process. |
| **INT**&nbsp;(2)   | Interrupt from the keyboard with ‹Ctrl+C›. |
| **KILL**&nbsp;(9)  | Send untrappable termination signal. |
| **QUIT**&nbsp;(3)  | Quit from the keyboard with core dump (‹Ctrl-\\›). |
| **STOP**&nbsp;(19) | Stop process (‹Ctrl+S›). |
| **TERM**&nbsp;(15) | Termination signal. |
| **TSTP**&nbsp;(20) | Stop typed at terminal (‹Ctrl+Z›). |

The command ‘[**kill(1p)**][man7-kill1p] **-l**’ command will list all signals the shell supports by name. Signals like **SIGKILL**, cannot be handled (trapped) in scripts.

The **bash** shell also support some *pseudo-signals*, where **EXIT** can be simulated in a older POSIX-compliant shells with ‘[**trap**][man7-trap1p] … **0**’. Though not explicitly stated, modern POSIX shells do support **EXIT**.

#### Table: Bash Pseudo-Signals
| signal | description                                                 |
|:-------|:------------------------------------------------------------|
| **DEBUG**  | Fires before every command (found in **\$BASH_COMMAND**). |
| **ERR**    | Send when any command exits with non-zero exit code. |
| **EXIT**&nbsp;(**0**) | Send just before script exits normally, or with [**exit(1p)**][man7-exit1p]. |
| **RETURN** | Send when a shell function or sourced script terminates. |

The **zsh** shell supports the same pseudo-signals, but does not have and equivalent for **\$BASH_COMMAND**. It has other [options][man-zshopts] to help facilitate debugging.

[man7-c-abort]:
   https://man7.org/linux/man-pages/man3/abort.3.html
   "abort(3) — <stdlib.h> — Cause abnormal process termination"
[man7-c-alarm]:
   https://man7.org/linux/man-pages/man2/alarm.2.html 
   "alarm(2) — <unistd.h> — Set an alarm clock for delivery of a signal"
[w-term-mode]:
   https://en.wikipedia.org/wiki/Terminal_mode
   "Wikipedia — Terminal Modes"
[man7-exit1p]:
   https://man7.org/linux/man-pages/man1/exit.1p.html
   "exit(1p) — Cause shell or script to exit"
[die-zshopts]:
   https://linux.die.net/man/1/zshoptions
   "zshoptions — setopt / getopt"
[man-zshopts]:
   https://manned.org/zshoptions.1
   "ZSHOPTIONS(1) — zsh options (setopt/unsetopt)"

## Traps

The [**trap(1p)**][man7-trap1p] command can execute arbitrary ‹*command*›s or functions for one or more ‹*signal*›s.

&nbsp;&nbsp;&nbsp;&nbsp; [**trap**][man7-trap1p] &nbsp; ‹*command*› &nbsp; ‹*signal₁*›[ ‹*signal₂*› … ]

The ‹*command*› is often enclosed in quotes, especially if it contains multiple commands separated with semicolons.

```sh
trap 'echo "Terminating" ; echo "NOW"' EXIT
echo "First echo" ; echo "Last echo"
```

The ‹*command*› can also be a function name, which need only be defined once the ‹*command*› is executed. This is the recommended pattern if multiple commands are involved.

```sh
trap handle_exit EXIT
handle_exit() { echo "Terminating" ; echo "NOW"; }
echo "First echo" ; echo "Last echo"
```

A signal can be ignored by setting the command to an empty string.

```sh
#!/usr/bin/env sh
trap '' INT                   #← ignore ‹Ctrl+C›.

count=10
while [ $count -gt 0 ]; do
   printf "%2d " $count ; sleep 1
   count=$((count - 1))
done
echo "Done"
```

We can reset a [**trap**][man7-trap1p] by replacing the ‹*command*› with a hyphen (**-**). Subsequent ‹*signal*›s will then exhibit their normal behaviour.

&nbsp;&nbsp;&nbsp;&nbsp; [**trap**][man7-trap1p] &nbsp; **-** &nbsp; ‹*signal₁*›[ ‹*signal₂*› … ]

Probably the most common use of [**trap**][man7-trap1p] is to trap the **EXIT** *pseudo-signal*, where we use the ‹*command*› to perform cleanup tasks like deleting temporary files. To also perform the cleanup if the user were to press ‹Ctrl+C›, we also have to trap the SIGINT (**INT**) signal.

```sh
#/usr/bin/env sh
# Create temporary file, use it, and ensure it is deleted
# when the script exits, or the user pressed ‹Ctrl+C›.
#
tmpfile="$(mktemp)"               #← create temporary file.
trap cleanup EXIT INT             #← trap EXIT (0) and INT.

cleanup () {                      #← cleanup function.
   printf "\b\bRemoving $tmpfile\n"
   rm "$tmpfile"
   trap - EXIT INT                #← disable trap.
   exit
   }

echo "Some text" >> "$tmpfile"    #← use temporary file.

count=10                          #← ‘work’ for 10 seconds.
while [ $count -gt 0 ]; do
   printf "%2d: %s\n" "$count" "$(cat $tmpfile)"
   count=$((count - 1))
   sleep 1
done
```

The **bash** and **zsh** pseudo-signal **ERR** is executed whenever a command in the script returns a non-zero exit code. In **bash**, the offending command is also available in the \$BASH_COMMAND variable, just like it is when handling a **DEBUG** pseudo-signal.

One can use one function to handle multiple signals differently, by passing the function an argument as part of the [**trap**][man7-trap1p]'s ‹*command*›.

```sh
#!/usr/bin/env sh

handle_signal() {
   case $1 in
      INT)
         echo "SIGINT, Ctrl-C..."
         exit 1 ;;
      TERM)
         echo "SIGTERM, killed..."
         exit 2 ;;
      EXIT)
         echo "SIGTERM, exiting..." ;;
      HUP)
         echo "SIGHUP, reloading..."
         # reload setting/reset script 
         ;;
      *) echo "Unexpected signal: $1" ;;
   esac
   }

trap 'handle_signal INT'  INT
trap 'handle_signal TERM' TERM
trap 'handle_signal EXIT' EXIT 
trap 'handle_signal HUP'  HUP

count=10
while [ $count -gt 0 ]; do
   printf "%-2d: Running... (‹Ctrl+C› exits); " $count
   printf "send SIGHUP to ‘reload’\n"
   sleep 1
   count=$((count - 1))
done
```

It would be best to run the above script as a background job in a separate terminal or window. Then it will be easy to find the process ID (‹*pid*›). In another terminal, you can send it signals with ‘[**kill**][man7-kill1p] **-**‹*signal*› ‹*pid*›’.

# Commands

A number of arbitrary commands that are not necessarily that common, but which may be useful.

## [COMMAND][man7-command1p]

The [`command`][man7-command1p] shell built-in is available in most Unix-like shells. It is used to run a specified command, bypassing any function or alias that may have the same name. It has several uses, including:

 * Running a command with a specified set of arguments. For example,<br/>
    `command ls -l`<br>
    will run the `ls` command with the `-l` option.

 * Running a command with a specified path. For example,<br/>
    `command /usr/bin/ls`<br/>
    will run the `ls` command located in the `/usr/bin` directory.

 * Running a command without any shell functions or aliases that may have the same name. For example, if you have a function or alias named `ls` that does something different than the standard ls command executable, you can run the actual `ls` command with:<br/>
    `command ls`

 * Using the command built-in with the `-v` option can be used to check if a command exists and is executable. For example,<br/>
    `command -v ls`<br/>
    will return the path to the `ls` command if it exists and is executable.

Here is an example usage of command with a custom file descriptor:

```sh
$ exec 5< input.txt
$ command cat <&5
```

In this example, `exec 5< input.txt` opens the `input.txt` file for reading and assigns file descriptor `5` to it. The `command cat <&5` line runs the `cat` command and redirects its standard input to file descriptor `5`, effectively reading from `input.txt`.

[man7-command1p]:
   https://man7.org/linux/man-pages/man1/command.1p.html
   "man7/command(1p) — Execute a simple command"

## [ENV][man7-env1p]

In the context of POSIX shells, both `‹var›=‹value› ‹command›` and ‘`env ‹var›=‹value› ‹command›`’ are used to set environment variables for the duration of the single command. However, there are some differences between the two:

[man7-env1p]:
   https://man7.org/linux/man-pages/man1/env.1p.html
   "man7/env(1p) — Set the environment for command invocation"

### Built-In vs External Command:

**`‹var›=‹value› ‹command›`**:

This is a shell syntax feature, where you set an environment variable to the value for the duration of the command that follows it. It is a built-in mechanism in POSIX-compliant shells, such as **bash**, **sh**, **zsh**, or **ksh**. The variable assignment is done directly by the shell itself.

**`env ‹var›=‹value› ‹command›`**:

The [`env`][man7-env1p] command is an external program, usually found in `/usr/bin/env` or a similar location. It sets the environment variable to the value and then runs the specified command in a separate process. The variable assignment is done by the `env` command, not by the shell itself.

### Inheritance of the Environment Variable:

Both methods will set the environment variable only for the duration of the specified command, and the variable will not persist in the current shell environment. However, with `env ‹var›=‹value› ‹command›`, the variable is set for the new process created by the `env` command, and it will be inherited by any child processes spawned by that command.

In most cases, the difference between the two methods will not significantly impact the behaviour of the command you are running. However, in some specific cases or when dealing with non-POSIX-compliant shells or programs, you might observe differences in behaviour. In general, ‘`‹var›=‹value› ‹command›`’ is more portable across various shells, while ‘`env ‹var›=‹value› ‹command›`’ can be used to set environment variables for programs that are not necessarily shell scripts.

## [XARGS][man7-xargs1p]

The `xargs` command is a powerful utility used in Unix-based systems for reading items from standard input, separated by lines, spaces, or other delimiters, and then executing a specified command with those items as arguments. It is commonly used in conjunction with other commands, like find, to perform batch operations on multiple files or other inputs. Output of commands are commonly piped to `xargs`.

[man7-xargs1p]:
   https://man7.org/linux/man-pages/man1/xargs.1p.html
   "man7/xargs(1p) — Construct argument lists and invoke utility"

### Common Options

 * **`-I`** —  Specifies a placeholder that will be replaced with the input item in the command line. This allows you to control where the input item appears in the command.

 * **`-L`** — Specifies the number of input items to be passed to the command at once. By default, `xargs` passes as many items as possible, limited by the system's argument list size.

  * **`-0`** ‖ **`--null`** — Causes `xargs` to read input items separated by a null character (`\0`) instead of whitespace or newlines. This is useful when working with file names containing spaces, newlines, or other special characters.

  * **`-P`** — Specifies the maximum number of processes to run in parallel. By default, xargs runs one command at a time. This option can be used to speed up operations by running multiple commands concurrently.

  * **`-t`** ‖ **`--verbose`** — Prints the command line before executing it. This is useful for debugging and understanding what `xargs` is doing.

In the following example, `find` searches for files with a `.bak` extension and prints their paths. Then `xargs` reads the paths and passes them to the `rm` command to delete the files.

```sh
# Delete all files with a .bak extension
$ find . -name "*.bak" -print | xargs rm
```

In the next example, `echo` prints the file names, and `xargs` passes them as arguments to the `grep` command, which searches for the specified pattern in the files.

```sh
# Run grep on multiple files
$ echo "file1 file2 file3 …" | xargs grep "pattern"
```

The `find` commands searches for `.txt` files and prints their paths in the next example. Then `xargs` with the `-I` option specifies a placeholder `{}`, that will be replaced with the input item in the command line. This allows you to control where the input item appears in the `mv` command, which moves each found file to the `/tmp` directory.

```sh
# Using the -I option to control argument placement
$ find . -name "*.txt" -print | xargs -I {} mv {} /tmp
```

In the next example, `find` searches for `.log` files and prints their paths. Then `xargs` uses the `-L` option to pass two file paths at once to the `gzip` command, compressing two files in each invocation.

```sh
# Pass multiple input items at once
$ find . -name "*.log" -print | xargs -L 2 gzip
```

The next example uses `find` to search for `.txt` files and print their paths separated by null characters using the `-print0` option. Then `xargs` uses the `-0` option to read input items separated by null characters and passes them to the `cp` command to copy the files to the `/tmp` directory. This allows you to handle file containing spaces or other special characters.

```sh
# Handle file names with special characters
$ find . -name "*.txt" -print0 | xargs -0 -I {} cp {} /tmp
```

This last example compresses all `.txt` files using `gzip` in parallel, with up to 4 processes running at the same time.

```sh
# Process multiple input items in parallel
$ find . -name "*.txt" | xargs -P 4 -n 1 gzip
```

In summary, `xargs` is used for processing and executing commands on multiple input items by repeatedly call any ‹*command*›, passing it arguments.

## [DIFF][man7-diff1p] & [PATCH][man7-patch1p]

Although [`diff`][man7-diff1p] can be useful by itself, it is arguably most commonly used with the `-u` option and the [`patch`][man7-patch1p] command.

```sh
$ diff file1.txt file2.txt
```

### DIFF Example

Assuming the `file1.txt` and `file2.txt` have the following content: 

```
Line file1.txt:           file2.txt
──── ───────────────────  ─────────────────────
 01  apple                apple
 02  banana               blackberry
 03  cherry               cherry
 04  date                 orange
 05  orange               fig
 06  fig                  grapefruit
 07  grape                grape
 08  pear
```

With respect to `file1.txt`, `file2.txt` has the following changes:

 * `banana` has been replaced by `blackberry`;
 * `date` has been removed;
 * `grapefruit` has been added after `fig`; and
 * `pear` has been removed.

The result of `diff -u file1.txt file2.txt` will be something like the following (timestamps removed):

```
--- file1.txt
+++ file2.txt
@@ -1,7 +1,7 @@
@@ -1,8 +1,7 @@
 apple
-banana
+blackberry
 cherry
-date
 orange
 fig
+grapefruit
 grape
-pear
```

Let's break down and explain the output:

 * `--- file1.txt` and `+++ file2.txt` — File names and the timestamps of when the files were last modified. The timestamps are in the format YYYY-MM-DD HH:MM:SS, followed by fractions of a second and the timezone offset.

 * `@@ -1,8 +1,7 @@` — A *chunk header* that shows the line ranges in both files affected by the changes. In this case, the changes occur in lines `1` to `8` in the first file and lines `1` to `7` in the second file.

 * `-` (minus) — These lines indicate that a line has been removed from the first file. In this case, the lines "banana", "date", and "pear" have been removed from file1.txt.

 * `+` (plus) — These lines indicate that a line has been added to the second file. In this case, the lines `blackberry` and `grapefruit` have been added to `file2.txt`.

Unchanged lines are shown without any prefix. In this case, lines with `apple`, `cherry`, `orange`, `fig`, and `grape` are unchanged.

### PATCH Example

The [`patch`][man7-patch1p] command applies changes to a file from a *patch file*, essentially updating it to match the other file. This process is useful for sharing code changes, applying bug fixes, or merging contributions from multiple developers, since only the patch file need to be distributed.

```sh
# Create patch file
$ diff -u file1.txt file2.txt > patchfile.patch
```

Once we have `patchfile.patch`, anybody who has `file1.txt`, and not `file2.txt`, can ‘apply the patch’ to create `file2.txt`. In real life this will be the same file, which somebody has modified, and then distributed `patchfile.patch`.

```sh
# Patch `file1.txt` to become like `file2.txt`
$ patch file1.txt patchfile.patch
```

You can also reverse that changes:

```sh
# Reverse patched changes
$ patch -R file1.txt patchfile.patch
```

It is also possible to create a ‘multi-file patch’ and apply this patch to multiple files in a directory, for example, a project source code directory.

```sh
# Create multi-file patch 
$ diff -urN ‹orginal-dir›/ ‹modified-dir› > multi-file.patch
```

To apply this `multi-file.patch`, first make the parent of `‹original-dir›` the current working directory. Copy `multi-file.patch` to this directory. Then run:

```sh
# Apply multi-file patch
$ patch -p1 < multi-file.patch
```

This command will apply the changes from `multi-file.patch` to the appropriate files in the current directory and its subdirectories. The `-p1` options causes first-level paths to be stripped.

[man7-diff1p]:
   https://man7.org/linux/man-pages/man1/diff.1p.html
   "man7/diff(1p) — Compare two files"
[man7-patch1p]:
   https://man7.org/linux/man-pages/man1/patch.1p.html
   "man7/patch(1p) — Apply changes to files"

## [SET][man7-set1p]

The POSIX [**set(1p)**][man7-set1p] and **bash**'s [**set**][brm-set] built-in command, have much in common, and is quite complicated. With no options or arguments, [**set**][man7-set1p] will display all environment variables and functions.

&nbsp;&nbsp;&nbsp;&nbsp; **set** &nbsp; [ ‹*options*› ] &nbsp; [ ‹*arg*› &nbsp; … ]

Any ‹*arg*›uments passed to [**set**][man7-set1p], will be assigned to the numbered special variables or *positional parameters*: **\$1**, … , **\$9**. The number of ‹*arg*›uments will be stored in **\$#**. If no ‹*arg*›uments follow ‘[**set**][man7-set1p] **--**’, **\$#** will be set to 0, and the positional parameters will be all unset. See [**getopt_demo.sh**][idgh-shs1st-misc-getopt_demo_sh] where we used ‘[**eval**][man7-eval1p] [**set**][man7-set1p] **--** **"$@"**’ to set the positional parameters.

Here are some common ‹*options*›:

| option   | description                                                     |
|:--------:|:----------------------------------------------------------------|
| **-C**   | Prevents output redirection (**>**) from overwriting files. |
| **-e**   | Causes script to exit when any (non-pipeline) error occurs. |
| **-f**   | Disables path and filename expansion. |
| **-n**   | Syntax checks commands (read but do not execute). |
| **-o**   | Without argument, lists all shell options, else sets shell options. |
| **+o**   | Expands current shell options as a series of [**set**][man7-set1p] commands. |
| **-u**   | Fails when referencing unset environment variables. |
| **-v**   | Writes commands to standard error as it reads them. |
| **-x**   | Traces (echo's) commands as they are executed. |
| **--**   | Prevents following ‹*arg*›uments to be treated as ‹*options*›. |

A plus (**+**) instead of a hyphen (**-**) in front of an option, will turn it off.

The **-o** option can take a ‹*shell-opt*›ion as argument. Some of these are equivalent to the options that start with a hyphen; for example: ‘[**set**][man7-set1p] **-o** **verbose**’ is equivalent to ‘[**set**][man7-set1p] **-v**’. Here are some common ‹*shell-opt*›ions:

| option     | description                                                     |
|:-----------|:----------------------------------------------------------------|
| **emacs**  | Use Emacs keybindings in command-line editing.     |
| **ignoreeof** &nbsp; | Prevents interactive shell from exiting with ‹Ctrl+D›.     |
| **nolog**  | Prevents history logging of function definitions.     |
| **vi**     | Use Vi keybindings in command-line editing.     |
| **pipefail** &nbsp; | (Non-POSIX) Like **-e**, but also fails for errors in pipelines. |

[man7-set1p]:
   https://man7.org/linux/man-pages/man1/set.1p.html
   "set(1p) — Set or unset options and positional parameters (arguments)"
[ss64-bash-set]:
   https://ss64.com/bash/set.html
   "SS64 — bash / set — Change shell option and set positional parameters (arguments)"
[brm-set]:
   https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html
   "Bash Reference — 4.3.1 The Set Builtin"
[man7-eval1p]:
   https://man7.org/linux/man-pages/man1/eval.1p.html
   "eval(1p) — Construct command by concatenating arguments"
[idgh-shs1st-misc-getopt_demo_sh]:
   https://github.com/incusdata/shs1st/tree/main/misc#getopt\_demosh--options-example
   "GitHub — Incus Data / Shell Script First / misc / getopt\_demo.sh"

