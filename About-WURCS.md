# About WURCS
WURCS (Web3 Unique Representation of Carbohydrate Structures) is a notation scheme and algorithm for the wide-ranging and complex carbohydrate structure data on the databases to code a unique linear format based on atomic level information about monosaccharides and their linkages.

![Fig1](https://github.com/wurcs/WorkingGroup/assets/8349356/73a1d944-973f-4af7-a712-84668f529f3e)

**Fig. 1** Comparison between representations of biological, chemical and WURCS for N-glycan core representations

![Fig2](https://github.com/wurcs/WorkingGroup/assets/8349356/fbe344af-5188-4e39-92b0-fbef2e977474)

**Fig. 2** Interpretation of WURCS components on chemical structure representation

![Fig3](https://github.com/wurcs/WorkingGroup/assets/8349356/e35f3d84-6e11-4d13-82b3-53199d17f27f)

**Fig. 3** Monosaccharide encoding in WURCS (ResidueCode)

![Fig4](https://github.com/wurcs/WorkingGroup/assets/8349356/68709f14-3946-4c4a-bc1b-a64c630d01ed)

**Fig. 4** Glycan encoding of WURCS

## WURCS format

`WURCS=<Version>/<Unit Count>/<UniqueRES List>/<RES Sequence>/<LIN List>`

The format starts with “WURCS=” and is followed by the sections Version, Unit Count, UniqueRES List, RES Sequence, and LIN List, separated by forward slashes “/”. Version is the WURCS version (currently 2.0), Unit Count is the section which contains the number of UniqueRESs, RESs, and LINs, UniqueRES List is the section in which UniqueRESs are listed, RES Sequence is the section which uniquely lists the RESs in order, and LIN List is the section in which LINs are listed.  Here, UniqueRES is a string representing every unique monosaccharide contained in the glycan, RES is an index number of the UniqueRES in UniqueRES List representing each monosaccharide residue, and LIN is a string representing linkage information between two or more different RESs. Components of these sections are ordered according to a sorting algorithm (described in detail in Section 4).

![Fig5](https://github.com/wurcs/WorkingGroup/assets/8349356/f4cdf1b8-84ea-428e-9bb1-3457fce9c051)

**Fig. 5** Text representations of IUPAC 2D-graph, GlycoCT and WURCS ver2.0.