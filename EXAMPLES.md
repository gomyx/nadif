# nadif examples

Worked examples for nadif: each one shows a small input with a yanked fix problem and the exact report it produces.

## Example 1

```
$ nadif sample1.txt
nadif: version 1: ok (yanked fix)
```

Exit status: 0.

## Example 2

```
$ nadif sample2.txt
nadif: version 2: ok (yanked fix)
```

Exit status: 0.

## Example 3

```
$ nadif sample3.txt
nadif: version 3: warn (yanked fix)
```

Exit status: 1.

