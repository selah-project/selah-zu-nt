# selah-zu-nt — the Greek New Testament, glossed in Zulu (isiZulu)

Every word of the Greek New Testament with a gloss in Zulu: the words of the default reading path, the words of a second edition, and the words the earliest manuscripts carry where they differ from both. It is the New Testament companion of Selah's Tanakh rendering (`selah-zu`).

## What is here

| path | what it glosses | chapters | words |
|---|---|---|---|
| `sblgnt/` | **the default reading path** — every word of the SBL Greek New Testament | 260 | 137,554 of 137,554 |
| `tischendorf/` | Tischendorf's 8th edition (1869), one edition's path | 260 | 137,548 of 137,548 |
| `union/` | **the union of variants** — every reading on the spine that neither path above carries in its verse, glossed in the verse of the witness that carries it | 260 | 23,093 readings in 6,612 verses |

**The spine** (build `cntr-class1-v6`) lines up the first hands of the earliest Greek manuscripts word by word, verse by verse — 149,142 slots over 7,952 verses — and belongs to no edition. Each edition is a path through it; SBLGNT is the default path the reader sees, not a verdict on the text. Where a manuscript reads differently, its words are in `union/`.

## The files

EDN, one file per chapter: `<path>/<book>/<chapter>.edn` (books as `matthew`, `1-corinthians`, `revelation`).

- `sblgnt/` and `tischendorf/` — `:verses` maps each verse number to its words in order, `[surface gloss]` (SBLGNT adds a third field: `:same` where the gloss carried over from Tischendorf's path through the spine, otherwise how it was made). `:runs` / `:model` record how each chapter was glossed.
- `union/` — `:verses` maps each verse number to its readings, keyed by the folded form: `:form` as the manuscript writes it, `:gloss`, `:slots` (where on the spine it stands) and `:carrier` (the witness it was glossed in). A form beginning `=` is a *nomen sacrum*, the scribes' contraction of a sacred name (`=θυ` God, `=ισ` Jesus, `=κυ` Lord, `=ιηλμ` Jerusalem).

```clojure
;; union/john/1.edn
{:verses {7 {"πιστευσουσι" {:gloss "bazokukholwa", :form "πιστευσουσιν", :slots [11], :carrier "05"}}}}
```

## The witnesses in `union/`

Each union reading is glossed in the verse of one witness that carries it — a manuscript's first hand, or an edition laid on the spine as a path.

| witness | | date | readings |
|---|---|---|---|
| D (05) | Codex Bezae | 5th c. | 7,089 |
| Byz | Robinson–Pierpont, the Byzantine Textform | 2005 | 3,829 |
| ℵ (01) | Codex Sinaiticus | 4th c. | 2,658 |
| W (032) | Codex Washingtonianus | 4th–5th c. | 1,900 |
| A (02) | Codex Alexandrinus | 5th c. | 1,514 |
| TR | Textus Receptus (Scrivener) | 1894 | 1,449 |
| C (04) | Codex Ephraemi Rescriptus | 5th c. | 1,138 |
| B (03) | Codex Vaticanus | 4th c. | 828 |
| 𝔓46 (P46) | Papyrus 46 | c. 200 | 679 |
| 𝔓45 (P45) | Papyrus 45 | 3rd c. | 472 |
| 𝔓66 (P66) | Papyrus 66 | c. 200 | 393 |
| N1904 | Nestle's Greek New Testament | 1904 | 258 |
| 𝔓75 (P75) | Papyrus 75 | 3rd c. | 240 |
| 𝔓72 (P72) | Papyrus 72 | 3rd–4th c. | 219 |
| WH | Westcott and Hort | 1881 | 205 |
| 𝔓47 (P47) | Papyrus 47 | 3rd c. | 137 |
| T (029) | Codex Borgianus | 5th c. | 41 |
| 𝔓13 (P13) | Papyrus 13 | 3rd–4th c. | 32 |
| 𝔓115 (P115) | Papyrus 115 | 3rd–4th c. | 12 |

## Versions

Tags mark complete states: `nt.v1` — all three paths glossed (2026-11-07).

## Attribution

- **SBLGNT**: *The Greek New Testament: SBL Edition*, Michael W. Holmes, ed. (Society of Biblical Literature and Logos Bible Software, 2010), CC BY 4.0.
- **Morphology and lemmas**: MorphGNT (SBLGNT morphology; Tischendorf 8th ed., transcription v1.4), CC BY-SA 3.0.
- **Manuscript transcriptions behind the spine and `union/`**: Alan Bunning, Center for New Testament Restoration (greekcntr.org), CC BY-SA 4.0.
- **The glosses** are Selah's own, CC BY-SA 4.0.
