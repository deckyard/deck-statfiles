<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# The dataset

A `Dataset` holds its cells by column: entry `i` of `numbers`, `texts` and
`missing` belongs to `variables[i]`. A numeric variable's values are
`float`, whatever the file stored (Stata's `byte` to `double`, SAS's
shortened numbers). A string variable's values keep their trailing blanks
in Stata, where blanks are data, and lose them in SPSS and SAS, whose
fixed-width fields are padded with blanks. Variables keep their label,
display format, value labels and, in SPSS, the declared missing values;
`width` is the bytes a value takes in the file (a number's stored size,
0 in a `.por`).

```jennifer
def ages as list of float init statfiles.present($ds, "age");
io.printf("mean age %.1f of %d\n", stats.mean($ages), len($ages));
io.printf("%s\n", statfiles.labelOf($ds, "sex", 0));   # "female"
fs.writeString("survey.csv", statfiles.toCsv($ds, true));
```

`column` gives every value of a variable, one per row, for `stats` and
`linalg`; it refuses a variable with a missing cell, so the values never
shift against the rows. `present` leaves the missing cells out.

## Missing values

Jennifer has no NaN, so a missing cell has a missing code instead:

| Code | Meaning |
|---|---|
| `""` | present |
| `.` | system missing: Stata's and SAS's `.`, SPSS's SYSMIS |
| `.a` to `.z` | Stata's extended codes, SAS's `.A` to `.Z` |
| `._` | SAS's `._` |
| `user` | a value SPSS declares missing; the value is kept |

`missingCode` and `isMissing` read it per cell. `number` returns a `user`
value and refuses the others; `toCsv` writes a missing number as an empty
field.

## Encodings

Text is decoded with the character set the file declares, else the
format's default (Windows-1252 for Stata before 118, for SAS XPORT and
for a `.sas7bdat` that declares none).
`Options.encoding` overrides both:

```jennifer
def opts as statfiles.Options init statfiles.options();
$opts.encoding = "iso-8859-2";
def ds as statfiles.Dataset init statfiles.readWith(fs.readBytes("old.dta"), $opts);
```
