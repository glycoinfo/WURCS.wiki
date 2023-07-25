# WURCS compoments
## SkeletonCode
**SkeletonCode** is a string representation of backbone carbons including the adjacent atoms in modification. Each character of a **SkeletonCode** is called a **CarbonDescriptor**. The **SkeletonCode** is similar to the Extended Stereocode defined in MonosaccharideDB. The length of a **SkeletonCode** is the number of carbons in the backbone (e.g. a backbone with six **CarbonDesciptors** means a hexose). 

![SkeletonCode](https://github.com/wurcs/WorkingGroup/assets/8349356/c16692ab-3459-4c2b-8452-32c1651edab6)

**Fig. 1** SkeletonCode for N-acetyl-α-D-glucopyranose (GlcNAc)

For example, aldehydo-D-glucose is represented using SkeletonCode as `o2122h`. If the **SkeletonCode** contains an anomeric center (**CarbonDescriptor** `a`) such as α-D-glucopyranose shown in **Fig. 1**, the relevant **Anomeric Information** section must be included (as described in the next section).

In order to represent monosaccharide structures of unknown carbon chain length, we defined descriptors `<` and `>`.  Thus, **CarbonDescriptors** that are repeated (with unknown count) are enclosed by `<` and `>`.  For example, glycelaldehyde, tetrose, pentose, and hexose are aldoses, and these open-chain forms are represented using **SkeletonCode** as `oxh`, `oxxh`, `oxxxh`, `oxxxxh`, respectively. That is, the **SkeletonCode** of an open-chain aldose is terminated by `o` and `h` and contains a repeated `x`. Thus, such aldoses can be simply represented as `o<x>h` by using `<` and `>`.

### Limitations
Currently, only one **CarbonDescriptor** can be in the `<` and `>` for some reasons on the implementaion.

## CarbonDescriptor
A **CarbonDescriptor** represents the condition of connectivity and stereochemistry on a backbone carbon. In particular, we defined a classification method to represent the condition of (potential) carbonyl groups in **CarbonDescriptor** manner. This resulted in definitions to the **CarbonDescriptor** list (described in detail in [Appendix](#List-of-CarbonDescriptor)).

Our classification was performed based on the following terms: (1) whether it is a backbone carbon of a monosaccharide, (2) the position of the backbone carbon, (3) whether the backbone carbon has hydrogen(s), (4) connectivity between the backbone carbon and the neighboring atoms, (5) stereochemistry and geometrical isomerism of backbone carbons connected by double bond, (6) whether the backbone carbon is anomeric.
Details regarding this classification are described in the Appendix.  **Table 1** lists the common **CarbonDescriptors** defined in WURCS 2.0 as a result of this classification.

**Table 1** **CarbonDescriptors** for the generic functional groups of monosaccharide. In Fischer projection, X and Y are atoms other than hydrogen and backbone carbons. A is a hetero atom in ether ring.

| Fischer projection | Typical functional group | CarbonDescriptor | Position in the backbone |
| :---: | :--- | :---: | :--- |
| ![aldehyde](https://github.com/wurcs/WorkingGroup/assets/8349356/a906ed62-3050-4e31-89ff-e9acf820f0b0) | Aldehyde      | `o` | Terminal |
| ![hydroxy](https://github.com/wurcs/WorkingGroup/assets/8349356/d774467f-a399-4e61-9a3d-2ad36b34b009)  | Hydroxymethyl | `h` | Terminal |
| ![varboxyl](https://github.com/wurcs/WorkingGroup/assets/8349356/c46c3eef-11b9-4b1a-94af-8f210d43aab3) | Carboxyl      | `A` | Terminal |
| ![methyl](https://github.com/wurcs/WorkingGroup/assets/8349356/ac6836b8-42b6-4d25-9f98-65787263590f)   | Methyl        | `m` | Terminal |
| ![ketone](https://github.com/wurcs/WorkingGroup/assets/8349356/4ece1b07-dff2-4bdb-9afa-e5caa616e82f)   | Ketone        | `O` | Non-terminal |
| ![Left](https://github.com/wurcs/WorkingGroup/assets/8349356/69bc6c16-7884-4e4d-b24b-6a7e87a7b040)  | Hydroxy carbon<br>(left side)  | `1` | Non-terminal |
| ![right](https://github.com/wurcs/WorkingGroup/assets/8349356/b84ce8e3-5ed0-4a88-a771-cf5dbfac96f7) | Hydroxy carbon<br>(right side) | `2` | Non-terminal |
| ![deoxy](https://github.com/wurcs/WorkingGroup/assets/8349356/f2f7de20-9d3a-43eb-a275-d8fd5bff7a32) | Methylene<br>(deoxy)   | `d` | Non-terminal |
| ![anomer1](https://github.com/wurcs/WorkingGroup/assets/8349356/609a4a0a-602a-46e3-afc2-3b6b4da90ff9) | Hemiacetal<br>(anomeric center)  | `a` | Terminal |
| ![anomer2](https://github.com/wurcs/WorkingGroup/assets/8349356/6d7d009e-6ad6-49cb-9068-d4317e1c5893) | Hemiketal<br>(anomeric center)   | `a` | Non-terminal |
| ![aldehyde](https://github.com/wurcs/WorkingGroup/assets/8349356/a906ed62-3050-4e31-89ff-e9acf820f0b0) or ![anomer1](https://github.com/wurcs/WorkingGroup/assets/8349356/609a4a0a-602a-46e3-afc2-3b6b4da90ff9) | Aldeyde/<br>hemiacetal | `u` | Terminal |
| ![ketone](https://github.com/wurcs/WorkingGroup/assets/8349356/4ece1b07-dff2-4bdb-9afa-e5caa616e82f) or ![anomer2](https://github.com/wurcs/WorkingGroup/assets/8349356/6d7d009e-6ad6-49cb-9068-d4317e1c5893) | Ketone/<br>hemiketal   | `U` | Non-terminal |

## Anomeric Information
**Anomeric Information** represents the position and stereochemistry of an anomeric center. If one of the backbone carbons is an anomeric center, **Anomeric Information** must be added to the **SkeletonCode** following a hyphen `-`. If no anomeric center exists, e.g., open chain form or alditols, the **Anomeric Information** is omitted. It is also omitted if it is not certain whether or not anomeric center exists.

**Anomeric Position** represents the position number of the anomeric center. The position must be the same as the position of **CarbonDescriptor** `a` in **SkeletonCode**. Most aldoses have the number `1` and 2-ketoses have `2`. `?` is used for an unknown anomeric position.

**Anomeric Symbol** represents stereochemistry of anomeric center. α anomer is represented as symbol `a` and β anomer is represented as symbol `b`. These two anomers are designated according to the configurational relationship between the anomeric center and the anomeric reference atom, hence `a` and `b` are relative stereodescriptors. In WURCS 2.0, new symbols `u` and `d` are defined to represent absolute stereodescriptors. When an exocyclic atom (not hydrogen) connected to the anomeric center is on the left side in cyclic Fischer projection, the **Anomeric Symbol** is `u` (*u*pside in the Haworth representation). When the exocyclic atom is on the right side, the **Anomeric Symbol** is `d` (*d*ownside in the Haworth representation). **Table 2** shows these differences in detail. To ensure uniqueness in WURCS representation, these are used only when stereochemistry of anomeric center is specified and anomeric reference atom is not. When the stereochemistry of anomeric center is unknown, the **Anomeric Symbol** is `x`. `o` represents open chain form explicitly and is usually omitted. To ensure uniqueness in WURCS representation, `o` is used only if it is clearly an open chain form but the information can not be added to the **SkeletonCode**, e.g. any open chain monosaccharides `<Q>-?o`. These **Anomeric Symbols** are summarized in **Table 3**.

**Table 2** Comparisons of Anomeric Symbols `a`, `b`, `u` and `d`, corresponding to monosaccharide structures represented by Haworth representation and Fischer projection, and the configurational relationships between the anomeric center and the anomeric reference atom in the Fischer projection.

| Symbol | Haworth representation *1 | Fischer projection *1 | Configurational relationship |
| :---: | :---: | :---: | :---: |
| `a` | ![Haworth-a](https://github.com/wurcs/WorkingGroup/assets/8349356/aebb4e8d-8af9-4c67-919f-1d359474565b) | ![Fischer-a](https://github.com/wurcs/WorkingGroup/assets/8349356/6f7522d2-309a-4a44-a870-58f23b90a2db) | Relatively same |
| `b` | ![Haworth-b](https://github.com/wurcs/WorkingGroup/assets/8349356/17e98587-5df2-458a-8846-68bead920c92) | ![Fischer-b](https://github.com/wurcs/WorkingGroup/assets/8349356/5eff0631-696b-4fbe-8ece-eb90162969a5) | Relatively opposite |
| `u` | ![Haworth-u](https://github.com/wurcs/WorkingGroup/assets/8349356/079e5dd0-e4c5-4057-9c04-bd01f7a0c2d3)<br>![Anom-ref](https://github.com/wurcs/WorkingGroup/assets/8349356/152d2239-c9f4-47a5-b681-8048f91ed773) | ![Fischer-u](https://github.com/wurcs/WorkingGroup/assets/8349356/775eb5f8-9580-4b4a-9fc2-6d5f09668872) | Absolutely upside (left) |
| `d` | ![Haworth-d](https://github.com/wurcs/WorkingGroup/assets/8349356/29f8b327-3ada-48c1-b158-9387c8000f6b)<br>![Anom-ref](https://github.com/wurcs/WorkingGroup/assets/8349356/152d2239-c9f4-47a5-b681-8048f91ed773) | ![Fischer-d](https://github.com/wurcs/WorkingGroup/assets/8349356/93e3992e-af03-4240-afa7-3ee46eaa6e16) | Absolutely downside (right) |

*1: The structures around the anomeric center and around the anomeric reference atom are marked in red and blue, respectively.  


**Table 3** Anomeric symbols.

| Symbol | Anomer | Description |
| :---: | :--- | :--- |
| `a` | alpha |  |
| `b` | beta |  |
| `u` | up   | Left side in Fischer projection *1 |
| `d` | down | Right side in Fischer projection *1 |
| `x` | unknown |  |
| `o` | none | No anomeric center *2 |

*1: These are absolute representations and only used when the stereochemistry of the anomeric reference atom is not specified.  
*2: This is only used when anomer cannot be determined from SkeletonCode.

![Glc-or-Ido](https://github.com/wurcs/WorkingGroup/assets/8349356/f3722f59-181e-4711-87bd-08e75bec9d78)

**Fig. 2** An ambiguous monosaccharide which has unknown stereochemistry at anomeric reference atom.

While the structure must be represented using multiple notations in the other notations, e.g. β-D-gluculonic acid or α-L-idulonic acid in IUPAC notation, WURCS can represent this as a single **SkeletonCode** `a212xA` since the anomeric reference atom C-5 can be represented as `x` which is **CarbonDescriptor** representing an unknown chiral center.  
In this example, **AnomericSymbol** `u` is used to represent the absolute configuration of the anomer.
Thus the **BackboneCode** of this structure is represented as `a212xA-1u`.

## MAP
**MAP** is string representation of a modification including adjacent carbon(s) in backbone(s). We simply note here that asterisks `*` are used in the **MAP** string to indicate the adjacent carbons. When the modification type of a **MAP** is implied in **CarbonDescriptor** of the connected backbone carbon, the **MAP** must be omitted. Usually, hydrogens, hydroxyl groups, and carbonyl groups are omitted because these can be distinguished by the **CarbonDescriptors**.

**Table 4** Common substituents and the corresponding MAPs.

| Abbreviation | Substituent group | MAP |
| --- | --- | --- |
| -H  | Hydrogen | `*` (`H` is omited) |
| -OH | Hydroxyl | `*O` *1 |
| =O  | Carbonyl | `*=O` *1 |
| -O- | Ether    | `*O*` *1 |
| -N  | Primary amine | `*N` |
| -Me | *C*-linked methyl | `*C` |
| -OMe | *O*-Methyl | `*OC` |
| -Ac | *C*-linked acethyl | `*CC/2=O` |
| -OAc | *O*-Acethyl  | `*OCC/3=O` |
| -NAc | *N*-Acethyl  | `*NCC/3=O` |
| -NGc | *N*-Glycolyl | `*NCCO/3=O` |
| -P | Phosphate | `*OPO/3O/3=O` |
| -S | Sulfate   | `*OSO/3=O/3=O` |
| -Pyr | Pyruvate | `*OCCC/4=O/3=O` |
| -PC | Phosphocholine | `*OPOCCNC/7C/7C/3O/3=O` |
| -PEtn | Phosphoethanolamine | `*OPOCCN/3O/3=O` |
| -PPEtn | Diphosphoethanolamine | `*OPOPOCCN/5O/5=O/3O/3=O` |

*1: Hydoxyl, carbonyl and ether groups are omitted as default substituents of monosaccharide.

Divalent (or more multi-valent) substituent has multiple asterisks `*`. If these are not equivalent in the MAP, each `*` is numbered using the priority rule (described in detail in Appendix). The number is called **Star Index**. In other words for “equivalent”, it is that the MAPs generated by the traverse of modification substructures starting from the different asterisks become the same string. Therefore, the same **Star Index** is applied to these asterisks. Conversely, the not equivalent asterisks are distinguished by the **Star Index**.

On the other hand, the **MAP** must be generated only from atoms in the modification substructure. Because the **MAP** string should be able to represent the modification substructure by itself. Moreover, the same modification substructures should have the same **MAP** to ensure uniqueness. Therefore, **Star Index** must be determined uniquely by only atoms of modification substructure. Thus, the priority rules for asterisks are also defined.

For example, 2-aminoethanol (ethanolamine) having two linkages to backbone(s) on the oxygen and nitrogen atoms has two asterisks but there are two possible **MAPs** as illustrated in **Fig. 3**. Here, the start atom of the **MAP** is always `*1` because it has the highest priority of all asterisks and it is selected as the start node of the traverse for modification of the substructure. In this case, `*1OCCN*2` must be selected because “O” is prior than “N” in the rule.

![MAP1](https://github.com/wurcs/WorkingGroup/assets/8349356/9e13d4b8-86b9-4183-a225-c2c6a7eec79a)

**Fig. 3** 2-aminoethanol (ethanolamine) having two linkages to monosaccharide backbones.

### MAP symbols
In **MAP** string, several symbols are used to represent atom information in the chemical graph. These indicate structural information of atoms, backbone carbons, branch, cyclic, type of bond, stereochemical information of atoms or bonds, and aromatic atoms.

**Table 5** Symbols used in MAP.

| Symbol | Description |
| --- | --- |
| `H`, `C`, `O`, ... | Atom symbols. Any atom cannot be abbreviated as an atom group such as "Me" and "Et". |
| `*` (`*n`) | Indicates a backbone carbon in **MAP**. If multiple backbone carbons are contained in the **MAP** and these carbons are not equivalent, **StarIndex** is followed by `*`. |
| `/n` | Indicates a branching atom. The atom must have already appeared before in the **MAP**. `n` is an index number of the atom in **MAP**. |
| `$n` | Indicates an atom in a cyclic part. The atom must have already appeared before in the **MAP**. `n` is an index number of the atom in **MAP**. |
| `=`, `#` | Indicates double and triple bond, respectively. |
| `^R`, `^S`, `^X` | Indicates chiral information for the previous atom. "R" and "S" are based on CIP rules. "X" indicates unknown chirality. |
| `^E`, `^Z`, `^X` | Indicates geometrical isomerism for the double bond. "E" and "Z" are based on CIP rules. "X" indicates unknown "E" or "Z". |
| `(`, `)` | Indicates the start and end of an aromatic atom group, respectively. In this part, double bond `=` must be omitted. |

![image](https://github.com/wurcs/WorkingGroup/assets/8349356/f777b587-e12e-49ed-8170-0ba5c4329c46)

```
*OC^SCC^RO(CCCCCC$7)/5CCC$3/14=O
123  45  6 78910      13       16
               11      14
                12      15
```

**Fig. 4** Numbering for index numbers of atoms in large MAP.

## LIP/GLIP
Linkage information is composed of the following four components:

- **RES Index**: Index of RES, referring to the backbone index number.
- **Position**: Position of the connected Carbon in the Backbone.
- **Direction**: Direction symbol of Modification on the Backbone.
- **Star Index**: Index number of the connected Backbone carbon in the MAP.

Linkage position information is represented by arranging each unit as follows:

`<RES Index>` `<Position>` `<Direction>` `<Star Index>`

To distinguish each unit without delimiters, only alphabets are used for **RES Index** and **Direction**, and numbers and `?` are used for **Position** and **Star Index**.

### RES Index
**RES Index** is identifier of a backbone. A **RES Index** is an order number of the sequence. This is represented by alphabetical numbering methods, e.g. "1" is to be `a`, "2" is to be `b`, and so on. If the number of monosaccharide residues is more than "26", i.e. after lower cases reach `z`, upper cases are used to the next, e.g. "27" is to be `A`, and so on. If the number is more than "52", i.e. after reaching `Z`, lower cases are carried to the next highest digit, e.g. "53" is to be `aa`, and so on. The same hereinafter for each digit like a base "52".

- `a`: 1
- `b`: 2
- ...
- `z`: 26
- `A`: 27
- `B`: 28
- ...
- `Z`: 52
- `aa`: 53
- `ab`: 54
- ...

**RES Index** is used only in **GLIP**.

### Position
**Position** is a position of the connected carbon in the backbone. If the position is unknown, `?` is used instead of the number.

### Direction
**Direction** is a symbol representing the comparison of modifications that are connected to the same carbon of the backbone. These are used when the direction is not obvious from **CarbonDescriptor**. For example, **CarbonDescriptor** `M` means that three same “atoms” are attached to a terminal carbon but the three “modifications” which contain the atoms can be different. Thus, the direction of these modifications are not obvious and thereby must be distinguished.

The following are the symbols:
- `u`: Upside (uno) direction (absolute configuration)
- `d`: Downside (dos) direction (absolute configuration)
- `t`: Third (tres) direction (absolute configuration)
- `a`: Same side (relative configuration)
- `b`: Opposite side (relative configuration)
- `c`: Third direction (relative configuration)
- `x`: Unknown configuration
- `e`: Entgegen (trans) to the main chain carbon
- `z`: Zusammen (cis) to the main chain carbon
- `f`: Unknown geometrical isomerism
- `n`: Obvious from CarbonDescriptor

For a backbone carbon having sp3 orbital, **Directions** `u` and `d` are assigned to the left side and right side in the Fischer projection, respectively. For terminal carbons with three directions, the third one `t` must be specified. **CarbonDescriptors** `M` and `C` are terminal ones without obvious directions. For `M`, the remaining modification is defined as the lowest order in CIP rules. `C` indicates that the two same atoms and one different atom are connected to the backbone carbon. Therefore, the modification containing the different atoms is the remaining modification which has **Direction** `t` and the two same atoms have **Direction** `u` or `d`. If the chemical system is represented by relative configuration, relative **Directions** `a`, `b` and `c` are used. `a` is the same side and `b` is opposite to the reference modification and `c` is the remaining modification as well as the definition of `t` in the absolute system. **Direction** `x` means unknown configuration. These **Directions** are used for sp3 **CarbonDescriptor** `M`, `c`, and `C` at terminal carbon and `C` at non-terminal carbon.

For a backbone carbon with sp2 orbital, **Directions** `e` and `z` are used for the opposite side and the same side of the double bond from the main chain carbon, respectively. **Direction** `f` is used instead of `e` and `z` when the geometrical isomerism of the double bond is unknown. These are only used for sp2 **CarbonDescriptor** `N`.

![Direction1](https://github.com/wurcs/WorkingGroup/assets/8349356/d796d549-5dd6-45aa-9782-00ec08aa98df)

**Table 6** Directions for some carbon situations

| Position | Absolute | Relative | Double bond |
| --- | --- | --- | --- |
| Start  | ![Abs-start](https://github.com/wurcs/WorkingGroup/assets/8349356/82109696-251c-47a2-b0b1-625750110b1e)  | ![Rel-start](https://github.com/wurcs/WorkingGroup/assets/8349356/31dc315f-43ad-40b9-8648-72c05e8e9343) | ![db-start](https://github.com/wurcs/WorkingGroup/assets/8349356/75b8963d-cbba-4e6a-8ba7-6cc318dd6727) |
| Middle | ![Abs-middle](https://github.com/wurcs/WorkingGroup/assets/8349356/e1455b6a-ffe1-420f-85e9-4d7108bbaa9f) | ![Rel-middle](https://github.com/wurcs/WorkingGroup/assets/8349356/ebf483e9-c81b-47dd-9e33-d86106d102ff) |  |
| End    | ![Abs-end](https://github.com/wurcs/WorkingGroup/assets/8349356/520438d5-b054-4e07-860b-3c5dc9e635f5)    | ![Rel-end](https://github.com/wurcs/WorkingGroup/assets/8349356/ed0d01eb-30c4-4e5f-be4f-b9c9db9a82b3) | ![db-end](https://github.com/wurcs/WorkingGroup/assets/8349356/39e93515-a48f-4f2b-9cd4-d37e3fc9ed5c) |

The other **CarbonDescriptors** have obvious directions for each modification. Therefore, these **Directions** are usually omitted. However, when there is a **StarIndex** of the connected backbone carbon, the direction descriptor must be added as a separator between the backbone position and the **StarIndex**. **Direction** `n` is for this case.


### Star Index
**Star Index** is a position of the connected carbon in the modification. If the position is unknown, `?` is used instead of the number.
The position corresponds to the **Star Index** of the **MAP** and is omitted when the **Star Index** of the **MAP** is omitted. In other words, the position can not be omitted when one or more **Star Indices** are specified in the **MAP**.

When the **Star Index** can not be omitted and **Direction** is obvious from the **CarbonDescriptor**, **Direction** `n` is used for separating **Position** and **Star Index**.
