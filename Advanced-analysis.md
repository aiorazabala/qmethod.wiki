The function `qmethod()` runs the full analysis with the default loadings obtained from Principal Components Analysis and with automatic flagging.

To run more advanced analysis and assess the results at each step, the analysis may be done function by function.

#### Manual manipulation of Q-sort loadings and/or manual flagging

```{r}
#-------------------------------------------------------------
# 1. Load your data and the required libraries
data(lipset) # sample data
library(qmethod)
library(psych) # required to calculate the loadings

#-------------------------------------------------------------
# 2. Calculate Q-sort factor loadings
loa <- as.data.frame(unclass(principal(lipset[[1]], 
                                       nfactors = 3, 
                                       rotate = "varimax")$loadings))
loa # Inspect the loadings

  # Invert the loadings if necessary
loa[1] <- -loa[1] # This example inverts the sign of the first factor 
                  # replace 1 with the number of the factor to invert

#-------------------------------------------------------------
# 3. Flagging (either a) or b) )
#- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# 3.a) Calculate automatic flagging and then modify any of the flags
flagged <- qflag(loa = loa, nstat = 33)
flagged # Inspect the automatic flags
  # Modify flags
flagged["FR9", 3] <- FALSE # This example eliminates the flag 
                           # for Q-sort FR9 in factor 3
```
*Note: for a better inspection of flags, see how to print the loadings next to the flags [here](https://github.com/aiorazabala/qmethod/wiki/Cookbook#8-explore-the-factor-loadings)

```{r}
#- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# 3.b) Generate a completely new matrix of flags
flags1 <- c(FALSE, FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALSE, FALSE)
flags2 <- c(TRUE, TRUE, FALSE, FALSE, FALSE, FALSE, FALSE, TRUE, FALSE)
flags3 <- c(FALSE, FALSE, FALSE, FALSE, FALSE, TRUE, TRUE, FALSE, FALSE)
flagged <- data.frame(flags1, flags2, flags3)

#-------------------------------------------------------------
# 4. Run Q analysis with the modified loadings and/or flags
nfactors <- 3
results <- qzscores(lipset[[1]], 
                  nfactors = nfactors, 
                  forced = TRUE,
                  flagged = flagged, # modified flags in object 'flagged'
                  loa = loa) # modified loadings in object 'loa'
results
#-------------------------------------------------------------
# 5. Calculate distinguishing and consensus statements
results[[8]] <- qdc(lipset[[1]], 
                  nfactors = nfactors, 
                  zsc=results[[5]], 
                  sed=as.data.frame(results[[7]][[3]]))
names(results)[8] <- "qdc"
results
```
