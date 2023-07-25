# WURCS notations
WURCS (Web3 Unique Representation of Carbohydrate Structures) is the notation scheme and algorithm for the wide-ranging and complex carbohydrate structure data on the databases to code a unique linear format based on atomic level information about monosaccharides and their linkages.

Each section in WURCS 2.0 is composed their components as follows.
```
<WURCS>
 L <Version>
 L <Unit Count>
    L <UniqueRES Count>
    L <RES Count>
    L <LIN Count> | <Uncertain LIN Count>
 L <UniqueRES List>
    L <UniqueRES>
       L <ResidueCode>
          L <BackboneCode>
             L <SkeletonCode>
                L <CarbonDescriptor>
             L <Anomeric Information>
          L <MOD>
             L <LIP>
                L <Position>
                L <Direction>
                L <Star Index>
             L <MAP>
 L <RES Sequence>
    L <RES>
 L <LIN List>
    L <LIN>
       L <GLIP>
          L <RES Index>
          L <Position>
          L <Direction>
          L <Star Index>
       L <MAP>
```

## Basic format
### WURCS
WURCS=`<Version>`/`<Unit Count>`/`<UniqueRES List>`/`<RES Sequence>`/`<LIN List>`

The format starts with `WURCS=` and is followed by the sections **Version**, **Unit Count**, **UniqueRES List**, **RES Sequence**, and **LIN List**, separated by forward slashes `/`. **Version** is the WURCS version (currently 2.0), **Unit Count** is the section which contains the number of **UniqueRESs**, **RESs**, and **LINs**, **UniqueRES List** is the section in which **UniqueRESs** are listed, **RES Sequence** is the section which uniquely lists the **RESs** in order, and **LIN List** is the section in which **LINs** are listed.  Here, **UniqueRES** is a string representing every unique monosaccharide contained in the glycan, **RES** is an index number of the **UniqueRES** in **UniqueRES List** representing each monosaccharide residue, and **LIN** is a string representing linkage information between two or more different RESs. Components of these sections are ordered according to a sorting algorithm.

### Version
The **Version** section describes the current WURCS version as follows:

`<Version>`: `2.0` (current version)

### Unit Count
The **Unit Count** section is as composed of **UniqueRES Count**, **RES Count** and **LIN Count**, in order separated by commas `,` as follows:

`<Unit Count>`: `<UniqueRES Count>`,`<RES Count>`,`<LIN Count>`

They represent the number of **UniqueRESs**, **RESs** and **LINs**, respectively, in the representative glycan.  However, there may be the case when the number of linkages is uncertain.  Therefore, if the glycan potentially contains uncertain linkages, Uncertain **LIN Count** is used instead as follows:

`<Uncertain LIN Count>`: `<LIN Count>` `+`

For **Uncertain LIN Count**, plus `+` is added after the **LIN Count**, where **LIN Count** indicates the number of known linkages.  Here, plus `+` indicates that there may potentially be more than **LIN Count** linkages.

### UniqueRES
The **UniqueRES List** section is composed of one or more **UniqueRESs** with no separator as follows:

`<UniqueRES List>`: `<UniqueRES #1>` `<UniqueRES #2>` ... `<UniqueRES #n>`

A **UniqueRES** is the **ResidueCode** enclosed in square brackets `[` and `]` as follows:

`<UniqueRES>`: `[` `<ResidueCode>` `]`

### ResidueCode
**ResidueCode** represents a monosaccharide residue consisting of a backbone and its modifications and is composed of a **BackboneCode** and some **MODs** separated by underscore `_` as follows:

`<ResidueCode>`: `<BackboneCode>` `_` `<MOD #1>` `_` `<MOD #2>` `_` ... `_` `<MOD #n>`

**BackboneCode** represents the backbone structure of the monosaccharide residue and is composed of **SkeletonCode** and **Anomeric Information**, described above, separated by a hyphen `-` as follows:
`<BackboneCode>`: `<SkeletonCode>` `-` `<Anomeric Information>`

**SkeletonCode** represents a backbone carbon chain structure and is a sequence of **CarbonDescriptors**.

### CarbonDescriptor
**CarbonDescriptor** represents a carbon on the backbone carbon chain as a character (See [CarbonDescriptor](CarbonDescriptor)).

### MOD
**MOD** represents a substituent modifying a backbone and is composed of **LIPs** and a **MAP**, where each **LIP** is separated by a hyphen `-` followed by **MAP** as follows:

`<MOD>`: `<LIP #1>` `-` `<LIP #2>` `-` ... `-` `<LIP #n>` `<MAP>`

### LIP
**LIP** represents the linkage information between a backbone and its modification, and is composed of **Position**, **Direction** and **Star Index** as follows:

`<LIP>`: `<Position>` `<Direction>` `<Star Index>`

**Position** is the carbon number of the backbone, which is represented either by a positive integer or a question mark `?` indicated as an unknown position.  **Direction** is an alphabetical symbol that represents the comparison of the modifications that are connected to the same backbone carbon. **Star Index** is the index number of backbone carbon indicated by an asterisk `*` in the **MAP** and is represented by a positive integer. **Direction** and **Star Index** are omittable in some cases.

### MAP
**MAP** represents the atomic group of the modification. The string is sorted by the same algorithm as used in WURCS 1.0.  A position of backbone carbon on the modification is also included in the **MAP**, representing as an asterisk `*`.  If the modification has multiple connections to one or more backbone carbons, corresponding asterisks must be contained in the **MAP**. If the positions can be distinguished each other, **Star Indice**s must be added followed by the asterisks for indexing.

The string is sorted according to its own algorithm (See [MAP algorithm](MAP-algorithm)).

### LIN List
The **LIN List** section is composed of a list of **LINs** separated by an underscore `_` as follows:

`<LIN List>`: `<LIN #1>` `_` `<LIN #2>` `_` ... `_` `<LIN #n>`

If there is no **LIN**, e.g. in the case of a single monosaccharide, **LIN List** is left blank.

### LIN
A **LIN** is composed of one or more **GLIPs** and a **MAP** as follows:
`<LIN>`: `<GLIP #1>` `-` `<GLIP #2>` `-` ... `-` `<GLIP #n>` `<MAP>`

### GLIP
A **GLIP** is the same as a **LIP**, except that the connecting modification bridges two or more backbones. Therefore, **GLIP** requires the specification of a **RES Index** as follows:

`<GLIP>`: `<RES Index>` `<Position>` `<Direction>` `<Star Index>`

**RES Index** is the alphabetical index of the corresponding the order of **RES**s, where a = 1, b = 2, etc.  Thus, the components of **LIP** and **GLIP** can be parsed by alternating alphabet and number, greatly reducing the length of the whole string.

## Formats for ambiguous linkages
To handle ambiguous linkages, several sections are defined in both WURCS 1.0 and 2.0.

### Statistic LIP
If the linkage information is represented statistically, **Statistic LIP** is used instead of **LIP**. For **Statistic LIP**, the **Probability Range** is enclosed by two percent sign symbols `%`, alongside the **LIP** section as follows:

`<Statistic LIP>`: `%` `<Probability Range>` `%` `<LIP>` or `<LIP>` `%` `<Probability Range>` `%`

