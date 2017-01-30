### _qmethod_, an R package to analyse Q methodology data

Q is a methodology to study the distinct perspectives existing within a group, on a topic of interest.
It is used across social, health and environmental studies. See further about the method in [http://qmethod.org/about](http://qmethod.org/about). See [an example of what you can do with this package](https://github.com/aiorazabala/qmethod/wiki/Sample-plot-of-Q-data).


### Overview

This package performs the analysis of Q methodology data using principal components analysis and varimax rotation (replaceable by other rotations). See a [graphical interface (beta)](https://github.com/aiorazabala/qmethod/wiki/Graphical-user-interface-for-qmethod-(beta)).

_(From the package reference manual)_

> The following steps of the analysis correspond to separate functions: factor loadings for Q-sorts, automatic flagging of Q-sorts (manual flagging is optional), z-scores and factor scores for statements, distinguishing and consensus statements, and general characteristics of the factors. 
> The function _qmethod_ wraps them all.

> The functions for each step may be used separately for advanced analysis, for example, for manual flagging. 
> The package includes a function to import data from PQMethod software, to export plain text data for interpretation in two flavours, and to print and plot Q method results.


### Resources

* The [package in CRAN, the R repository](http://cran.r-project.org/web/packages/qmethod/index.html)
* The latest code of the package is on [this Github site](https://github.com/aiorazabala/qmethod)
* The [package reference manual](http://cran.r-project.org/web/packages/qmethod/qmethod.pdf)
* An introduction to the package, usage, and validation in [Zabala (2014)](http://journal.r-project.org/archive/2014-2/zabala.pdf)
* A [cookbook of _qmethod_](https://github.com/aiorazabala/qmethod/wiki/Cookbook)
* Suggested best practices in [data management](data-management) for Q studies
* For those not familiar with R, see a [simple (beta) visual interface](https://github.com/aiorazabala/qmethod/wiki/Graphical-user-interface-for-qmethod-(beta)) to use either online (without installation) or offline

### Q data visualization

This is an example of the capabilities of the package. The plot below allows the viewer to quickly identify which are the most distinguishing statements (at the top, e.g. statements 16 and 33) and which are of consensus (at the bottom, e.g. statements 20 and 17). It shows, all in one: the z-scores for each statement and factor, the statements of consensus, the statements over which factors disagree most, and the distinguishing statements for each factor.

![](http://aiorazabala.net/wp-content/uploads/2017/01/qplot.png)

Distinguishing statements are those which z-score is significantly different across factors, in other words, those statements which markers in the plot are very separated. A statement can distinguish all factors, where all markers are very separated (e.g. statement 33) or it can distinguish one factor from the rest (e.g. the marker for statement 16 in factor 3 is very separated from the markers of the other two factors, which cluster together on the left hand side). See the sample code for this image [here](https://github.com/aiorazabala/qmethod/wiki/Sample-code-for-Q-plot).


### Development

The package has been created by [Aiora Zabala](http://www.landecon.cam.ac.uk/directory/aiora-zabala), and is now maintained by Aiora and [Max Held](http://www.maxheld.de/). 
To contribute, read our [guidelines](https://github.com/aiorazabala/qmethod/blob/master/CONTRIBUTING.md) or post your suggestions on the [issue tracker](https://github.com/aiorazabala/qmethod/issues).