# Agent Instructions

This repository (`me-lib`) is a private, searchable Markdown library of the Marx & Engels Collected Works (MECW, 50 volumes) and the Marx-Engels-Gesamtausgabe (MEGA).

Read this file before you answer any question in this repository.

## Repository Layout

```text
library/MECW/         All 50 volumes of Marx & Engels Collected Works (English)
library/MEGA/         Marx-Engels-Gesamtausgabe texts from the MEGA archive
indexes/catalog.md    List of every volume and file with sizes and paths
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
