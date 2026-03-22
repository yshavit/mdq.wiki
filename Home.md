> [!Tip]
> This page is a quick cheat-sheet for mdq's syntax. 
> 
> Check out the [tutorial](./Tutorial) or [full user manual](./Full-User-Manual) for more detail.

## Piping

```text
'# within some header | - look for lists | [with links]()'
                     ^^^                ^^^
```

Make sure to quote the selector string, so that your shell doesn't interpret the pipes and other special characters. I recommend using `'` unless you have apostrophes you need to match against.

## Selectors
```text
# section title
#{2} "exactly h2 sections"
#{2,} "h2 - h6 sections"
#{,2} "h1 - h2 sections"
#{2,4} "h2 - h4 sections"
```

```text
[link text](url)
![img alt](url)
```

```text
- unordered list item
1. ordered list item
```

```text
- [ ] uncompleted task
- [x] completed task
- [?] any task
```

```text
> block quotes
```

~~~text
``` code-block
```language code-block
~~~

```text
</> html
```

```text
P: paragraph text
```

```text
:-: table headers :-: table rows
```

## String matching

An empty string matcher matches all elements; you can also use `*` to make that explicit

```text
unquoted text when unambiguous (must start with a letter)
matches any substring; prefix and trailing whitespace is trimmed
cAsE iNsEnSiTiVe
```

```text
^☚can anchor to the start of a string...
or to the end... ☛$
^☚ or to both, for full string matching ☛$
```

```text
"quoted text with \" escapes, including \u{2603} unicode"
^"☚ also supports anchors ☛"$
'matches any substring; prefix and trailing whitespace is NOT trimmed'
"Case Sensitive"
```

```text
/reg(ex|ular expressions)/
/^ *\(also match substring, unless anchored\)$/
```

### String escapes

Mostly the usual, but two of note:

```text
\u{2603} ⮕ ☃
\`       ⮕ '
```

* unicode code points are `\u{...}`, with 1 - 6 hex digits
* you can get a single quote (`'`) by escaping a _backtick_. Note that this nonstandard: an escaped _backtick_ translates to a straight single-quote. See [the full manual][backticks] for the rationale.

[backticks]: https://github.com/yshavit/mdq/wiki/Full-User-Manual#quoted-strings

## Output

- `-o md` (default)
- `-o json`
- `-o text`
- `-o plain`