# WURCS compoments
## SkeletonCode
**SkeletonCode** is a string representation of backbone carbons including the adjacent atoms in modification. Each character of a **SkeletonCode** is called a **CarbonDescriptor**. The **SkeletonCode** is similar to the Extended Stereocode defined in MonosaccharideDB. The length of a **SkeletonCode** is the number of carbons in the backbone (e.g. a backbone with six **CarbonDesciptors** means a hexose). 

![SkeletonCode](https://github.com/wurcs/WorkingGroup/assets/8349356/1dde7ed6-8e75-4d1a-9adf-d28c76ecb1f8)

**Fig. 1**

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

**Anomeric Symbol** represents stereochemistry of anomeric center. α anomer is represented as symbol `a` and β anomer is represented as symbol `b`. These two anomers are designated according to the configurational relationship between the anomeric center and the anomeric reference atom, hence `a` and `b` are relative stereodescriptors. In WURCS 2.0, new symbols `u` and `d` are defined to represent absolute stereodescriptors. When an exocyclic atom (not hydrogen) connected to the anomeric center is on the left side in cyclic Fischer projection, the **Anomeric Symbol** is `u` (*u*pside in the Haworth representation). When the exocyclic atom is on the right side, the **Anomeric Symbol** is `d` (*d*ownside in the Haworth representation). **Table 3** shows these differences in detail. To ensure uniqueness in WURCS representation, these are used only when stereochemistry of anomeric center is specified and anomeric reference atom is not. When the stereochemistry of anomeric center is unknown, the **Anomeric Symbol** is `x`. `o` represents open chain form explicitly and is usually omitted. To ensure uniqueness in WURCS representation, `o` is used only if it is clearly an open chain form but the information can not be added to the **SkeletonCode**, e.g. any open chain monosaccharides `<Q>-?o`. These **Anomeric Symbols** are summarized in **Table 2**.

**Table 2** Anomeric symbols.

| Symbol | Anomer | Description |
| :---: | :--- | :--- |
| `a` | alpha |  |
| `b` | beta |  |
| `u` | up   | absolute representation |
| `d` | down | absolute representation |
| `x` | unknown |  |
| `o` | none | only when the anomeric center does not exist when the anomer is not represented in SkeletonCode |

**Table 3** Comparisons of Anomeric Symbols `a`, `b`, `u` and `d`, corresponding to monosaccharide structures represented by Haworth representation and Fischer projection, and the configurational relationships between the anomeric center and the anomeric reference atom in the Fischer projection.

| Symbol | Haworth representation*1 | Fischer projection*1 | Configurational relationship |
| :---: | :---: | :---: | :---: |
| `a` | ![Haworth-a](https://github.com/wurcs/WorkingGroup/assets/8349356/aebb4e8d-8af9-4c67-919f-1d359474565b) | ![Fischer-a](https://github.com/wurcs/WorkingGroup/assets/8349356/6f7522d2-309a-4a44-a870-58f23b90a2db) | Relatively same |
| `b` | ![Haworth-b](https://github.com/wurcs/WorkingGroup/assets/8349356/17e98587-5df2-458a-8846-68bead920c92) | ![Fischer-b](https://github.com/wurcs/WorkingGroup/assets/8349356/5eff0631-696b-4fbe-8ece-eb90162969a5) | Relatively opposite |
| `u` | ![Haworth-u](https://github.com/wurcs/WorkingGroup/assets/8349356/079e5dd0-e4c5-4057-9c04-bd01f7a0c2d3)<br>![Anom-ref](https://github.com/wurcs/WorkingGroup/assets/8349356/152d2239-c9f4-47a5-b681-8048f91ed773) | ![Fischer-u](https://github.com/wurcs/WorkingGroup/assets/8349356/775eb5f8-9580-4b4a-9fc2-6d5f09668872) | Absolutely upside (left) |
| `d` | ![Haworth-d](https://github.com/wurcs/WorkingGroup/assets/8349356/29f8b327-3ada-48c1-b158-9387c8000f6b)<br>![Anom-ref](https://github.com/wurcs/WorkingGroup/assets/8349356/152d2239-c9f4-47a5-b681-8048f91ed773) | ![Fischer-d](https://github.com/wurcs/WorkingGroup/assets/8349356/93e3992e-af03-4240-afa7-3ee46eaa6e16) | Absolutely downside (right) |

*1: The structures around the anomeric center and around the anomeric reference atom are marked in red and blue, respectively.  

## MAP

# Appendix
## List of CarbonDescriptor