Files and directories have meta-data associated with them. The most historical are the normal permissions you see with `ls -l`. Later Unix and Linux file systems support additional meta-data in the form of *attributes*.

First, we discuss ‘[normal](#permissions)’ permissions, then ‘[special](#sticky-bit)’ permissions, and then [attributes](#attributes). In the context of shell scripting, the [executable](#executables) bit is of particular importance.

# Standard Permissions

On Unix-like file-systems, [permissions][w-fs-perms] are basically a set of bits (or *flags*) arranged into a special category, and three main categories; all combined into one. The default permissions for new files and directories, are controlled by the [**umask**][w-umask] setting.

The permission ‹*categories*› are:

 * [special](#special-bits) — extra bit for each category, with different meanings:
   * `SUID` — `100`<sub>2</sub> (binary)  `4`<sub>8</sub> (octal)
   * `SGID` — `010`<sub>2</sub> (binary)  `2`<sub>8</sub> (octal)
   * *sticky* — `001`<sub>2</sub> (binary)  `1`<sub>8</sub> (octal)

<!-- -->

 * **owner** &nbsp; ← &nbsp; permissions for the file owner only.
 * **group** &nbsp; ← &nbsp; permissions for all group members.
 * **other** &nbsp; ← &nbsp; all others (non group members or owner).

Each category has its own set of *read*, *write* and *execute* bits, giving a total of 6 bits in binary: `111 111 111`<sub>2</sub>; or 3 digits in octal: `777`<sub>8</sub>; which is equivalent to: `rwx rwx rwx`.

 * **`r`** — read — `100`<sub>2</sub> (binary)  `4`<sub>8</sub> (octal)
 * **`w`** — write — `010`<sub>2</sub> (binary)  `2`<sub>8</sub> (octal)
 * **`x`** — execute — `001`<sub>2</sub> (binary) `1`<sub>8</sub> (octal)

The permissions can be viewed using `ls -l`, which *also* show the ‹*type*› of the file as the first character. Bits that are off, are shown with `-`. For any category's special bit that is off, either `-` or `x` will be shown.

&nbsp;&nbsp;&nbsp;&nbsp;‹*type*› ‹*owner-rwx*› ‹*group-rwx*› ‹*other-rwx*›

| ‹*type*›  | description  |
| :-:       | :--- |
| `-`       | normal file (may have `s` instead of `x` for owner & group)  |
| `b`       | block file/device |
| `c`       | character file/device |
| `C`       | special character file/device |
| `d`       | directory (may have `t` instead of `x` in *other* catagory) |
| `l`       | symbolic link |
| `p`       | pipe (FIFO) |
| `s`       | socket |
| `?`       | other |

[w-umask]:
   https://en.wikipedia.org/wiki/Umask
   "Wikipedia — umask"

# Directory Permissions

The permissions applied to a directory has slightly different results, compare to the same permissions on files.

If the `r` (read) permission is enabled, it means that the contents of the directory can be read. This does not mean you can read the *contents* of files in the directory. You can only get the file names, and no further information. You can also not make such a directory your current directory if only the read bit is set.

The official line is that the `w` (write) permission on a directory enables an eligible user to write or modify the directory. This means that the user can create, delete or rename files and directories within that directory. This is not supported in practice; try the following:

```sh
$ mkdir deleteme; chmod 666 deleteme; ls -lad deleteme
⇒ drw-rw-rw ... deleteme
$ touch deleteme/somefile.txt
⇒ Permission denied
$ chmod a+x deleteme; rm -rf deleteme
```

For anything useful to work with a directory, the `x` (executable) bit must be set. This allows users to set this directory, or a subdirectory, as the current working directory. It does not allow listing the permissions and attributes of files and subdirectories. For that the read permission bit must be set.

# Change Permissions

Permissions can be changed with the [**`chmod`** command][man7-chmod1]. It conveniently accepts an octal argument. Each octal digit can be easily visualised as, or converted to, binary. For example:

&nbsp;&nbsp;&nbsp;&nbsp;`755`<sub>8</sub> &nbsp; = &nbsp; `111 101
101`<sub>2</sub> &nbsp; ≡
&nbsp; `rwx r-x r-x`  
&nbsp;&nbsp;&nbsp;&nbsp;`644`<sub>8</sub> &nbsp; = &nbsp; `110 100
100`<sub>2</sub> &nbsp; ≡
&nbsp; `rw- r-- r--`.

The only problem with the octal option, is that you have to set *all* the bits at once. This leads to another option which has this basic syntax:

* **`chmod`** &nbsp; ‹*category*›**`+`**‖**`-`**‹*flags*›
* ‹*category*› &nbsp; ⇒ `a` (all) ‖ `u` (owner) ‖ `g` (group) ‖ `o` (other)
* ‹*flags*› &nbsp; ⇒ `r` (read) ‖ `w` (write) ‖ `x` (execute).

So, for example: `chmod a+r` will set the `r`ead bit for all groups, without affecting other bits. Similarly: `chmod a-r`, will *clear* the `r`ead bits for all.

The ‹*category*› and ‹*flags*› can be combined, for example: ‘`chmod a+rw,u+x` ‹*file*›’.

> **NOTE** — Setting a file's executable bit does not automatically make it
  executable. It has to be a binary executable program, or it must be a script
  with a [shebang][w-shebang] (*hash-bang*) line.

# Special Bits

An extra octal digit contains three ‘special’ bits. The rightmost bit (weight `1`), is the [sticky bit](#sticky-bit), and is the special bit for the ‘other’ category. The next bit, with weight `2`, is the SGID bit, and is the special bit for the ‘group’ category. The last (weight `4`), is the SUID bit, and is the special bit for the ‘owner’ category. The latter two are discussed [later](#suid--sgid-bits).

 * [SUID](#suid--sgid-bits) (owner) &nbsp; → &nbsp; `100`<sub>2</sub> (`4`<sub>8</sub>)
 * [SGID](#suid--sgid-bits) (group) &nbsp; → &nbsp; `010`<sub>2</sub> (`2`<sub>8</sub>)
 * [Sticky](#sticky-bit) (other) &nbsp; → &nbsp; `001`<sub>2</sub> (`1`<sub>8</sub>)

[w-fs-perms]:
   https://en.wikipedia.org/wiki/File-system_permissions
   "Wikipedia — File-System Permissions"
[man7-chmod1]:
   https://www.man7.org/linux/man-pages/man1/chmod.1.html
   "man7/Linux — chmod(1) — Change file mode bits"
[w-shebang]:
   https://en.wikipedia.org/wiki/Shebang
   "Wikipedia — Shebang"

## Sticky Bit

The [sticky bit][w-sticky-bit] is a special permission flag that applies to the special bit for the ‘others’ category. When set on a directory, it prevents unprivileged users from removing or renaming files within that directory unless they own the file or the directory. This is called the *restricted deletion flag* for the directory.

Only the owner and `root` user can delete or rename files within a directory with the sticky bit set. A common example of this is the `/tmp` directory.

To set or clear the sticky bit on a ‹*dir*›ectory, you use ‘`chmod +t` ‹*dir*›’, or ‘`chmod -t` ‹*dir*›’, respectively. The `t` will be shown in the permission flags (instead of `x`) when you use `ls -l`, if the `x` bit is *also* set. If the `x` bit is not also set, a capital `T` will  be shown.

For example, consider the following output from **`ls`** for some file/directory:

&nbsp;&nbsp;&nbsp;&nbsp;`drwxr-xr-t` … ‹*some-dir*›

We can interpret the information as follows:

* `d` ← shows it is a directory.
* `r-t` ← sticky bit is set *and* `x` bit is set 

On the other hand, consider this output from **`ls`** for some file/directory:

&nbsp;&nbsp;&nbsp;&nbsp;`drwxr-xr-T` … ‹*some-dir*›

We can interpret the information as follows:

* `d` ← shows it is a directory.
* `r-T` ← sticky bit is set and `x` bit is *not* set 

To set the special bits using octal notation, the bits to be set, must appear as an octal digit before the normal three digits for owner, group, and others categories.

```sh
$ chmod 1754 ‹somedir›     #←sticky, no `x`.
$ ls -l ‹somedir›          #⇒drwxr-x-r-T …
$ chmod 1755 ‹somedir      #←sticky, and `x`.
$ ls -l ‹somedir›          #⇒drwxr-x-r-t …
$ chmod 4655 ‹someexe›     #←SUID, no `x`.
$ ls -l ‹someexe›          #⇒-rwSr-x-r-x …
$ chmod 4755 ‹someexe›     #←SUID, and `x`.
$ ls -l ‹someexe›          #⇒-rwsr-x-r-x …
$ chmod 7755 ‹someexe›     #←SUID, SGID & sticky, and ..x..x..x.
$ ls -l ‹someexe›          #⇒-rwsr-s-r-t …
```

The *effects* of the `SUID` and `SGID` bits, will be discussed next.

[w-sticky-bit]:
   https://en.wikipedia.org/wiki/Sticky_bit
   "Wikipedia — Sticky Bit"

## SUID & SGID Bits

`SUID` ([Set User ID][w-setuid]) and `SGID` (Set Group ID) are special types of Unix/Linux file permission sets that permit certain users to run specific programs with elevated privileges. We use [**`chmod`**][man7-chmod1] to set or clear these bits. It is the special bit for the ‘owner’ category.

`SUID` is a Unix access rights flag that allows users to run an executable with the permissions of the executable’s owner instead of the user actually executing the program.

`SGID` works similarly, but is the special bit for the ‘group’ category. In this case, group permissions will apply, regardless of the groups the user executing the program belongs to.

You can set the `SUID` bit on a file by using the `chmod` command with the `u+s` option. Similarly, you can set the `SGID` bit on a file by using ‘`chmod g+s` ‹*file*›’. For example:

```sh
$ chmod u+s demo             #←set SUID bit.
$ chmod g+s demo             #←set SGID bit.
```

These bits can only be modified by `root`, or the file owner. They will be shown as an `s` character in the `x` position, if the `x` is *also* set. If `x` is not set, a capital `S` will be shown.

> **NOTE** — Although one can set `SUID` on directories, it is ignored on most Linux and Unix systems.

Setting the `SGID` permission on a directory causes files and subdirectories created within it to inherit its group ownership, rather than the primary group of the file-creating process. Created subdirectories also inherit the `SGID` bit. The policy is only applied during creation and thus only prospectively. Directories and files existing when the `SGID` bit is applied are unaffected, as are directories and files moved into the directory on which the bit is set. 

[w-setuid]:
   https://en.wikipedia.org/wiki/Setuid
   "Wikipedia — SetUID"

# File Attributes

In Linux, [file attributes][w-chattr-linux] are metadata properties that describe a file's behaviour. They affect how a file is stored and accessed by the file-system. You can view a file's attributes using the [**`lsattr`** command][man7-lsattr1].

The [**`chattr`**][man7-chattr1] command allows you to change a file's attributes using operators such as `+` (set), `-` (unset), and `=` (set only). For example, if you want to set the immutable attribute on a ‹*file*›, you would enter ‘`chattr +i ` ‹*file*›’. This would prevent anyone (not even `root`), from modifying or deleting the file until the immutable attribute s removed by running ‘`chattr -i` ‹*file*›’.

Some common attributes include:

| attr | description |
| :--: | :---------- |
| **`a`** | Append-only. The file can only be opened in append mode for writing. |
| **`c`** | Compressed. The file is automatically compressed on disk by the kernel.|
| **`d`** | No dump. The file will not be included in backup dumps.|
| **`i`** | Immutable. The file cannot be modified, deleted or renamed; no link can be created to this file; only `root` can clear this attribute. |
| **`s`** | Secure deletion. When deleted, all blocks occupied by this file's data are zeroed before being freed. Not supported on EXT4! |

[w-chattr-linux]:
   https://en.wikipedia.org/wiki/Chattr#In_Linux_systems_(chattr_and_lsattr)
   "Wikipedia — chattr # In Linux Systems" 
[man7-lsattr1]:
   https://www.man7.org/linux/man-pages/man1/lsattr.1.html
   "man7/Linux — lsattr(1) — List file attributes on a Linux second extended file
       system" 
[man7-chattr1]:
   https://man7.org/linux/man-pages/man1/chattr.1.html
   "man7/Linux — chattr(1) — Change file attributes on a Linux file system"


The `chattr` command allows you to change a file's attributes using operators such as `+` (set), `-` (unset), and `=` (set only). For example, if you want to set the immutable attribute on a ‹*file*›, you would enter ‘`chattr +i ` ‹*file*›’. This would prevent anyone (not even `root`), from modifying or deleting the file until the immutable attribute s removed by running ‘`chattr -i` ‹*file*›’.

[man7-lsattr1]:
   https://www.man7.org/linux/man-pages/man1/lsattr.1.html
   "man7/Linux — lsattr(1) — List file attributes on a Linux second extended file
       system" 
[man7-chattr1]:
   https://man7.org/linux/man-pages/man1/chattr.1.html
   "man7/Linux — chattr(1) — Change file attributes on a Linux file system"

# Executables

An ‘executable’ is a compiled program or script with the executable bit set. We will simply refer to them as *executables*. A compiler like **`cc`** (your default C compiler) will automatically set the executable bit when it creates an executable. For scripts, you have to set it yourself.

> **NOTE** On Unix-like systems, the extension of files have no bearing on whether they are executable or not. This is relevant on Windows however (not in WSL though, but you can execute a Windows executable, as long as you add the `.exe` extension).

We can set the executable bit of files with one of several options to the **`chmod`** command:

 * `chmod a+x` &nbsp; ← &nbsp; set for all (owner, group & other). 
 * `chmod 755` &nbsp; ← &nbsp; another way to set executable bit for all.
 * `chmod u+x` &nbsp; ← &nbsp; set executable bit only for owner.

If the executable bit is not set, you will get a ‘permission denied’ message if you try to execute the file.

When an executable is run, it becomes a child of the [process][idgh-shs1st-wiki-concepts-proc] that invoked it. If the executable is a script, is it run by a shell program — in this case, well say “it runs in a sub-shell”.

## Executable Scripts

The executable bit is particularly useful to create scripts that can be run like a program … we just have to *also* add a [shebang][w-shebang] line at the very start of a script. We must decide first if our script is POSIX-compliant, or must be interpreted by a specific shell.

 * **`#!/usr/bin/env sh`** &nbsp; ← &nbsp; POSIX-compliant.
 * **`#!/usr/bin/sh`** &nbsp; ← &nbsp; POSIX-compliant (less portable).
 * **`#!/usr/bin/env bash`** &nbsp; ← &nbsp; **bash**-specific script.
 * **`#!/usr/bin/bash`** &nbsp; ← &nbsp; **bash**-specific script (less portable).
 * **`#!/usr/bin/env zsh`** &nbsp; ← &nbsp; **zsh**-specific script.
 * **`#!/usr/bin/zsh`** &nbsp; ← &nbsp; **zsh**-specific script (less portable).

A might be a good idea to create a [symlink][w-symlink] for a script in a directory on your `PATH`, like `$HOME/.local/bin`. It can point to the file in your repository (or project directory) of scripts. For arguments sake, say you have a shell script called `hello.sh` in a `$HOME/work/scripts/` directory, which has an appropriate shebang line. Then you can do the following:

```sh
$ chmod a+x $HOME/work/scripts/hello.sh
$ cd $HOME/.local/bin
$ ln -s $HOME/work/scripts/hello.sh hello
$ cd $HOME ; hello
```

 * We make sure the script is executable.
 * We create a symbolic link called `hello` to `$HOME/work/scripts/hello.sh`.
 * We run the `$HOME/work/scripts/hello.sh` script via the `hello` symbolic link that should be on your `PATH`.

[idgh-shs1st-wiki-concepts-proc]:
   01-Basic-Concepts#processes
   "GitHub — Incus Data / Shell Script First / Processes"
[w-shebang]:
   https://en.wikipedia.org/wiki/Shebang_(Unix)
   "Wikipedia — Shebang (Unix)"
[w-symlink]:
   https://en.wikipedia.org/wiki/Symbolic_link
   "Wikipedia — Symbolic link"

# Finding Executables

If a ‹*command*› on a command-line is not an built-in, keyword, alias or function, the shell will look for an executable program ‘on the `PATH`’.

To find an executable then, the shell will go through all the directories listed in the `PATH` environment variable, and check each for an executable called ‹*command*›. The shell does not look in the current directory. If more than one executable with the same name exist, only the first in the `PATH` will be found. You can view the directories (paths) more conveniently with:

```sh
$ echo "$PATH" | tr ':' '\n' | less
```

Instead of piping the result to `less`, you can pipe it to `vim` or `nvim`, both of which will ‘edit’ standard input, if passed the `-` option:

```sh
$ echo "$PATH" | tr ':' '\n' | vim -
```

Or, do not pipe it to `less` or `vim` at all… just view the result in your terminal.

This is very convenient if you have a `$HOME/.local/bin` directory that is first in your `PATH`. It is firstly useful for your own programs and scripts. They will be found first. You can also have an executable program or executable script, with the same name as some other ‘real’ executable. Your program or script can the set variables and pass options to the ‘reaĺ’ executable using its full path.

> **SIDENOTE**: For efficiency, shells will generally *cache* the executable's full path using a *hash* table. Next time, it will first look in the cache, which is faster than going through each directory in the `PATH` every time.

This is the same process the **`which`** command uses to show the path to the found executable.  With the `-a` option, it will show all executables with the same name, on all directories in the `PATH`.

If a ‹*command*› contains an absolute or relative path component, it is automatically assumed to be an executable. The shell will not look in `PATH`, but simply execute it, assuming the executable bit is set. 

