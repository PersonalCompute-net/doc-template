---
title: 'Document template'
subtitle: 'Basics & glossary'
lang: en-US
titlepage: true
titlepage-background: './background1.pdf'
titlepage-rule-height: 0
titlepage-text-color: '000000'
colorlinks: true
footnotes-pretty: true
footnotes-disable-backlinks: true
pandoc-latex-environment:
  noteblock: [note]
  tipblock: [tip]
  warningblock: [warning]
  cautionblock: [caution]
  importantblock: [important]
---

# Contents

Hello world! You can just jump to the [Building it] section.

::: note
**PersonalCompute.net editing note:**

Don't forget the setup steps.
:::

$$ H(X) = E(I(X)) = \sum_i p_i \log_2 \left( \frac{1}{p_i} \right) \tag{1} $$

## Setup

* LaTeX environment[^ltx]
* Pandoc - <https://pandoc.org/>
* Eisvogel Template - <https://github.com/Wandmalfarbe/pandoc-latex-template/>
* Pandoc Latex Environment - <https://github.com/chdemko/pandoc-latex-environment/>


[^ltx]: For ubuntu & debian distros, install `texlive-full`.

## Building it

We'll have to include (+pandoc-gls) filters, so this is sufficient:

```bash
pandoc -s -f markdown \
   --template eisvogel \
   -o main.pdf main.md \
   --defaults defaults.yaml \
   --lua-filter pandoc-gls.lua \
   --filter pandoc-latex-environment
```

If you're using `grid_tables`, use it like this:

```bash
pandoc -s -f markdown+grid_tables \
   --template eisvogel \
   -o main.pdf main.md \
   --defaults defaults.yaml \
   --lua-filter pandoc-gls.lua \
   --filter pandoc-latex-environment
```
