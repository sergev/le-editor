# Syntax highlighting in LE

LE colors text using rules from a plain text file named `syntax`.
You can change the rules, or add your own language, with no programming.
You only need to know the basics of regular expressions.

## Quick start

Say you use a language called Mini, with files named `*.mini`.

1. Create the file `~/.le/syntax`:

   ```
   h20

   /*.mini
   c3=#.*$
   c3="[^"\n]*"
   c1=\b(if|then|else|end)\b

   I=/usr/local/share/le/syntax
   ```

   If you already have this file, just add the `/*.mini` section near its top.

2. Check the last line. It must be the full path of the `syntax` file
   installed with LE. It keeps all the standard languages working.

3. Open any `.mini` file in LE. Comments and strings get one color,
   keywords another.

The rest of this document explains each part.

## Where LE looks for rules

LE uses the first file it finds:

1. `.le.syntax` in the current directory
2. `~/.le/syntax`
3. `DATADIR/syntax`, the standard rules

`DATADIR` is usually `/usr/local/share/le`. Packaged versions may use
another place, such as `/usr/share/le`.

Files are **not** merged. Your own file replaces the standard one, unless
it includes it with `I=`, as shown above.

In the LE source tree, the standard file is `misc/syntax`.

## What is in the file

The first character of a line says what the line does.
Do not put spaces before it.

| Line starts with | Meaning |
|------------------|---------|
| `#` | Comment, ignored |
| `/` | Start of a section: which files the next rules are for |
| `c` | Color rule |
| `i` | Include a file with more rules |
| `I` | Same as `i`, but works outside of sections too |
| `s` | Color a part of the text using rules of another language |
| `h` | How far to look above and below the screen |

A section lasts until the next `/` line.

## Sections: choosing files

```
/*.sh|*.bash|/^#!.*/(ba)?sh
```

After the first `/` comes a list, separated by `|`:

- **File name patterns**, such as `*.sh` or `[Mm]akefile`. They are compared
  with the file name without its directory. Upper and lower case differ.
- **A text pattern**, starting with one more `/`. This is a regular expression
  to find in the first 1024 bytes of the file. It must be last: it takes the
  rest of the line, including any `|`.

One match is enough. To check only the text, begin the line with `//`:

```
//^Source:
```

A common trick is to let a file name its own language in a comment, like
`-*- mini -*-`:

```
/*.mini|/-\*- *mini *-\*-
```

**Only the first matching section is used.** To override a standard language,
put your section above it.

`\t` and `\n` do not work in `/` lines. Use `[[:space:]]` for a space or tab.

## Color rules

```
c3=#.*$
```

This means: use color 3 for everything from `#` to the end of the line.
The full form is:

```
c[i]COLOR[,MASK]=PATTERN
```

### COLOR

A number from 1 to 6. By custom:

| Color | Used for |
|-------|----------|
| 1 | Keywords |
| 2 | Operators, brackets, other punctuation |
| 3 | Comments and strings |
| 4 | Preprocessor lines, such as `#include` |
| 5, 6 | Anything else |

The number is not a fixed color. The real colors are set in the menu
*Options > Colors*.

### i

Add `i` to ignore case. This matches `begin`, `BEGIN` and `Begin`:

```
ci1=\bbegin\b
```

### MASK

Without a mask, the whole match is colored. With a mask, only the chosen
groups, the parts in `( )`, are colored:

```
c1,1=^(\w+):
```

In `name: value` this colors `name`, but not the colon.

| Mask | Colors |
|------|--------|
| `1` | group 1 |
| `2` | group 2 |
| `4` | group 3 |
| `8` | group 4 |

Add the numbers to color several groups: `5` is groups 1 and 3.
Do not use mask `0`: it colors nothing.

### Long patterns

End a line with `\` to continue it. Spaces and tabs at the start of the next
line are ignored:

```
c1=\b(if|then|else\
     |while|do|end)\b
```

For this reason a pattern cannot end with a backslash. If you need one there,
put it in parentheses: `(\\\\)`.

## Which rule wins

Rules can match the same text. LE decides like this:

1. The match that **starts first** wins.
2. If two start at the same place, the rule **written first** wins.
3. A match that overlaps a winner is dropped.

With these two rules:

```
c3=#.*$
c3="[^"\n]*"
```

- `"a # b"` is a string. The quote comes before the `#`.
- `# say "hi"` is a comment. The `#` comes before the quote.

So strings and comments do not confuse each other, and keywords inside them
are not colored.

## Pattern cheat sheet

| Write | Matches |
|-------|---------|
| `.` | Any character except end of line |
| `[abc]`, `[a-z]` | One character from the set |
| `[^abc]` | One character not in the set, **even end of line** |
| `x*`, `x+`, `x?` | Zero or more, one or more, zero or one |
| `x*?`, `x+?` | The same, but as short as possible |
| `x\{2,5\}` | From 2 to 5 times. The backslashes are required |
| `(...)` | Group, counted for the mask |
| `(?:...)` | Group, not counted |
| `^`, `$` | Start and end of a line |
| `\b` | Edge of a word |
| `\w`, `\W` | Letter, digit or `_`; anything else |
| `[[:alpha:]]`, `[[:digit:]]`, `[[:alnum:]]`, `[[:space:]]` | Letter; digit; letter or digit; space |
| `\n`, `\t` | End of line, tab |

Things to watch for:

- **`\d` and `\s` do not work.** They match the letters `d` and `s`.
  Use `[0-9]` and `[[:space:]]`.
- `|` means "or": `(cat|dog)` matches `cat` or `dog`.
- Put `\` before `. * + ? ( ) [ ] | ^ $` to match the character itself.
  `{` and `}` need no backslash.
- To match a backslash, write `\\\\`. Inside `[ ]`, write `\\`.
- To match across lines, use `(?:.|\n)*?`. For example, a `/* ... */` comment:

  ```
  c3=/\*(?:.|\n)*?\*/
  ```

## Including other files

```
i=c-literal
```

This inserts the rules from the file `c-literal`. LE looks for it in
`~/.le/syntax.d/`, then in `DATADIR/syntax.d/`. The name may also be a full
path. It cannot have spaces, and `~` does not work in it.

Useful ready-made files:

| File | Colors |
|------|--------|
| `c-comment` | `/* ... */` |
| `c++-comment` | `/* ... */` and `// ...` |
| `c-literal` | `"..."` and `'...'` |
| `cpp` | `#include`, `#define` and so on |

An included file has only rules, with no `/` line.

`i=` works only inside a matching section. `I=` always works. Use it to add
a whole `syntax` file with its own sections, as in the quick start.

## One language inside another

An `s` rule finds a piece of text, and colors it with the rules from another
file:

```
si(javascript)1=<script>((?:.|\n)*?)</script>
```

Here the text between the tags is colored as JavaScript. The parts are the
same as in a color rule: optional `i`, file name in `( )`, optional mask, `=`,
pattern. There is no comma before the mask.

Each file is loaded only once. If you name the same file in a second `i` or
`s` rule, that rule gets nothing from it.

## Limits

```
h20
```

LE does not scan the whole file, only the screen plus about 20 lines above and
below it. If a comment is longer than that, its color may be wrong while its
start is off the screen. A larger number helps, but is slower.

Put `h` at the top of the file, before all sections.

The number also limits size. With `h20`, if the scanned text is over 20
kilobytes (20 x 1024 bytes), nothing is colored. This happens in files with
very long lines.

If coloring takes more than about 0.2 seconds, LE stops early, and some text
stays plain.

## Step by step: a complete language

Here is a sample Mini program. Save it as `test.mini`:

```
# Greet somebody
func greet(name)
    print "Hello, \"friend\" # not a comment"
    if name = "Bob" then
        return 42
    end
end
```

Now build the section, one rule at a time.

**1. Choose the files.**

```
/*.mini|/-\*- *mini *-\*-
```

**2. Comments:** from `#` to the end of the line.

```
c3=#.*$
```

**3. Strings.** Between the quotes, allow either a normal character, or
a backslash with any character after it. This way `\"` does not end the string.

```
c3="([^"\\\n]|\\\\.)*"
```

**4. Keywords.** `\b` on both sides makes sure that `end` is not colored inside
`friend` or `ending`.

```
c1=\b(func|end|if|then|else|while|do|return|print)\b
```

**5. Numbers,** such as `42` or `3.14`.

```
c5=\b[0-9]+(\.[0-9]+)?\b
```

**6. Operators.** In `[ ]`, put `-` first, so it does not mean a range.

```
c2=[-+*/=<>(),]
```

The whole section:

```
# Mini language
/*.mini|/-\*- *mini *-\*-
c3=#.*$
c3="([^"\\\n]|\\\\.)*"
c1=\b(func|end|if|then|else|while|do|return|print)\b
c5=\b[0-9]+(\.[0-9]+)?\b
c2=[-+*/=<>(),]
```

Put it in `~/.le/syntax` in place of the quick start section, and open
`test.mini`.

For more ideas, look at the files in `misc/syntax.d/`. Short ones, like
`golang` and `python`, are a good start.

## If something is wrong

Rules are read when a file is opened. After changing them, open the file again.

To see which section is used, choose *File > Info* and look at
"Syntax selector".

| Problem | Likely reason |
|---------|---------------|
| No colors in any file | "Syntax highlight" is off in *Options > Editor*, or no `syntax` file was found |
| Only your language has colors | The `I=` line is missing, or its path is wrong |
| No selector in *File > Info* | The `/` line does not match the file |
| Wrong selector | An earlier section matches too. Move yours up |
| Error message when opening a file | A pattern has a mistake. LE skips that rule and all rules after it |
| One rule does nothing | A space before the rule, mask `0`, `\d` or `\s`, or another rule wins |
| Color runs too far | Use `*?` instead of `*`, or add `\n` inside `[^...]` |
| Colors change while scrolling | A long comment or string. Increase `h` |

## Adding a language to LE itself

1. Put the rules, without the `/` line, in a new file `misc/syntax.d/mini`.
2. Add a section to `misc/syntax`:

   ```
   /*.mini|/-\*- *mini *-\*-
   i=mini
   ```

3. Add `syntax.d/mini` to the lists in both `misc/CMakeLists.txt` and
   `misc/Makefile.am`. Otherwise it will not be installed.
