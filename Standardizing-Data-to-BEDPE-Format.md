# BEDPE Notes

## Overview
Notes from our discussions on the BEDPE format we're aiming for as a common representation:
In order to present paired-coordinate observations (such as gene fusions)in a standard way we choose the BEDPE format as described by [bedtools](http://bedtools.readthedocs.io/en/latest/content/general-usage.html).

Given that certain fields mapping to BEDPE are either not consistently reported across formats, or may otherwise report data in a way that does not cleanly map into the BEDPE categories, we have defined some general grey areas / exceptions:

    - If a tool defines a score or quality-metric, that should be included as-is in the score field
    - If there is no 'score' defined, fill with '0' for 'missing'
    - Similarly, if there is an obvious 'name', use that. If not, either leave blank or fill with a simple fusion string: "GENE1-GENE2"
    - If tools only define a single breakpoint for each side of the fusion, the coordinates used in the BEDPE file should indicate that breakpoint using (preferably) a single base where the breakpoint occurs - see PAVfinder output for a representative example
    - For each feature associated with the first or second encountered gene (such as `chrom1`/`chrom2` or  `strand1`/`strand2`), if a fusion-finding output file fails to specify *first* or *second* event, we will just assign the first reported genes to 1, and the second reported genes to 2.
    - For all additional columns not mapping to a standard BEDPE category, the columns should be appended to our BEDPE file in the order in which they appear in the original format from left to right
    - Unless otherwise specified by the input format, all start coordinates from the input format are assumed to be 0 based (i.e. the first base is at position 0) and all end coordinates are assumed to be 1 based


## Assumptions and issues specific to fusion detection tools
### FusionCatcher
A description of FusionCatcher's report of gene fusions can be found at the [FusionCatcher GitHub page](https://github.com/ndaniel/fusioncatcher/blob/master/doc/manual.md#62---output-data-output-data). Gene fusions are reported in a tab delimited file labeled `final-list_candidate_fusion_genes.txt`. No scoring information was provided. Both start and end coordinates of gene fusions are 1 based.

### EricScript
A description of EricScript's output can be found on the [EricScript Google Site](https://sites.google.com/site/bioericscript/getting-started). No indexing information for the start and end coordinates are provided here. The score reported is an aggregate score of 3 measures devised by the authors of EricScript (Benelli et al, 2012). It is an AdaBoost classifier trained on sythetic data. More information can be found in the associated publication [here](https://academic.oup.com/bioinformatics/article/28/24/3232/247436/Discovering-chimeric-transcripts-in-paired-end-RNA#83406356).
### SOAPfuse
### FusionMap
### Defuse
### Infusion
### Jaffa
### StarFusion
### Infusion
### Prada


## Assumptions and issues specific to database reports of gene fusions
### COSMIC
### CIViC
### ChimerDB
### Pancreatic Cancer Action Network (PanCan)
