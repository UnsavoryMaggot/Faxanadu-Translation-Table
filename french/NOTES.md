# French table

`fr.tbl` is the English table plus ten accents:

| slot | glyph |
|---|---|
| C5 | é |
| C6 | è |
| C7 | ê |
| C8 | à |
| C9 | â |
| CA | î |
| CB | ô |
| CC | û |
| CD | ù |
| CE | ç |

The Retranslation font table is at body `0x034000`, 256 slots of 32 bytes,
indexed by the script byte. Slots `C5`-`CE` are blank in v1.05+ and v1.09+
and sit clear of the 8x8 letters, the digits, the 16x16 set and the control
codes at `FA`-`FF`. The ROM has no accented glyphs of its own, so the ten in
`accents.txt` have to be written into those slots for the table to mean
anything. Each reuses the ROM's own letter body and adds only the mark.

There are no uppercase accented glyphs and no colon or semicolon in the
table, so French written against it starts sentences with unaccented `E`,
`A` and `C`, and does without those two marks.

Verified rendering in a dialogue box on the v1.05 NES build.

## Script and patches

`script/fr.tsv`, `script/qc.tsv`: France French and Standard Canadian French,
one row per page. They differ in wording on a few lines only.

`patches/`: lite, over v1.05+ or v1.09+ NES. Translation and the ten glyphs
only. Checked in-game on v1.05; v1.09 by round trip.
