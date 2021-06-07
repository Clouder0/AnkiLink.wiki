# Config

## Command-Line Params

### `filename`

The file to import.

```bash
./AnkiLink filename
```

### `-d --deckname name`

The deck to export to.  
This param can be omitted, and is set default to `Export`

```bash
./AnkiLink temp.md --deckname Export
```

### `-v --version`

Check the version of AnkiLink.

### `-o --output [filename]`

If you want to export your notes to an apkg file, you can use `-o filename` param.

For example, generate an apkg file from `test2.md`:  

```bash
./AnkiLink test2.md -o test.apkg
```

And if filename is left blank, AnkiLink will try to infer your filename from the H1 title.

```markdown
# Title

text.
```

```bash
./AnkiLink test.md -o
```

Will export to: `Title.apkg`.
