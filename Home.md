Welcome to the wiki of _qmethod_, an R package to analyse Q methodology data

Q is a methodology to study the distinct perspectives existing within a group on a topic of interest.
It is used across social, health, and environmental studies. See the references below for more details
about the methodology. See further in [http://qmethod.org/about](http://qmethod.org/about)

## Overview of the qmethod package.
This package performs the analysis of Q methodology data using principal components analysis, varimax rotation (replaceable by other rotations allowed in principal), and automatic flagging.

Here is a cookbook in progress.

The following steps of the analysis correspond to separate functions: factor loadings for Q-sorts, automatic flagging of Q-sorts (manual flagging is optional), z-scores and rounded scores for statements, distinguishing and consensus statements, and general characteristics of the factors. The function qmethod wraps them all.

The functions for each step may be used separately for advanced analysis, for example, for manual flagging (see details in qzscores).

The package includes a function to import data from PQMethod software, to export plain text data for interpretation in two flavours, and to print and plot Q method results.

See the [package reference manual in CRAN, the R repository](http://cran.r-project.org/web/packages/qmethod/qmethod.pdf).