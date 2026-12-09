# The Great Encyclical Letters of Pope Leo XIII (Benziger, 1903): a corrected text from five scans

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762099.svg)](https://doi.org/10.5281/zenodo.24762099)

All thirty letters of *The Great Encyclical Letters of Pope Leo XIII*, the standard English collection of his teaching, from *Inscrutabili* (1878) to the review of his pontificate (1902): among them *Rerum Novarum* on the condition of the working classes, *Aeterni Patris*, *Libertas*, *Immortale Dei*, *Providentissimus Deus*, *Satis Cognitum*, *Apostolicae Curae* and *Divinum Illud Munus*.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com), where it can be read a letter at a time.
About 190,000 words, in 30 letters.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads and page
numbers, breaks words across lines, and is not divided into the book's own letters. You can read the scans, but
you cannot easily search, quote, reuse or study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. It can be:

- read on a phone or with a screen reader, which cannot read a scanned page;
- searched, quoted and copied without retyping;
- studied with text-analysis tools, or compared with the Latin and with later translations;
- used as a starting point for proofreading, for example on [Wikisource](https://en.wikisource.org);
- built into other projects, as it is on [Way of Saints](https://wayofsaints.com).

The edition, the scans and every step of the method are recorded below, so the text can be checked against the
page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** Wikisource is transcribing the same book ([Index:The Great Encyclical Letters of Pope Leo XIII.djvu](https://en.wikisource.org/wiki/Index:The_Great_Encyclical_Letters_of_Pope_Leo_XIII.djvu)). In December 2026, of its 602 pages, 29 were validated, 321 proofread and 242 not yet proofread. This text covers the whole book at once and may help finish that work. The translations on the Vatican's website are later and are not in the public domain.

## Source

- **Edition:** *The Great Encyclical Letters of Pope Leo XIII*, translations from approved sources, with a preface by the Rev. John J. Wynne, S.J. (New York: Benziger Brothers, 1903). In the public domain.
- **Scans** on the Internet Archive:
  - https://archive.org/details/greatencyclicall00cathuoft
  - https://archive.org/details/greatencyclicall00cath
  - https://archive.org/details/greatencyclicall00cath_0
  - https://archive.org/details/greatencyclicall0000revj
  - https://archive.org/details/bwb_S0-EKI-872

## Files

| File | What |
|---|---|
| `book.json` | `title`, `author`, `written`, `edition` and `chapters` (the letters), each with `title` (as in the book's contents), `subtitle` (the Latin title and year) and `paragraphs`; a paragraph beginning `## ` is a heading |
| `book.txt` | The same, as plain text |

## Method

1. **Letters.** In each scan each letter's heading was found in order, by matching the capitals at its head against the titles in the book's table of contents.
2. **Cleaning.** Running heads, page numbers and footnotes were removed, and words broken across lines rejoined.
3. **Comparing scans.** The OCR of the five scans was compared word by word, a letter at a time. Where the scans disagree, the reading that is more often a real word is kept. Most OCR errors are random, so two scans rarely misread the same word in the same way, and comparing them removes most errors.
4. **Titles.** Each letter keeps the book's English title, and the line under it as printed ("Encyclical Letter Rerum Novarum, May 15, 1891."). The subtitle gives the Latin title in its usual spelling and the year.

### How much the text improves on the scans' OCR

The share of lower-case words that are not in a spelling dictionary:

| Text | Not in the dictionary |
|---|---|
| The Internet Archive's OCR of scan `greatencyclicall00cathuoft` | 2.17% |
| The Internet Archive's OCR of scan `greatencyclicall00cath` | 1.73% |
| The Internet Archive's OCR of scan `greatencyclicall00cath_0` | 1.44% |
| The Internet Archive's OCR of scan `greatencyclicall0000revj` | 1.44% |
| The Internet Archive's OCR of scan `bwb_S0-EKI-872` | 1.41% |
| **This text** | **0.21%** |

This is a rough upper bound on the errors: it also counts British spellings, old words, Latin and names. The scans' OCR also includes the preface and index.

## Conventions

Spelling, capitals and punctuation are the book's.

## Known limits

- **Some OCR errors remain**, most often in Latin words, where the dictionary cannot help (the printed line under the title of *Libertas* reads "Prcestantissimum"). The text was corrected by machine and has not yet been proofread in full by a person. Corrections are welcome.
- **Footnotes are left out.**
- The editor's preface and the index are not included. Page numbers are not recorded.
- The dates printed in the book are kept as printed, even where they differ from the usual dates (the book dates *Quarto Abeunte Saeculo* 1902; it was 1892).

## Versions

- **v0.2** (December 2026): 41 footnotes that had run into the text as paragraphs of bare citations were removed, and any sentence a note split across a page was joined again; 3 spots where a note or a running head was glued into a sentence were corrected from the other scans' reading.
- **v0.1** (December 2026): first release.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762099](https://doi.org/10.5281/zenodo.24762099), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762100](https://doi.org/10.5281/zenodo.24762100)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request. Please give the letter and, if you can, the page of the scan.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
