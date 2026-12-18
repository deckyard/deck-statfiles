<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# @deckyard/statfiles

Readers for the data files of the big statistics packages, so a Jennifer
program can take study and survey data as it arrives: Stata™ `.dta`
(formats 104 to 119), SPSS™ `.sav`, `.zsav` and portable `.por`, SAS™
XPORT `.xpt` (versions 5 and 8, the FDA submission format), and SAS data
sets `.sas7bdat` with the value labels of `.sas7bcat` catalogs. Read-only:
nothing is written. Pure Jennifer, no capability needed.

## Conventions

Snippets assume this import:

```jennifer
import "@deckyard/statfiles/" as statfiles;
```

## Reading a file

A reader takes the file's bytes; `read` recognises the format from its
first bytes.

```jennifer
def ds as statfiles.Dataset init statfiles.read(fs.readBytes("survey.sav"));
io.printf("%s, %d rows\n", $ds.format, $ds.rowCount);
for (def v in $ds.variables) {
    io.printf("%s|pad=10 %s|pad=8 %s\n", $v.name, $v.type, $v.label);
}
```

`detect` names the format without reading it. `readDta`, `readSav`,
`readPor`, `readXpt` and `readSas7bdat` read one format and refuse the
others; an XPORT file with several datasets is read with
`readXptMembers`, a SAS format catalog with `readSas7bcat`.

## Guides

| Page | What it covers |
|---|---|
| [The dataset](dataset.md) | columns and cells, missing values, text encodings |
| [Stata .dta](stata.md) | Stata datasets |
| [SPSS .sav, .zsav and .por](spss.md) | SPSS system and portable files |
| [SAS XPORT .xpt](sas.md) | SAS transport files |
| [SAS .sas7bdat and .sas7bcat](sas7bdat.md) | SAS datasets and format catalogs |
| [Errors and limits](errors.md) | what a malformed file throws, and the caps |
| [Speed](speed.md) | how long large files take, and what is not covered |

## Trademarks

SAS™ is a trademark of SAS Institute Inc. SPSS™ and IBM™ are trademarks of
International Business Machines Corporation. Stata™ is a trademark of
StataCorp LLC. Other product and company names may be trademarks of their
respective owners. They are used only to identify the products this deck
works with. This deck is an independent project, not affiliated with,
sponsored or endorsed by SAS Institute Inc., International Business Machines
Corporation or StataCorp LLC.
