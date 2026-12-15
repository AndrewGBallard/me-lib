# Agent Instructions

This repository (`me-lib`) is a private, searchable Markdown library of 121 texts by Karl Marx and Friedrich Engels across MECW, critical historical editions, and standalone works.

Read this file before you answer any question in this repository.

## Repository Layout

```text
library/MECW/                All 50 volumes of Marx & Engels Collected Works (English)
library/Critical-Editions/   Critical historical editions (64 volumes, mostly German)
library/Standalone-Works/    Standalone manuscripts and monographs (7 texts)
indexes/catalog.md           List of every volume and file with authors, sizes, and paths
```

## How to Find Information

1. Read `indexes/catalog.md` first to find the exact volume or file path.
2. Search full text with `grep -ril "<phrase>" library/` or targeted volume grep.
3. Read only matching line ranges. Do not load entire volumes into context.

## Rules for Answers

1. Cite every claim with the volume name, file path, and nearest `<!-- p. N -->` marker when present.
2. Quote exactly. If you paraphrase, state that the text is a paraphrase.
3. Distinguish MECW (English translation) from MEGA (critical historical edition, largely German).
4. If the repository does not contain an answer, say so.
5. Write in plain English with short sentences. Put the answer in the first sentence.
