## Preparation of the input data

Before running the analysis, please perform a quality check on your input data.

### GWAS association file
PRSCalc accepts any tab delimited file that respect the [PRSice2](https://choishingwan.github.io/PRSice/step_by_step/) format:

| SNP      | CHR |  BP  | A1  | A2  | OR  | SE  | P |
| ---------| ----|------|-----|-----|-----|-----|---|
| rs3094315| 1   | 752566 | A | G | 0.9912 |  0.0229 | 0.7009 |
| rs3131972      | 1       | 752721 | A | G | 1.007 |  0.0228 | 0.769 |

A good resource for downloading GWAS association data is [GWAS catalog](https://www.ebi.ac.uk/gwas/). PRSCalc provides a script for converting the GWAS association data (downloaded from GWAS catalog) into PRSice2 format.

The conversion process can be started by running:<br>
`Rscript scripts/create_assoc.R --gwas <GWAS_assoc_file> --dir <directory where to save the converted table>` <br>
The converted file will acquire **prsice.assoc** extension and is ready-to-use.

### VCF file
PRSCalc accepts any VCF file that respect the **4.0+** format (earlier version have not been tested). The file can be both gzipped or in a plain text format.

## Example data
PRSCalc provides two example files for a dry run:
#### test_data/sample.vcf.gz
VCF file downloaded from the [TCGA database](https://portal.gdc.cancer.gov). It's referred to an **healthy woman** (control group for the BRCA-US project).
#### src/breast_cancer.prsice.assoc
GWAS association file extracted from the [GWAS catalog](https://www.ebi.ac.uk/gwas/) for the breast carcinoma and converted in the PRSice format. It integrates a total of 77 studies, for a total of **1,414** associated mutations.

# Running the analysis

Once all the input data are ready, we can easily start the analysis.
- For running the _manual_ calculation: <br>
`python PRSCalc.py --vcf <vcf file to analyse> --gwas <gwas association file> --mode manual`<br>
using the example data: <br>
`python PRSCalc.py --vcf test_data/sample.vcf.gz --gwas src/breast_cancer.prsice.assoc --mode manual`

- For the _prsice_ analysis:
`python PRSCalc.py --vcf <vcf file to analyse> --gwas <gwas association file> --mode prsice`<br>
using the example data: <br>
`python PRSCalc.py --vcf test_data/sample.vcf.gz --gwas src/breast_cancer.prsice.assoc --mode prsice`

For a detailed explanation of the differences between _manual_ and _prsice_, please refer to the [Home](https://github.com/wynstep/PRSCalc/wiki)