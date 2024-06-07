# Representations for Basic Structures

## *N*-Acetyl-beta-D-glucopyranose

    WURCS=2.0/1,1,0/[a2122h-1b_1-5_2*NCC/3=O]/1/

### Unit Count
**Unit Count** is section for the number of **UniqueRESs**, **RESs** and **LINs**. Each number is separated with `,`. See [Unit Count](WURCS-components#unit-count) for more information.  
In this case, `1,1,0`, the number of **UniqueRESs** and **RESs** are `1` and the number of **LINs** is `0`, as a monosaccharide.

### ResidueCode
**ResidueCode** consists **SkeletonCode** and **MOD** to represent a monosaccharide. In WURCS format, surrounded by parenesis `[` and `]` each other.  
In this case, `[a2122h-1b_1-5_2*NCC/3=O]`.

### SkeletonCode
**SkeletonCode** represents monosaccharide backbone. It contains list of **CarbonDescriptors** and **Anomeric Information**. See [SkeletonCode](WURCS-components#skeletoncode) for more information.  
In this case, `a2122h-1b`.

The list of **CarbonDescriptors** `a2122h` represents followings:
- It has 6 carbon atoms (i.e. hexose)
- The first carbon atom is anomeric center `a` (i.e. aldose)
- It contains 4 chiral carbons with stereochemistry patterns `2122` (i.e. configurational prefix as *gluco-*)
- The last carbon atom has two hydrogens and one single bond substituent

The **Anomeric Information** `-1b` represents followings:
- The position of anomeric center is `1` (corresponding position of **CarbonDescriptor** `a`)
- The anomeric symbol is `b` (i.e. beta- anomer)

### MOD
**MOD** represents modification on the monosaccharides. Each **MOD** is separated with `_`. It includes substituents and ring.  
In this case, `1-5` and `2*NCC/3=O`.

The **MOD** `_1-5` represents followings:
- It connects carbon atoms at `1` and `5` (i.e. pyranose as 6-memberd ring containing anomeric center)

The **MOD** `_2*NCC/3=O` represents followings:
- The substituent replaces hydroxyl group at position `2` (i.e. 2-deoxy)
- The substituent is represented as `*NCC/3=O` (i.e. N-acetyl group)
  - This form like `*...` is **MAP** for representing modifications as atom group

### Omitted information
In WURCS format, some of the modifications are omitted, such as hydroxyl and carbonyl groups (`*O` and `*=O`) and ether bond (`*O*`).  
In this case, it represents additional information as followings:
- The carbon atoms at position `1`, `3`, `4`, and `6` have hydroxyl groups
- The carbon atom at position `6` is hydroxy methyl group
- The ring connecting carbon atoms at `1` and `5` is ether ring

## *N*-Glycan core

    WURCS=2.0/3,5,4/[a2122h-1b_1-5_2*NCC/3=O][a1122h-1b_1-5][a1122h-1a_1-5]/1-1-2-3-3/a4-b1_b4-c1_c3-d1_c6-e1

### Unit Count
In this case, `3,5,4`, the number of **UniqueRESs** is `3`, **RESs** is `5`, and **LINs** is `4`.

These indicate followings:
- It contains 3 unique monosaccharides
- There are 5 monosaccharide residues
- There are 4 linkages

### Unique RES List
**Unique RES List** is a list of unique monosaccharide residues represented as **ResidueCode**. It is in the third section separated with `/`. See [UniqueRES](WURCS-notations#uniqueres) for more information.  
In this case, `[a2122h-1b_1-5_2*NCC/3=O][a1122h-1b_1-5][a1122h-1a_1-5]`.

Each **UniqueRES** represents the monosaccharide as followings:
- `[a2122h-1b_1-5_2*NCC/3=O]` is beta-D-GlcNAc (*N*-acetyl-beta-D-glycopyranose, see [above](#n-acetyl-beta-d-glucopyranose))
- `[a1122h-1b_1-5]` is beta-D-Man (beta-D-mannopyranose)
- `[a1122h-1a_1-5]` is alpha-D-Man (alpha-D-mannopyranose)

### RES Sequence
**RES Sequence** is a sequence of **RES**. It is in the fours section separated with `/`. **RES** is an index number of the **UniqueRES** in **UniqueRES List** representing each monosaccharide residue.  
In this case, `1-1-2-3-3`.

Each number indicates a monosaccharide residue as followings:
- `1` is `[a2122h-1b_1-5_2*NCC/3=O]` (beta-D-GlcNAc)
- `2` is `[a1122h-1b_1-5]` (beta-D-Man)
- `3` is `[a1122h-1a_1-5]` (alpha-D-Man)

### LIN List
**LIN List** is a list of **LIN** which represents linkages between monosaccharide residues. It is in the last section separated with `/`. Each **LIN** is separated with `_`. See [LIN](WURCS-notations#lin) for more information.  
In this case, `a4-b1_b4-c1_c3-d1_c6-e1`.

Each **LIN** represents linkage as followings:
- `a4-b1` represents linkage between position `4` of **RES** `a` and position `1` of **RES** `b`
- `b4-c1` represents linkage between position `4` of **RES** `b` and position `1` of **RES** `c`
- `c3-d1` represents linkage between position `3` of **RES** `c` and position `1` of **RES** `d`
- `c6-e1` represents linkage between position `6` of **RES** `c` and position `1` of **RES** `e`
- All of **LINs** are ether bonds including anomeric position (i.e. glycosidic linkages)

Each **RES Index**, such as `a` and `b`, corresponds the monosaccharide residue in **RES Sequence** as following:
- `a` and `b` are `1` in **RES Sequence** (beta-D-GlcNAc)
- `c` is `2` in **RES Sequence** (beta-D-Man)
- `d` and `e` are `3` in **RES Sequence** (alpha-D-Man)

As the results, this section indicates followings:
- The first beta-D-GlcNAc has glycosidic linkage to second beta-D-GlcNAc at position 4 (`bDGlcNAc(4-1)bDGlcNAc`)
- The second beta-D-GlcNAc has glycosidic linkage to first beta-D-Man at position 4 (`bDGlcNAc(4-1)bDMan`)
- The first beta-D-Man has two glycosidic linkage to first alpha-D-Man at position 3 and second alpha-D-Man at position 6 (`bDMan[(3-1)aDMan](6-1)aDMan`)
