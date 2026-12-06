# Organic 1 automatic pictures: review log

These pictures are drawn automatically from SMILES by `tools/make-pictures.py`. Chem Sketcher fills the last three columns (checked_by, date, notes) after looking at each picture.
To view them all on one page, run `py -m http.server 8130 --bind 127.0.0.1` from the repo root and open http://127.0.0.1:8130/tools/pictures.html (add `?lang=he` for Hebrew). The viewer lives in `tools/`, outside the published site.

| id | SMILES | what it should show | checked_by | date | notes |
|---|---|---|---|---|---|
| o-pic-butane | `CCCC` | A zigzag of four carbons, no labels. | | | |
| o-pic-2-methylbutane | `CC(C)CC` | A four-carbon zigzag with one methyl branch on carbon 2. | | | |
| o-pic-cyclohexane | `C1CCCCC1` | A plain six-membered ring, single bonds only. | | | |
| o-pic-ethanol | `CCO` | Two carbons in a line, ending in an OH label. | | | |
| o-pic-benzene | `c1ccccc1` | A six-membered ring with three alternating double bonds. | | | |
| o-pic-e-but-2-ene | `C/C=C/C` | E: the two methyls on opposite sides of the double bond. | | | |
| o-pic-z-but-2-ene | `C/C=C\C` | Z: the two methyls on the same side of the double bond. | | | |
| o-pic-r-2-bromobutane | `C[C@@H](Br)CC` | (R) centre at carbon 2: Br on carbon 2, one bond at carbon 2 drawn as a wedge or dash, chain drawn as a zigzag. | | | |
| o-pic-trans-1-2-dimethylcyclohexane | `C[C@@H]1CCCC[C@H]1C` | trans: the two methyls on neighbouring ring carbons on opposite faces, one wedge and one dash. | | | |
| o-pic-acetate | `CC(=O)[O-]` | A methyl on a carbon with one double-bonded O and one single-bonded O carrying a minus charge. | | | |

When a picture here is checked, change its `picture_check` in data/organic1/pictures.json from `unchecked` to `checked` (then run `py tools/make-pictures.py` to copy it to site/).

Chem Sketcher file (source "sketch"): `data/organic1/img/o-sample-mc-2-ethylpropane.svg`, the 2-ethylpropane choice on the o-sample-mc card, drawn as named (a three-carbon chain with an ethyl branch on carbon 2). Approved by Yishi; added in O3c and replaced in O3d by a redraw at the automatic pictures' scale (133x96, 34px bonds); not yet reviewed here.

## O-T0b card pictures (o-00-review)

Automatic pictures on the cards o-0-q11 to o-0-q18, drawn by `tools/make-pictures.py`. Their `picture_check` lives on each card in data/organic1/questions.json (status `unchecked`); when a card's pictures are checked, set its `picture_check` to `checked` with checked_by and date. The o-0-q12 question and answer share one file.

| file | card | SMILES | what it should show | checked_by | date | notes |
|---|---|---|---|---|---|---|
| o-0-q11-a.svg | o-0-q11 answer | `CC(O)CCC` | pentan-2-ol: a five-carbon zigzag with OH on carbon 2. | | | |
| o-0-q12-q.svg | o-0-q12 question and answer | `CCC(C)CCC` | 3-methylhexane: a six-carbon zigzag with a methyl branch on carbon 3. | | | |
| o-0-q13-q.svg | o-0-q13 question | `CC1CCCCC1` | methylcyclohexane: a hexagon with a one-carbon branch on one corner. | | | |
| o-0-q14-a.svg | o-0-q14 answer | `CCC(C)=O` | butanone: a four-carbon zigzag with a double-bonded O on carbon 2 (RDKit draws no lone pairs; the steps state them). | | | |
| o-0-q15-a.svg | o-0-q15 answer | `ClCC#CC` | 1-chloro-2-butyne: C1–C2≡C3–C4 in one straight line, Cl at about 120° off C1. | | | |
| o-0-q16-q.svg | o-0-q16 question | `CC(C)CC` | 2-methylbutane: a four-carbon zigzag with a methyl branch on carbon 2. | | | |
| o-0-q17-q.svg | o-0-q17 question | `OC1CCCC1` | cyclopentanol: a pentagon with OH on one corner. | | | |
| o-0-q18-1.svg | o-0-q18 choice (key) | `CCCN` | propylamine: a three-carbon zigzag with NH₂ on an end carbon. | | | |
| o-0-q18-2.svg | o-0-q18 choice | `CC(C)N` | isopropylamine: three carbons with NH₂ on the middle carbon. | | | |
| o-0-q18-3.svg | o-0-q18 choice | `CCNC` | N-methylethanamine: C–C–NH–C, the N inside the chain with one H. | | | |
| o-0-q18-4.svg | o-0-q18 choice | `CN(C)C` | trimethylamine: an N bonded to three methyl groups, no H on N. | | | |

Chem Sketcher files on O-T0b cards (source "sketch"): the eight choice drawings `t0b-card9-A..D.svg` (o-0-q19) and `t0b-card10-A..D.svg` (o-0-q20), not yet approved by Yishi; and `t0b-q13-lewis-methylcyclohexane.svg` (o-0-q13 answer, full Lewis structure with every H), not drawn yet, so the card shows the missing-picture placeholder until it lands.
