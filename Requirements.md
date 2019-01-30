PRSCalc was developed by using **python3**, **R** and correlated libraries.
Please be sure all the software requirements are satisfied before using the tool.

The latest release of **python** (3.7.2) is available [here](https://www.python.org/downloads/release/python-372/) <br>
The latest release of **R** (3.5.2) is available [here](https://cran.ma.imperial.ac.uk).

Once installed, please import the following **R** packages: <br>
* ** ggplot2 ** --> `install.packages("ggplot2")`
* ** optparse ** --> `install.packages("optparse")`
* ** biomaRt **
```
  if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")
  BiocManager::install("biomaRt", version = "3.8")
```
* ** reshape2 ** --> `install.packages("reshape2")`
