### _qmethod_, an R package to analyse Q methodology data

Q is a methodology to study the distinct perspectives existing within a group, on a topic of interest.
It is used across social, health, and environmental studies. See further about the method in [http://qmethod.org/about](http://qmethod.org/about).


### Overview

This package performs the analysis of Q methodology data using principal components analysis and varimax rotation (replaceable by other rotations). See a [graphical interface (beta)](https://github.com/aiorazabala/qmethod/wiki/Graphical-user-interface-for-qmethod-(beta)).

_(From the reference manual)_

> The following steps of the analysis correspond to separate functions: factor loadings for Q-sorts, automatic flagging of Q-sorts (manual flagging is optional), z-scores and factor scores for statements, distinguishing and consensus statements, and general characteristics of the factors. 
> The function _qmethod_ wraps them all.

> The functions for each step may be used separately for advanced analysis, for example, for manual flagging. 
> The package includes a function to import data from PQMethod software, to export plain text data for interpretation in two flavours, and to print and plot Q method results.


### Resources

* The [package in CRAN, the R repository](http://cran.r-project.org/web/packages/qmethod/index.html)
* The latest code of the package is on [this Github site](https://github.com/aiorazabala/qmethod)
* The [package reference manual](http://cran.r-project.org/web/packages/qmethod/qmethod.pdf)
* An introduction to the package, usage, and validation: [Zabala, A., Accepted. _qmethod: a package to analyse human perspectives using Q methodology_. **The R Journal**](http://journal.r-project.org/archive/accepted/zabala.pdf)
* A [cookbook of _qmethod_ in progress](https://github.com/aiorazabala/qmethod/wiki/Cookbook-for-qmethod-(draft))
* Suggested best practices in [data management](data-management) for Q studies
* For those not familiar with R, see a [simple (beta) visual interface](https://github.com/aiorazabala/qmethod/wiki/Graphical-user-interface-for-qmethod-(beta)) to use either online (without installation) or offline

![](http://az296.user.srcf.net/qmethod/1boxplot_orig.png)


### Development

The package has been developed by [Aiora Zabala](https://www.landecon.cam.ac.uk/directory/aiora-zabala), now with contributions by [Maximilian Held](http://www.maxheld.de/). 
Further contributions are most welcome. 
Please send us your questions or suggestions [by email](mailto:aiora.zabala@gmail.com) or post them on the [issue tracker](https://github.com/aiorazabala/qmethod/issues).