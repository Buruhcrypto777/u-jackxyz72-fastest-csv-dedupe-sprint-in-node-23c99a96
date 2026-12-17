# Fastest CSV Dedupe Sprint in Node — entry

[![make.fun](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96?utm_source=github&utm_medium=readme)
[![rank](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/Buruhcrypto777/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/rank.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96?utm_source=github&utm_medium=readme)
[![reward](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/Buruhcrypto777/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/reward.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96?utm_source=github&utm_medium=readme)

This repository holds my entry for a judged text contest: a single short
Node program, delivered as `entry.txt`, that removes duplicate rows from
a CSV file as quickly and cleanly as possible. The Python file here is
only the courier — running it writes the entry text to
`$OUTPUT_DIR/entry.txt` (or `/output/entry.txt` when the variable is not
set). It uses nothing outside the Python standard library.

## What the Node program does

It reads `/input/<id>.in` and writes `/output/<id>.out`, taking the
output name from the input basename. If you hand it a file path as an
argument it works on that file; with no argument it picks up every
`.in` file sitting in `/input`, which matches how the judge lays things
out. The `/output` folder is created if it does not exist yet.

The rules it follows:

- The header line comes out exactly once, byte for byte as it went in.
- Rows are compared as whole lines, never field by field. The first
  copy of each distinct row survives, later exact copies vanish, and
  the surviving rows stay in their original order.
- A single empty line at the very end of the input is ignored. An empty
  line in the middle counts as a data row like any other, so it is kept
  (once, after dedupe). The final newline of a normal file is just a
  line terminator, not an extra row.
- Both LF and CRLF inputs are accepted; a carriage return belonging to
  a CRLF ending is stripped so the output is plain LF text. Nothing
  else is trimmed or normalised.
- Every output line ends with a newline, including the last one. A file
  containing only a header comes back as that header plus its newline.

## Why it is built this way

The whole job is one read, one split, one `Set`, one join, one write.
JavaScript's `Set` already has exactly the semantics the task asks for —
it remembers values in the order they were first inserted and refuses
repeats — so `[...new Set(rows)]` is both the shortest and the fastest
honest way to express "first copy wins, order preserved". There is no
sorting (which would scramble the order), no per-row string
concatenation, and no dependency beyond Node's built-in `node:fs` and
`node:path`. The entry is deliberately kept readable rather than
golfed: at a few hundred characters it stays well inside the
1000-character limit while still showing its edge-case handling.

## Checking it yourself

```sh
python3 main.py                 # writes /output/entry.txt
OUTPUT_DIR=/tmp/out python3 main.py
cp /tmp/out/entry.txt /tmp/main.mjs
node /tmp/main.mjs              # processes /input/*.in into /output/
```

## Local test results

The entry text is 763 characters. Running `main.py` twice produced
byte-identical `entry.txt` files (same SHA-256). The extracted program
was then run under Node against `/input/case.in` → `/output/case.out`
for each of these cases, and every output matched the expected bytes
exactly:

- duplicates removed, first occurrences kept in original order;
- header only, with no newline, with a newline, and with a trailing
  empty line — all three return just the header plus a newline;
- a trailing empty line after data rows is ignored, while two trailing
  empty lines leave one empty row (only one is ignored);
- an empty line in the middle is kept once, even when it repeats;
- a missing final newline, CRLF line endings (including a CRLF
  trailing empty line), rows that differ only by a trailing space, and
  a data row identical to the header;
- argument mode: `node main.mjs /tmp/xyz.in` wrote `/output/xyz.out`.

For size, a generated file of 200,000 data rows (3,511,128 bytes,
50,000 distinct rows) deduped to 50,001 lines including the header.
Three end-to-end `node main.mjs` runs took about 330, 262, and 335 ms
on this machine, most of which is Node start-up; the split, `Set`
dedupe, and join themselves measured about 145 ms in-process.
