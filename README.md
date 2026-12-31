# TurnLinks: the data

**What are you looking for?** Closed windings to read or to compare: of [six scrolls with traced fibres](#turnlinks-the-data) and of [twelve scrolls of the 2027 Grand Prize](#whole-prize-scrolls), these also [laid flat](https://github.com/marttibot/turnlinks/releases/tag/flat). A scroll to correct yourself: [solved scrolls](#solved-scrolls). A place for your next fibre: [lists for 15 scrolls](#where-to-trace-next). Something to look at: [whole scrolls in the browser](#whole-scrolls-to-look-at). To trace in VC3D you need nothing from here: [start with two Python files](https://github.com/marttibot/turnlinks#do-it-yourself).

For every scroll: every winding of the papyrus as a closed surface, the winding numbers behind it, and inputs for the team's spiral fit. All of it was made by [TurnLinks](https://github.com/marttibot/turnlinks) from
the public surface predictions and the CT, without annotation; only the files named `_best`, `PHerc0332_benchmark` and two of the solved scrolls use human marks or other unrollings: `PHercParis4_best` and the solved Scroll 1 use the lines and patches of people and four other unrollings (`PHercParis4_best` also the fibres that they have traced), `PHerc0332_best` the fibres that people have traced, the winding numbers that the team has given to 194 of them, and scrollturns, `PHerc0139_best` the fibres and VOLUTA, `PHerc1451_best` the fibres and VOLUTA, `PHercMANB_best` the fibres, `PHerc0814_best` the fibres and sheetwalk, and the solved PHerc1451 only VOLUTA. These are automatic results with mistakes ([RESULTS.md](https://github.com/marttibot/turnlinks/blob/main/docs/RESULTS.md) says how many), and a closed surface also continues where no sheet was detected: check `support.tif`.

| Scroll | Files | Part of the scroll | Height | Closed windings | Surface | On a detected sheet |
|---|---|---|---|---|---|---|
| PHercParis4 | `PHercParis4_windings_*.zip` (180 MB, 2 parts)<br>`PHercParis4_numbers_*.zip` (127 MB, 2 parts)<br>`PHercParis4_spiral_fit_*.zip` (188 MB, 3 parts) | Scroll 1, planes 1536 to 9120 of the 19.2 µm level, without any mark | 145 mm | 138 | 19,146 cm² ([5 % too large](#the-columns-of-the-closed-windings)) | 70 % |
| PHercParis4_best | `PHercParis4_best_windings_*.zip` (118 MB, 2 parts)<br>`PHercParis4_best_numbers_*.zip` (111 MB, 2 parts)<br>`PHercParis4_best_spiral_fit_*.zip` (183 MB, 3 parts) | the same planes, solved with four other unrollings as witnesses, all lines and patches of the team and three counts that hold all the way round, which AI readers have made in the scan ([what they are](https://github.com/marttibot/turnlinks/blob/main/docs/RESULTS.md#a-count-that-holds-all-the-way-round)), and with all fibres that the team has traced in it and the links between them: the one to use; 8 sheet switches left along them in the numbers, 9 in the closed windings | 146 mm | 134 | 18,325 cm² | 71 % |
| PHerc0139 | `PHerc0139_windings_*.zip` (130 MB, 2 parts)<br>`PHerc0139_numbers.zip` (89 MB)<br>`PHerc0139_spiral_fit_*.zip` (138 MB, 2 parts) | whole height | 177 mm | 130 | 13,628 cm² ([7 % too large](#the-columns-of-the-closed-windings)) | 75 % |
| PHerc0139_best | `PHerc0139_best_windings.zip` (86 MB)<br>`PHerc0139_best_numbers.zip` (89 MB)<br>`PHerc0139_best_spiral_fit_*.zip` (138 MB, 2 parts) | whole height, solved with VOLUTA as its witness, with a weight of 4, and with all fibres that the team has traced in it and the links between them; 4 sheet switches left along them in the numbers, 10 in the closed windings | 177 mm | 118 | 12,494 cm² | 80 % |
| PHerc0332 | `PHerc0332_windings.zip` (57 MB)<br>`PHerc0332_numbers.zip` (12 MB)<br>`PHerc0332_spiral_fit.zip` (23 MB) | whole height | 74 mm | 75 | 1,783 cm² | 81 % |
| PHerc0332_best | `PHerc0332_best_windings.zip` (96 MB)<br>`PHerc0332_best_numbers.zip` (12 MB)<br>`PHerc0332_best_spiral_fit.zip` (17 MB) | whole height, solved with scrollturns as its witness, with a weight of 4, and with all fibres that the team has traced in it, the links between them, and the winding numbers that it has given to them; no sheet switches left along them in the numbers, 2 in the closed windings. Its closed windings lie on the surfaces of scrollturns | 74 mm | 74 | 1,897 cm² | 72 % (23 % only on the other surface) |
| PHerc0332_benchmark | `PHerc0332_benchmark_windings.zip` (56 MB)<br>`PHerc0332_benchmark_spiral_fit.zip` (30 MB) | whole height: scrollturns as a witness with a weight of 4, 244 of the traced fibres that the team trains its fits with, and its winding numbers for 172 of them; not the fibres that it holds back. Made by `src/eval/remake_0332.py`. On the surfaces of scrollturns. These are the windings that we evaluated on [the team's benchmark](https://github.com/marttibot/turnlinks/blob/main/docs/RESULTS.md#the-teams-benchmark-for-every-unrolling); a fit that is made with this `spiral_fit` can be scored there as well | 74 mm | 74 | 1,897 cm² | 73 % (23 % only on the other surface) |
| PHerc1451_best | `PHerc1451_best_windings.zip` (32 MB)<br>`PHerc1451_best_numbers.zip` (32 MB)<br>`PHerc1451_best_spiral_fit.zip` (47 MB) | planes 864 to 7488 of the 19.2 µm level (the lowest 1.7 cm are left out), solved with VOLUTA as its witness, with a weight of 4, and with all fibres that the team has traced in it and the links between them; below plane 34,900 of the scan the numbers of a part of its windings may be one too high ([the crack](https://github.com/marttibot/turnlinks/blob/main/docs/RESULTS.md#fibres-that-people-trace)); 1 sheet switch left along them in the numbers, 5 in the closed windings | 127 mm | 85 | 4,555 cm² | 79 % |
| PHercMANB_best | `PHercMANB_best_windings.zip` (36 MB)<br>`PHercMANB_best_numbers.zip` (31 MB)<br>`PHercMANB_best_spiral_fit.zip` (74 MB) | planes 480 to 8832 of the 19.2 µm level (5 mm at the upper end are left out), solved with all fibres that the team has traced in it and the links between them; 1 sheet switch left along them in the numbers, 2 in the closed windings | 160 mm | 79 | 5,870 cm² | 72 % |
| PHerc0814_best | `PHerc0814_best_windings.zip` (83 MB) | from the lowest to the highest plane with papyrus (3,204 to 74,164 of the 2.4 µm scan `20260309142202`), solved on 30 December 2026 with sheetwalk as its witness (weight 0.5), and with all fibres that the team had traced in it by then and the links between them; no sheet switch is left along them in the numbers (53 before). Its axis was placed by an AI model | 170 mm | 90 (two of them smaller than 1 cm²) | 9,331 cm² | 62 % |
| PHerc1447 | `PHerc1447_windings.zip` (88 MB)<br>`PHerc1447_numbers.zip` (86 MB)<br>`PHerc1447_spiral_fit_*.zip` (144 MB, 2 parts) | whole height without the two ends | 146 mm | 108 | 10,319 cm² ([15 % too large](#the-columns-of-the-closed-windings)) | 79 % |

The parts of a scroll belong in one folder: unpack them all in the same place. `windings` are the surfaces, `numbers` the numbered pieces of sheet and tables, `spiral_fit` the inputs for the fit.

## Whole prize scrolls

Closed windings of twelve scrolls of the 2027 Grand Prize, from the lowest to the highest plane with papyrus: 1,183 windings, 14.3 m². They were made on 29 and 30 December 2026 from the public surface prediction, without any annotation, with the windings of [sheetwalk](https://github.com/musicowololo-source/sheetwalk) (musicowololo-source, CC BY-NC 4.0) as a witness. [How they compare with sheetwalk's own, and what is hard in each](https://github.com/marttibot/turnlinks/blob/main/docs/PRIZE_SCROLLS.md). Nobody has checked them. Positions are rounded to a quarter of a voxel here (2.3 µm). `trust.tif` is the [better estimate of 30 December](https://github.com/marttibot/turnlinks/blob/main/docs/SURFACES.md#what-it-writes) here, which asks the witness, too. (For PHerc. 125 and 826 it comes in a small file of its own, `..._trust.zip`: unpack that last, in the same place.) PHerc. 800 was solved in eight parts that were then joined.

**In VC3D**, open the scan named in the table (there are several of each scroll, and since 23 December new reconstructions of some, in which the papyrus sits elsewhere). Then import as [below](#what-is-in-a-folder): the folder of one winding, a folder with a few of them, or `windings` with all of them. An AI agent (Astra) has done this with two windings of PHerc. 1203 on Windows. Wherever it checked, the positions matched those in the files. The winding that it followed from end to end runs along its sheet in most places and along the dark gap next to it in others, in one place even where `support.tif` says that a sheet was detected. So check a place before you read there.

| Scroll | File | Scan | Planes, from the lowest to the highest winding | Height | Closed windings | Surface | On a detected sheet | Trust 90 % or more |
|---|---|---|---|---|---|---|---|---|
| PHerc0125 | `PHerc0125_best_windings_1.zip` and `_2.zip`, `..._trust.zip` (111 MB) | `20250821151825` | 1,740 to 20,720 | 178 mm | 101 | 14,934 cm² | 74 % | 46 % |
| PHerc0191 | `PHerc0191_best_windings_1.zip` and `_2.zip` (104 MB) | `20250821151635` | 2,140 to 18,860 | 157 mm | 108 (two of them smaller than 1 cm²) | 15,048 cm² | 63 % | 22 % |
| PHerc0211 | `PHerc0211_best_windings.zip` (66 MB) | `20250821151803` | 1,020 to 19,000 | 168 mm | 86 | 10,255 cm² | 71 % | 36 % |
| PHerc0257 | `PHerc0257_best_windings.zip` (73 MB) | `20250821151750` | 1,940 to 17,720 | 148 mm | 92 | 10,481 cm² | 62 % | 19 % |
| PHerc0358 | `PHerc0358_best_windings.zip` (74 MB) | `20250821151737` | 1,140 to 14,060 | 121 mm | 117 | 10,977 cm² | 65 % | 26 % |
| PHerc0800 | `PHerc0800_best_windings_1.zip` and `_2.zip` (169 MB) | `20250521135224` | 2,000 to 22,400 | 176 mm | 133 | 21,387 cm² | 67 % | 37 % |
| PHerc0813 | `PHerc0813_best_windings.zip` (75 MB) | `20250821151723` | 1,980 to 16,720 | 138 mm | 96 | 10,913 cm² | 70 % | 27 % |
| PHerc0826 | `PHerc0826_best_windings.zip`, `..._trust.zip` (53 MB) | `20250821151701` | 1,400 to 16,900 | 145 mm | 79 | 7,019 cm² | 73 % | 44 % |
| PHerc1203 | `PHerc1203_best_windings.zip` (74 MB) | `20250820131727` | 1,020 to 18,480 | 163 mm | 92 | 10,905 cm² | 72 % | 36 % |
| PHerc1218 | `PHerc1218_best_windings.zip` (69 MB) | `20250521120456` | 1,520 to 22,140 | 178 mm | 76 | 8,811 cm² | 72 % | 34 % |
| PHerc1447 | `PHerc1447_best_windings.zip` (91 MB) | `20250521151220` | 1,920 to 22,960 | 182 mm | 109 | 12,339 cm² | 77 % | 55 % |
| PHerc1545 | `PHerc1545_best_windings.zip` (66 MB) | `20250821151648` | 1,020 to 20,760 | 185 mm | 94 | 9,885 cm² | 74 % | 38 % |

**Laid flat, to look at and to look for ink.** In the files above a row is one plane of the scan, so where a scroll was squeezed, lengths are wrong: by 8 to 20 % (the median of every scroll). [The release `flat`](https://github.com/marttibot/turnlinks/releases/tag/flat) holds each of these 1,183 windings once more on flat paper, with lengths right to 1 or 2 %, and without the slits that go across a winding where its columns begin anew ([what was done](https://github.com/marttibot/turnlinks/blob/main/docs/SURFACES.md#flat)): `https://github.com/marttibot/turnlinks/releases/download/flat/PHerc0125_flat.zip` and so on, 75 to 272 MB each, 1.6 GB in all. They are the same `tifxyz` folders, for VC3D, for `vc_render_tifxyz` or for an ink model. The sheets are the same, too, so they are followed no better than in the files above. GitHub's machines have made them, and [do it for your own windings](https://github.com/marttibot/turnlinks/blob/main/docs/SURFACES.md#flat), too.

*If you train an ink model:* in the [3D Ink Detection Prize](https://scrollprize.org/prizes) the highest third of every scan is reserved, and nothing from it may be used for training. `z.tif` says how high a place lies.

## A solved scroll in the browser

[The whole of PHerc0332](https://marttibot.github.io/turnlinks-data/pherc0332/), 1.4 million pieces of sheet, with the solver in the page: place marks, lay any sheet flat, save it for VC3D ([five minutes with it](https://github.com/marttibot/turnlinks/blob/main/docs/WALKTHROUGH.md)). A second page holds [18 mm of Scroll 1](https://marttibot.github.io/turnlinks-data/scroll1_slab/) with the writing and six other unrollings, a third [9 mm of PHerc. 1447](https://marttibot.github.io/turnlinks/pherc1447/), a scroll of the 2027 Grand Prize. The files of the first two are in the branch `gh-pages` of the data repository, those of the third in that of the program: the solved problem (`graph.bin`, `pieces.bin`), what other unrollings say about it (`said.bin`), and pictures of the scan. Any web server can serve them.

## Pages that solve for VC3D

[slabs/](https://github.com/marttibot/turnlinks-data/tree/main/slabs) holds solved parts of scrolls with the solver, for `python tl_vc3d.py --page`: you save a fibre in VC3D, and two seconds later the corrected sheet is there ([how, and which scrolls](https://github.com/marttibot/turnlinks/blob/main/docs/INSIDE_VC3D.md)). They have no pictures, because VC3D shows the scan. **All 13 prize scrolls and five in which people have traced fibres (Scroll 1, PHerc. 139, 814, 1451 and MANB) are there from end to end,** in 206 parts: [`slabs/parts.json`](https://github.com/marttibot/turnlinks-data/blob/main/slabs/parts.json) lists them, and they lie as zip files in the [release `parts`](https://github.com/marttibot/turnlinks/releases/tag/parts) of the program (16 to 70 MB each; `tl_vc3d.py` fetches what it needs). They count like our closed windings (`_best`), with the innermost one as number 1 (in PHerc. 268 every part counts for itself). The middle 9 mm of each prize scroll (all 13) are numbered from the scan, with the windings of [sheetwalk](https://github.com/musicowololo-source/sheetwalk) (musicowololo-source, CC BY-NC 4.0) as a witness (PHerc. 1447 from the scan alone). Nobody has checked these numbers.

## Whole scrolls to look at

[PHerc. 332](https://marttibot.github.io/turnlinks-data/p0332/), [PHerc. 139](https://marttibot.github.io/turnlinks-data/p0139/), [PHerc. 1451](https://marttibot.github.io/turnlinks-data/p1451/), [PHerc. MANB](https://marttibot.github.io/turnlinks-data/manb/) and [Scroll 1](https://marttibot.github.io/turnlinks/scroll1/), and of the prize scrolls [PHerc. 125](https://marttibot.github.io/turnlinks-data/p0125/), [211](https://marttibot.github.io/turnlinks-data/p0211/), [1203](https://marttibot.github.io/turnlinks-data/p1203/) and [1545](https://marttibot.github.io/turnlinks-data/p1545/), each as one sheet to scroll along and as a roll that opens ([what the first five are based on](https://github.com/marttibot/turnlinks/blob/main/docs/MORE_RESULTS.md#four-whole-scrolls)). Of the first five all but PHerc. 332 still show the windings from before 30 December, torn sideways in some rows ([why](#the-columns-of-the-closed-windings)). `turnlinks.py page OUT` [makes such a page](https://github.com/marttibot/turnlinks/blob/main/docs/USAGE.md) from any finished run.

## Solved scrolls

| Scroll | Files | Pieces of sheet | Solved with | Memory of `live` | Ready after | Other unrollings to compare |
|---|---|---|---|---|---|---|
| PHerc1451 | `PHerc1451_solved_1.zip` to `_9.zip`, 754 MB | 3.8 million | VOLUTA as its witness, with a weight of 4 | 1.4 GB | 24 s | VOLUTA, sheetwalk |
| PHerc0332 | `PHerc0332_solved_1.zip` to `_3.zip`, 283 MB | 1.4 million | the scan alone | 0.7 GB | 6.0 s | sheetwalk, scrollturns |
| PHercParis4 | `PHercParis4_solved_1.zip` to `_16.zip`, 1,343 MB | 13.3 million | four witnesses, and the team's lines and patches | 4.5 GB | 168 s | sheetwalk, VOLUTA, turncount, scrollturns, the team's fit (September 2026) and its segments (July 2026) |

These are runs with their solved state, for [TurnLinks](https://github.com/marttibot/turnlinks/blob/main/docs/USAGE.md#hand-on-a-numbered-scroll-pack-and-unpack): `turnlinks.py unpack FOLDER *_solved_*.zip`, then `turnlinks.py live FOLDER`, and the next doubtful place is one key away. The numbers that other unrollings give to the same pieces of sheet are included, so the page can show them: [sheetwalk](https://github.com/musicowololo-source/sheetwalk), VOLUTA ([Scroll 1](https://github.com/AndreasHad04/voluta-paris4), [PHerc1451](https://github.com/AndreasHad04/voluta-pherc1451)), [turncount](https://github.com/YKZidan/turncount), [scrollturns](https://github.com/NikhilGogu/scrollturns), and the unrollings of the Vesuvius Challenge in its [open data](https://registry.opendata.aws/vesuvius-challenge-herculaneum-scrolls/) (all CC BY-NC 4.0).

To keep it small, the solved Scroll 1 comes without the points of its sheets. Marks, flat sheets and takes work as in the others. A saved sheet lies a median of about 16 µm away from the closed windings, instead of 5 or 6 (measured on PHerc0332), and the closed windings themselves (*Finish*) cannot be made from it.

It does not have the three windings yet that `PHercParis4_best` has. They come in with `turnlinks.py live FOLDER --marks docs/scroll1_three_counts.json`, in about two minutes ([what they are](https://github.com/marttibot/turnlinks/blob/main/docs/RESULTS.md#a-count-that-holds-all-the-way-round)).

## Where to trace next

[places/](https://github.com/marttibot/turnlinks-data/tree/main/places) lists, for each of six scrolls, the 200 places where these numbers are most in doubt, as points for VC3D, the heaviest first. In each of them one sheet has two numbers over many pieces, so a fibre traced along this sheet tells the program the most ([what this order saves](https://github.com/marttibot/turnlinks/blob/main/docs/RESULTS.md#which-fibre-first)). All fibres that the team's annotators had traced in these scrolls by 27 December (in PHerc. 814 by 30 December) have already been used, in PHerc0332 also the winding numbers that the team has given to 194 of them, and in Scroll 1 also their lines and patches. So these places are still open. For nine whole prize scrolls, PHerc. 125, 211, 257, 358, 800, 813, 826, 1218 and 1447, the 100 heaviest are included; nobody has traced a fibre in them for TurnLinks yet.

![PHerc. 814 laid flat, all its windings side by side, pale where the winding is sure and dark where it is not, and 200 blue points where the next fibre helps most](https://raw.githubusercontent.com/marttibot/turnlinks/main/docs/figures/next_0814.jpg)

*PHerc. 814 with the 74 fibres that had been traced in it by 30 December. Every winding from its inner to its outer end, core left, rim right. The darker, the less sure our estimate is that the winding is still on its sheet there; white: no sheet was detected.*

```
vc_object_ingest --db project.vcobj --author YOU --point-collections PHerc1451.json
```

A double click on a point in VC3D's list takes you there. The points say nothing about the right number, and TurnLinks does not treat them as marks. After a few new fibres, `live OUT --places FILE` [makes a new list](https://github.com/marttibot/turnlinks/blob/main/docs/USAGE.md#one-after-the-other-live).

## What is in a folder

```
PHerc0332/
  windings/w-012/      one winding: x.tif y.tif z.tif meta.json support.tif trust.tif
  field.npz            the smooth field behind them: the winding, with its fraction, of any place in the scroll
                       (only PHerc0332; for the others it is too large for this page, a run writes it)
  surfaces.json        area of every winding, and what it rests on
  solve.json           size and cost of the numbering
  patch_turns.csv      the winding of every ATLAS-15k and ATLAS-30K patch of this scroll (only in PHerc0332 and PHerc1447)
  sheetlets.npz        every numbered piece of sheet: position, normal, winding, confidence (a large scroll in several files, from low to high planes)
  spiral_fit/          inputs for the spiral fit of the Vesuvius Challenge team: input manifest with the turning sense and
                       the number of windings, dense winding rays (format winding_inference_crossings), patches from the
                       sure places of the windings, the outer shell, relative windings for VC3D, umbilicus, run_fit.sh
PHercParis4/           the same, and
  verified_patch_turns.csv  the winding of each of the team's 22,563 verified patches, in the numbers of the team
  left_out.csv         detected sheets that the published results of July and September 2026 leave out
```

- **tifxyz**: ordinary Vesuvius Challenge surfaces. In VC3D: *File > Stores > Import from Folder...*, choose the folder `windings`, press *New* next to *UUID namespace*, and untick *Bind*: the folders say themselves which scan they belong to (`coordinates` in `meta.json`). Only the four older files do not, `PHercParis4_windings`, `PHerc0139_windings`, `PHerc0332_windings` and `PHerc1447_windings`: there leave *Bind* ticked and enter 1 as the scale. Values are level-0 voxels of the scan named in `meta.json`; -1 means no surface. One step of the grid is `1 / scale` voxels.
- **In the team's tools.** The team's renderer `vc_render_tifxyz` ([villa](https://github.com/ScrollPrize/villa), commit 25e29a4) reads all 74 windings of `PHerc0332_benchmark_windings.zip`. On three whole windings its pictures and ours have a correlation of 0.96 to 0.98 at the same places, and of 0.998 if it joins the vertices with straight lines, as our tool does. Its pictures are offset from ours by half a vertex step (48 µm), because it puts a vertex at the corner of its pixels and we put it in the middle. It warns about five scraps (2.5 of 1,897 cm²) where the distance between vertices is more than 10 % off what our files state. In the window of VC3D an AI agent (Astra) has opened one of these windings next to two of scrollturns, and a sheet that the browser page had saved.
- **New scans.** The surfaces of PHerc1447 belong to the volume `20250521151220` (8.64 µm). On 23 December 2026 the team published new reconstructions of 19 scans, this one among them, in which the papyrus sits up to 73 slices lower. So it is with nine others of the prize scrolls (not with PHerc. 800, 826 and 1545). [HARMOS](https://github.com/AndreasHad04/vctomo-align), [scroll-relink](https://github.com/milosontheGIT/scroll-relink) and [carryover](https://github.com/vidigoat/carryover) move tifxyz folders between the two; [inside VC3D](https://github.com/marttibot/turnlinks/blob/main/docs/INSIDE_VC3D.md#which-volume) TurnLinks does it by itself. Our other six scrolls are numbered on scans at 2.4 µm, which are not among the 19.
- **support.tif** says what a vertex rests on: 2 a detected sheet with this number, 3 a detected sheet with another number (the sheets all around it overrule it), 1 no detected sheet, the surface follows its neighbours, 0 no surface: outside the roll, or a slit where it would have to cross from one sheet to another. In the scrolls whose closed windings lie on the surfaces of another unrolling (the table says which; [how](https://github.com/marttibot/turnlinks/blob/main/docs/SURFACES.md#on-the-surfaces-of-another-unrolling-tl_ontopy)) 4 means: on its surface, and no sheet with this number was detected there. These windings have a vertex every 0.1 mm, the others every 0.17 to 0.19 mm.
- **trust.tif** says how likely it is, in percent, that the winding is still on its sheet there. It is an estimate; [SURFACES.md](https://github.com/marttibot/turnlinks/blob/main/docs/SURFACES.md#what-it-writes) shows how good it is, on Scroll 1 and on four prize scrolls. For strict work use only `support == 2` and `trust >= 90`.
- **Winding numbers** increase outward by one per winding. Zero has no special meaning, and the numbers of two scrolls are not aligned. The step from one winding to the next lies on a fixed half-plane from the core (`numbering` in `meta.json`).
- **spiral_fit**: put your own `volume_uuid` into `spiral-inputs.json` and into `run_fit.sh`. These packages have an older `run_fit.sh`: delete `scroll.vcobj` before you start it a second time. What `turnlinks.py fit-inputs` writes today runs both stages, and goes on where it broke off ([how to run it](https://github.com/marttibot/turnlinks/blob/main/docs/INTERFACE.md#inputs-for-the-spiral-fit)). How accurate the rays are is tested on human marks in the [results](https://github.com/marttibot/turnlinks/blob/main/docs/RESULTS.md#3-rays-for-the-spiral-fit-next-to-two-neural-winding-models).
- `normal_outward_sign`: `sign * cross(dP/dcolumn, dP/drow)` in (x, y, z) points away from the core. The written side faces the core.

```python
import tifffile, numpy as np       # and pip install imagecodecs
folder = "PHerc0332/windings/w-012/"
x, y, z = (tifffile.imread(folder + c + ".tif") for c in "xyz")
found = tifffile.imread(folder + "support.tif") == 2
points = np.stack([z, y, x], -1)[found]          # level-0 voxels of the CT, ready to sample
```

## The columns of the closed windings

Until 30 December 2026 the columns of our closed windings could slip along the sheet from one plane to the next ([what was wrong](https://github.com/marttibot/turnlinks/blob/main/docs/SURFACES.md#how-it-works)). Every vertex lies on its sheet, but a cell between two such rows stands across the scroll. So flat pictures were torn sideways at these rows, and the areas were too large. In the files of the whole prize scrolls and in `PHercParis4_best`, `PHerc0139_best`, `PHerc0814_best`, `PHerc1451_best` and `PHercMANB_best` the columns keep to their place now, and no cell has a side longer than three steps. The files `PHercParis4`, `PHerc0139` and `PHerc1447` are older: there 5, 6 and 13 % of the area lie in torn cells (it is 5, 7 and 15 % too large), so skip every cell with a side of more than three steps (0.55 mm). In `PHerc0332`, `PHerc0332_best` and `PHerc0332_benchmark` it is 0.5 to 1.4 %. The inputs for the spiral fit (`_spiral_fit`: of Scroll 1, PHerc. 139, 332, 1451, MANB and 1447) were made before this repair. Their rays do not depend on the columns. Their patches hold some of these cells, too, but every vertex in them lies on its sheet.

## Licence and sources

**Scroll 1 (PHercParis4) has an extra condition:** until 25 June 2027 the [publication notice](https://scrollprize.org/data_browser/PHercParis4) reserves scholarly publication of its text (transcriptions, translations, interpretations,
formal analyses) for the teams named by the Vesuvius Challenge and the Institut de France. These surfaces are a technical experiment. Please respect the notice when you use them.

CC BY-NC 4.0. The surfaces are derived from CT scans and surface predictions of the [Vesuvius Challenge open data](https://registry.opendata.aws/vesuvius-challenge-herculaneum-scrolls/) (EduceLab, Vesuvius Challenge; CC BY-NC 4.0). The closed windings of `PHerc0332_best` and `PHerc0332_benchmark` lie on the surfaces of [scrollturns](https://github.com/NikhilGogu/scrollturns) by NikhilGogu (CC BY-NC 4.0).
