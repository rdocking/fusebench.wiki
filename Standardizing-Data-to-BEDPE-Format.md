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


## Assumptions and issues specific to fusion detection tools
### Fusioncatcher
### EricScript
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
