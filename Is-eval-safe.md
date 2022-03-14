# Is eval safe

## Why use eval?

Create a demo.sh
```sh
# @option --opt1 

eval "$(argc $0 "$@")"

echo "opt1: $argc_opt1"
```

Run it
```
argc -e demo.sh --opt1 foo
```

The output is
```
argc_opt1=a
```

We need eval to load generated variables.

## Is eval safe?

Eval is used for loading generated variables. So the question change to: Are the variables generated from argc safe?

Argc escapes any strings that might cause problems.

```sh
$ argc -e demo.sh --opt1 '`pwd`'
argc_opt1=\`pwd\`

$ argc -e demo.sh --opt1 '$HOME'
argc_opt1=\$HOME
```
If your found any inputs broken, file a [issue](https://github.com/sigoden/argc/issues/new) it.
