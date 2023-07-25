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
A **CarbonDescriptor** represents the condition of connectivity and stereochemistry on a backbone carbon. In particular, we defined a classification method to represent the condition of (potential) carbonyl groups in **CarbonDescriptor** manner. This resulted in definitions to the **CarbonDescriptor** list (described in detail in [Appendix](Appendix/List-of-CarbonDescriptor)).
Our classification was performed based on the following terms: (1) whether it is a backbone carbon of a monosaccharide, (2) the position of the backbone carbon, (3) whether the backbone carbon has hydrogen(s), (4) connectivity between the backbone carbon and the neighboring atoms, (5) stereochemistry and geometrical isomerism of backbone carbons connected by double bond, (6) whether the backbone carbon is anomeric.
Details regarding this classification are described in the Appendix.  Table 3.2-1 lists the common CarbonDescriptors defined in WURCS 2.0 as a result of this classification.

## Anomeric Information
## MAP

# Appendix
## List of CarbonDescriptor