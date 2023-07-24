# WURCS notations
### WURCS format
WURCS=`<Version>`/`<Unit Count>`/`<UniqueRES List>`/`<RES Sequence>`/`<LIN List>`

The format starts with `WURCS=` and is followed by the sections Version, Unit Count, UniqueRES List, RES Sequence, and LIN List, separated by forward slashes `/`. Version is the WURCS version (currently 2.0), Unit Count is the section which contains the number of UniqueRESs, RESs, and LINs, UniqueRES List is the section in which UniqueRESs are listed, RES Sequence is the section which uniquely lists the RESs in order, and LIN List is the section in which LINs are listed.  Here, UniqueRES is a string representing every unique monosaccharide contained in the glycan, RES is an index number of the UniqueRES in UniqueRES List representing each monosaccharide residue, and LIN is a string representing linkage information between two or more different RESs. Components of these sections are ordered according to a sorting algorithm.

Each section in WURCS 2.0 is also composed their components.  
The Version section describes the current WURCS version as follows:

`<Version>`: `2.0` (current version)

The Unit Count section is as composed of UniqueRES Count, RES Count and LIN Count, in order separated by commas “,” as follows:

`<Unit Count>`: `<UniqueRES Count>`,`<RES Count>`,`<LIN Count>`

They represent the number of UniqueRESs, RESs and LINs, respectively, in the representative glycan.  However, there may be the case when the number of linkages is uncertain.  Therefore, if the glycan potentially contains uncertain linkages, Uncertain LIN Count is used instead as follows:

`<Uncertain LIN Count>`: `<LIN Count>` `+`

For Uncertain LIN Count, plus `+` is added after the LIN Count, where LIN Count indicates the number of known linkages.  Here, plus `+` indicates that there may potentially be more than LIN Count linkages.  
The UniqueRES List section is composed of one or more UniqueRESs with no separator as follws:

`<UniqueRES List>`: `<UniqueRES #1>` `<UniqueRES #2>` ... `<UniqueRES #n>`

