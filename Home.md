![Pilon](http://s3.amazonaws.com/pilon/pilon_logo.png)

### Overview

Pilon is a software tool which can be used to:
* Automatically improve draft assemblies
* Find variation among strains, including large event detection

Pilon requires as input a FASTA file of the genome along with one or more BAM files of reads aligned to the input FASTA file. Pilon uses read alignment analysis to identify inconsistencies between the input genome and the evidence in the reads.  It then attempts to make improvements to the input genome, including:

* Single base differences
* Small indels
* Larger indel or block substitution events
* Gap filling
* Identification of local misassemblies, including optional opening of new gaps

Pilon then outputs a FASTA file containing an improved representation of the genome from the read data and an optional VCF file detailing variation seen between the read data and the input genome.  

To aid manual inspection and improvement by an analyst, Pilon can optionally produce tracks that can be displayed in genome viewers such as IGV and GenomeView, and it reports other events (such as possible large collapsed repeat regions) in its standard output.

### Documentation

Pilon's documentation:
* [Requirements & Usage](https://github.com/broadinstitute/pilon/wiki/Requirements-&-Usage)
* [Output File Descriptions](https://github.com/broadinstitute/pilon/wiki/Output-File-Descriptions)
* [Standard output description](https://github.com/broadinstitute/pilon/wiki/Standard-Output)
* [Methods of Operation](https://github.com/broadinstitute/pilon/wiki/Methods-of-Operation)

### License & Distribution

Binary and source releases can be found at <https://github.com/broadinstitute/pilon/releases>

Pilon is free software: you can redistribute it and/or modify it 
under the terms of the [GNU General Public LIcense version 2](http://www.gnu.org/licenses/gpl-2.0.html)
as published by the Free Software Foundation.

Pilon is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

Pilon source and documentation are Copyright 2012-2014 Broad Institute.

### Mailing List

For announcements, questions, discussion, problem reports, etc., subscribe to the group [pilon-users@broadinstitute.org](https://groups.google.com/a/broadinstitute.org/forum/?hl=en&fromgroups#!forum/pilon-users). If you don't have a google account, you can subscribe by sending mail to [pilon-users+subscribe@broadinstitute.org](mailto:pilon-users+subscribe@broadinstitute.org).

### Citation

If you use Pilon for published work, please cite the Pilon paper in PloS ONE: <http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0112963>

**Citation:** 
Bruce J. Walker, Thomas Abeel, Terrance Shea, Margaret Priest, Amr Abouelliel, Sharadha Sakthikumar, Christina A. Cuomo, Qiandong Zeng, Jennifer Wortman, Sarah K. Young, Ashlee M. Earl (2014) Pilon: An Integrated Tool for Comprehensive Microbial Variant Detection and Genome Assembly Improvement. PLoS ONE 9(11): e112963. doi:10.1371/journal.pone.0112963
