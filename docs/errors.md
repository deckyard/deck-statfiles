# Errors and limits

A malformed or truncated file, an unknown format or a bad argument throws
`Error{kind: "statfiles"}`; nothing is patched up silently. A file over a
cap is kind `"limit"`: `Options.maxCells` (2 million cells by default)
bounds every reader before it allocates, and the value labels its variables
hold (each variable has its own copy of the set it names: 1,000 variables
sharing 100 labels count 100,000), and `Options.maxBytes` (256 MiB)
the size compressed SPSS cases and compressed `.sas7bdat` rows unpack to (a
few bytes of bytecode can stand for kilobytes of blank long strings) and the
size of a `.sas7bcat`. The rows of an uncompressed `.sas7bdat` and the padded
lines of a `.por` count against `maxBytes` only when they take more bytes than
the file itself.

A read dataset takes about 0.2 KB of memory per cell (the interpreter's
values, whatever the format), so a file of 2 million cells, the `maxCells`
default, needs about 0.5 GB. Set `maxCells` to what the machine can hold.

```jennifer
try {
    def ds as statfiles.Dataset init statfiles.read($data);
} catch (e) {
    io.printf("%s: %s\n", $e.kind, $e.message);
}
```
