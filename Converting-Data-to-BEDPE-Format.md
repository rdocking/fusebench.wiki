# BEDPE Notes

## Overview
Notes from our discussions on the BEDPE format we're aiming for as a common representation:
In order to present paired-coordinate observations (such as gene fusions)in a standard way we choose the BEDPE format as described by [bedtools](http://bedtools.readthedocs.io/en/latest/content/general-usage.html).

Given that certain fields mapping to BEDPE are either not consistently reported across formats, or may otherwise report data in a way that does not cleanly map into the BEDPE categories, we have defined some general grey areas / exceptions:
* If a tool defines a score or quality-metric, that should be included as-is in the score field
* If there is no 'score' defined, fill with '0' for 'missing'
* Similarly, if there is an obvious 'name', use that. If not, either leave blank or fill with a simple fusion string: "GENE1-GENE2"
* If tools only define a single breakpoint for each side of the fusion, the coordinates used in the BEDPE file should indicate that breakpoint using (preferably) a single base where the breakpoint occurs - see PAVfinder output for a representative example
* For each feature associated with the first or second encountered gene (such as `chrom1`/`chrom2` or  `strand1`/`strand2`), if a fusion-finding output file fails to specify *first* or *second* event, we will just assign the first reported genes to 1, and the second reported genes to 2.
* For all additional columns not mapping to a standard BEDPE category, the columns should be appended to our BEDPE file in the order in which they appear in the original format from left to right
* Unless otherwise specified by the input format, all start coordinates from the input format are assumed to be 0 based (i.e. the first base is at position 0) and all end coordinates are assumed to be 1 based


## Assumptions and issues specific to fusion detection tools
### FusionCatcher
A description of FusionCatcher's report of gene fusions can be found at the [FusionCatcher GitHub page](https://github.com/ndaniel/fusioncatcher/blob/master/doc/manual.md#62---output-data-output-data). Gene fusions are reported in a tab delimited file labeled `final-list_candidate_fusion_genes.txt`. No scoring information is provided. Both start and end coordinates of gene fusions are 1 based.

### EricScript
A description of EricScript's output can be found on the [EricScript Google Site](https://sites.google.com/site/bioericscript/getting-started). No indexing information for the start and end coordinates is provided there. The score reported is an aggregate score of 3 measures devised by the authors of EricScript (Benelli et al, 2012). It is an AdaBoost classifier trained on sythetic data. More information can be found in the associated publication [here](https://academic.oup.com/bioinformatics/article/28/24/3232/247436/Discovering-chimeric-transcripts-in-paired-end-RNA#83406356).

### SOAPfuse
A description of SOAPfuse's output can be found on the [SOAPfuse SourceForge Wiki](https://sourceforge.net/p/soapfuse/wiki/Output_Files/). No indexing information for the start and end coordinates is provided there. There is no score measure, yet read count information regarding spanning and junctions could possibly used in developing a score in the future. For more information see the [SOAPfuse Section](http://soap.genomics.org.cn/soapfuse.html) of the SOAP website.

### FusionMap
A description of FusionMap's Output can be found on the [FusionMap Array Suite Wiki](http://www.arrayserver.com/wiki/index.php?title=Fusion_SE_report). No indexing information for the start and end coordinates is provided there. No score is specified, but a score could possibly be derived from count information provided in the output. For more information see the associated publication [here](https://www.ncbi.nlm.nih.gov/pubmed/21593131).

### deFuse
A descriptioin of deFuse's output can be found on [deFuse Bitbucket](https://bitbucket.org/dranew/defuse). No indexing information for the start and end coordinates is provided there (assumed 0). No score is specified other than a splice_score.
### Infusion
### Jaffa
### STAR-Fusion
A description of STAR-Fusion's output can be found on the [STAR-Fusion GitHub Wiki](https://github.com/STAR-Fusion/STAR-Fusion/wiki#output-from-star-fusion). No indexing information for the start and end coordinates is provided there. No score is specified, but the `FFPM`(Fusions Found Per Million) score could be used as a significance/quality cutoff for found fusions. The format is tabular and newline terminated, and it may make sense to include it.

### Infusion
### PRADA
A description of PRADA's output can be found in the documentation here: [PRADA](http://bioinformatics.mdanderson.org/main/PRADA:Overview). No indexing information for the start and end coordinates is provided there (assumed 0). Multiple fusions with different breakpoints involving the same genes were present in some of the 'Junction' cells. In these cases data was reorganized such that each unique breakpoint for a set of genes occurred per line. Strand format was changed from -1 and +1 to "-" and "+". No score is specified other than a BitScore for homology.

## Assumptions and issues specific to database reports of gene fusions
### COSMIC

Some issues: 

Cosmic flat file conversion
- No genomic co-ordinate information but about a third of the 80,000 had HGVS notation of the fusion
- Implemented in R and ended up having to loop per row and query the Ensembl API to convert HGVS rna notation into
genomic co-ordinates.
- No versions of transcripts means a genomic co-ordinate per version was returned from the API, a quick look seems like the first returned is the most recent version, but haven't explicitly converted that. 
- Ended up being very slow because a vectorised approach wasn't discovered. 
### CIViC
### ChimerDB
The ChimerDB, ChimerSeq, and ChimerPub data was downloaded at [ChimerDB](http://203.255.191.229:8080/chimerdbv31/mdownload.cdb). Information on fields from this download are similar, but not the same as the fields described for the GUI at [ChimerDB Help](http://203.255.191.229:8080/chimerdbv31/mhelp.cdb). No indexing information for the start and end coordinates is provided there (assumed 0). No score information was found in ChimerSeq. The score from ChimerPub relates to confidence in text-mined fused gene sentence sets. ChimerPub is missing most of the bedpe fields as it is mainly text-mining based annotation from PubMed.


### Pancreatic Cancer Action Network (PanCan)
No formal description of the database format was available on the [Tumor Fusion Gene Data Portal website](https://bmsr.usc.edu/software/targetgene/). However, there is some information on scoring used, and the centrality score, a measure of functional damage of a given gene fusion, was reported in our converted BEDPE `score` column. For more information on the centrality score see [TARGETgene software](https://bmsr.usc.edu/software/targetgene/) framework and the [Tumor Fusion Gene Data Portal help section](https://bmsr.usc.edu/software/targetgene/). 

Some issues:
- Data is tabular and formatted with carriage returns other than newlines, an issue for parsing downstream.
