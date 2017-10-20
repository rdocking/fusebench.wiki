# BEDPE Notes

Notes from our discussions on the BEDPE format we're aiming for as a common representation:

- We are using the BEDPE format as described by [bedtools](http://bedtools.readthedocs.io/en/latest/content/general-usage.html)
- Grey areas / exceptions include...
    - If a tool defines a score or quality-metric, that should be included as-is in the score field
    - If there is no 'score' defined, fill with '0' for 'missing'
    - Similarly, if there is an obvious 'name', use that. If not, either leave blank or fill with a simple fusion string: "GENE1-GENE2"
    - If tools only define a single breakpoint for each side of the fusion, the coordinates used in the BEDPE file should indicate that breakpoint using (preferably) a single base where the breakpoint occurs - see PAVfinder output for a representative example

## Other Conventions with converting to BEDPE format
For each feature associated with the first or second encountered gene (such as `chrom1`/`chrom2` or  `strand1`/`strand2`), if a fusion-finding output file fails to specify *first* or *second*, we will just assign the first reported genes to 1, and the second reported genes to 2.
