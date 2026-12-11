## Optional checks

ShellCheck supports additional checks that are not enabled by default. These are generally subjective or stylistic.

### Enabling an optional check

Checks can be enabled in three ways.

First, you can use an `enable` [[directive]] inside of a file:

```sh
#!/bin/sh

# shellcheck enable=require-variable-braces
echo "$RANDOM"  # Will emit a suggestion to use `${RANDOM}`
```

Second, you can use an `enable` [[directive]] inside a `.shellcheckrc` configuration file in the project root (or in your home directory):

```
enable=require-variable-braces # SC2250
```

Third, you can enable them on the command-line with `-o`:

```console
$ shellcheck -o require-variable-braces myscript
```

### Enabling all checks

It is a good idea to enable all warnings with `-Wall` in C, but this is not the case in ShellCheck. Optional checks are more subjective rather than more comprehensive, and may conflict with each other.

However, if you for debugging or evaluation purposes want to see what's available, you can enable them with `-o all` or `enable=all` as above.

### Available checks

To see which optional checks are available in your version of ShellCheck, use the `--list` flag.

Optional checks as of version 0.12.0:

```console
$ shellcheck --list
name:    add-default-case
id:      SC2249
wiki:    https://www.shellcheck.net/wiki/SC2249
desc:    Suggest adding a default case in `case` statements
example: case $? in 0) echo 'Success';; esac
fix:     case $? in 0) echo 'Success';; *) echo 'Fail' ;; esac

name:    avoid-negated-conditions
id:      SC2335
wiki:    https://www.shellcheck.net/wiki/SC2335
desc:    Suggest removing unnecessary comparison negations
example: [ ! "$var" -eq 1 ]
fix:     [ "$var" -ne 1 ]

name:    avoid-nullary-conditions
id:      SC2243, SC2244
wiki:    https://www.shellcheck.net/wiki/SC2243, https://www.shellcheck.net/wiki/SC2244
desc:    Suggest explicitly using -n in `[ $var ]`
example: [ "$var" ] && [ "$(cmd)" ]
fix:     [ -n "$var" ] && [ -n "$(cmd)" ]

name:    check-extra-masked-returns
id:      SC2312
wiki:    https://www.shellcheck.net/wiki/SC2312
desc:    Check for additional cases where exit codes are masked
example: rm -r "$(get_chroot_dir)/home"
fix:     set -e; dir="$(get_chroot_dir)"; rm -r "$dir/home"

name:    check-set-e-suppressed
id:      SC2310, SC2311
wiki:    https://www.shellcheck.net/wiki/SC2310, https://www.shellcheck.net/wiki/SC2311
desc:    Notify when set -e is suppressed during function invocation
example: set -e; func() { cp *.txt ~/backup; rm *.txt; }; func && echo ok; x=$(func)
fix:     set -e; func() { cp *.txt ~/backup; rm *.txt; }; func; echo ok; x=$(set -e; func)

name:    check-unassigned-uppercase
id:      SC2154
wiki:    https://www.shellcheck.net/wiki/SC2154
desc:    Warn when uppercase variables are unassigned
example: echo $VAR
fix:     VAR=hello; echo $VAR

name:    deprecate-which
id:      SC2230
wiki:    https://www.shellcheck.net/wiki/SC2230
desc:    Suggest 'command -v' instead of 'which'
example: which javac
fix:     command -v javac

name:    quote-safe-variables
id:      SC2248
wiki:    https://www.shellcheck.net/wiki/SC2248
desc:    Suggest quoting variables without metacharacters
example: var=hello; echo $var
fix:     var=hello; echo "$var"

name:    require-double-brackets
id:      SC2292
wiki:    https://www.shellcheck.net/wiki/SC2292
desc:    Require [[ and warn about [ in Bash/Ksh
example: [ -e /etc/issue ]
fix:     [[ -e /etc/issue ]]

name:    require-double-equals
id:      SC2338
wiki:    https://www.shellcheck.net/wiki/SC2338
desc:    Require == and warn about = in Bash tests
example: [[ "$x" = "$y" ]]
fix:     [[ "$x" == "$y" ]]

name:    require-variable-braces
id:      SC2250
wiki:    https://www.shellcheck.net/wiki/SC2250
desc:    Suggest putting braces around all variable references
example: var=hello; echo $var
fix:     var=hello; echo ${var}

name:    useless-use-of-cat
id:      SC2002
wiki:    https://www.shellcheck.net/wiki/SC2002
desc:    Check for Useless Use Of Cat (UUOC)
example: cat foo | grep bar
fix:     grep bar foo
```
