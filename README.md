# dg
> (d)ocumentation (g)enerator generates docs from markdown

![dg screenshot](https://raw.githubusercontent.com/whzmsa/dg/5c4345ebaa5dc657ab9bca79cc2ec44b744343d2/.whz/screenshot.webp)

# Build

Requires libcmark, its development headers, and static libraries for libcmark and libc.

I'm new to C so I mostly have no clue what I'm doing. Maybe this is not the best dev run command.

Linux
```bash
gcc -Wall -Wextra -g -static dg.c -o dg -lcmark
```

macOS using brew:
```bash
gcc -Wall -Wextra -g -I"$(brew --prefix cmark)/include" -L"$(brew --prefix cmark)/lib" dg.c -o dg -lcmark
```

# Usage

```text
./dg [INPUT_DIR [OUTPUT_DIR [CSS_FILE]]]
```

Defaults to the current directory and `output`. CSS is optional.

```bash
./dg input output marx.min.css
./dg --help
```

Use the same input and output directory to generate HTML alongside the Markdown files:

```bash
./dg docs docs marx.min.css
```

# LICENSE
[MIT](LICENSE)
