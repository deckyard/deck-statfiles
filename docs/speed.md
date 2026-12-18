<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Speed

The readers are pure Jennifer, so a large file takes a while. Reading is
linear in the number of cells for every format; what differs is the cost per
cell. From fastest to slowest for the same table:

- Stata `.dta`: numeric columns are read in bulk; most of the time goes to
  string columns.
- uncompressed `.sav`, then compressed `.sav` and `.zsav`, which are first
  rebuilt in the uncompressed layout.
- XPORT and uncompressed `.sas7bdat` (numbers of 3 to 8 bytes alike).
- compressed `.sas7bdat`, several times slower than uncompressed: rows are
  unpacked one command at a time, RDC slowest.
- `.por`, the slowest: base-30 numbers are decoded one digit at a time.

When you control the export, prefer `.dta` or an uncompressed `.sav` for large
tables. Memory is linear in the number of cells whatever the format;
`Options.maxCells` bounds it.

## Not covered

Writing any format; SPSS multiple-response sets, attributes and
documents; Stata notes and characteristics; SAS views, indexes and
encrypted data sets, and catalog labels of ranges (see
[SAS data sets and format catalogs](sas7bdat.md)).
