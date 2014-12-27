### VCF
Pilon variant output is stored in a file named pilon.vcf by default (if --output is specified, the file will be named <output>.vcf).

Calls are classified by small number VCF FILTER tags:

Filter Tag	Description
PASS	A passing call, either reference confirmation or difference
Amb	Ambiguous; significant evidence for more than one allele at this position. Meant for haploid genomes, this filter tag is suppressed by the --diploid argument
LowCov	Valid read coverage less than the threshold controlled by the --mindepth argument
Del	Provides pileup information for loci which were removed by a variation in another line; this gives a sense of what was going on at that locus if the larger variation were not called
 

Block substitutions resulting from local reassembly of suspicious regions are represented by VCF Structural Variant records.  Pilon assigns SVTYPE=INS if the variant contains more bases than the reference region, otherwise SVTYPE=DEL.

Pilon includes many computed values in the VCF INFO field; here is an example along with a description of the values:

DP=38;TD=55;BQ=25;MQ=19;QD=2;BC=0,22,2,14;QP=0,72,1,27;PC=958;IC=0;DC=0;XC=0;AC=1;AF=0.27
Example	Description
DP=38	Depth of valid reads in pileup (not invalid pair; not softclipped)
TD=144	Total Depth, including reads excluded from pileups
BQ=25	Mean base base quality in pileup
MQ=19	Mean mapping quality in pileup
QD=2	Quality by depth; meant to give a sense of how confident the base call is. Don't read too much into this number.
BC=0,22,2,14	Base count in pileups (order A,C,G,T)
QP=0,72,1,27	Percentage of weighted evidence for each base (order A,C,G,T)
PC=958	Physical coverage of valid pairs crossing this locus
IC=0	Number of reads in pileup calling an insertion at this locus
DC=0	Number of reads in pileup calling a deletion at this locus
XC=0	Number of reads in pileup soft-clipped at this locus
AC=1	Alternate allele count, as defined in VCF spec (0=reference call, 1=heterozygous/ambiguous, 2=alternate call)
AF=0.27	Fraction of evidence in support of alternate allele
Click the link below for a primer on VCF file output format.

Variant Call Format 4.1 at the 1000 Genomes Project

### Changes

### Tracks