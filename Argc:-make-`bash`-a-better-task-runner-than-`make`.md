[Argc](https://github.com/sigoden/argc) is sh/bash parameters parsing tool.

Argc extracts cli's options and subcommands information from the script comments, parses the cli parameters into shell variables if there are no errors, otherwise it outputs help text or error prompts.

## task is just fn

```sh
# @cmd Build project
build() {
  echo Build...
}

# @cmd
test() {
  echo Test...
}

# @cmd
lint() {
  echo Lint...
}

helper() {
  echo Not a task
}

eval "$(argc $0 "$@")"
```

```
$ ./demo.sh -h
demo 

USAGE:
    demo <SUBCOMMAND>

OPTIONS:
    -h, --help    Print help information

SUBCOMMANDS:
    build    Build project
    help     Print this message or the help of the given subcommand(s)
    lint
    test

$ ./demo.sh build
Build...
```

## use positional variables

```sh
# @cmd
build() {
  echo $1 $2
  echo $@
}
```

```
$ ./demo.sh build foo bar
foo bar
foo bar
```

## use argc generated variables

```sh
# @cmd     A simpel task
# @flag    -f --flag      A flag
# @option  --opt          A option
# @arg     arg            A positional argument
cmd() {
  echo "flag: $argc_flag"
  echo "opt:  $argc_opt"
  echo "arg:  $argc_arg"
}
```

```
$ ./demo.sh cmd -h
demo-cmd 
A simpel task

USAGE:
    demo cmd [OPTIONS] [ARG]

ARGS:
    <ARG>    A positional argument

OPTIONS:
    -f, --flag         A flag
    -h, --help         Print help information
        --opt <OPT>    A option

$ ./demo.sh cmd -f --opt foo README.md
flag: 1
opt:  foo
arg:  README.md
```

## task alias

```sh
# @cmd
# @alias t,tst
test() {
  echo test
}
```
```
$ ./demo.sh t
$ ./demo.sh tst
```

## semantic group

Tasks can be grouped using symbols, common forms are `foo:bar` `foo.bar` `foo@bar`.

```sh
# @cmd
test() { :; }
# @cmd
test:unit() { :; }
# @cmd
test:bin() { :; }
```

## task dependencies

```sh
# @cmd
foo() {
  echo foo
}

# @cmd
bar() { foo;
  echo bar
baz; }

# @cmd
baz() { 
  echo baz
}
```
```
$ ./demo.sh bar
foo
bar
baz
```

## default task

If the task name is not specified when calling, the `main` function is executed by default.

```sh
# @cmd
foo() {
  echo foo
}
# @cmd
bar() {
  echo baz
}
main() {
  foo
  bar
}
```

```
$ ./demo.sh
foo
bar
```