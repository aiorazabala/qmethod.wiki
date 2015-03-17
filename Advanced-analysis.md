The function `qmethod()` runs the full analysis with the default loadings obtained from Principal Components Analysis and with automatic flagging.

To run more advanced analysis and assess the results at each step, the analysis may be done function by function.

#### Manual manipulation of Q-sort loadings and/or manual flagging
The following is sample code to run the analysis step-by-step. To adapt to your data, replace `lipset[[1]]` with your dataset, and adjust the value of `nfactors` where necessary.
##### 1. Load your data and the required libraries
```{r}
data(lipset) # sample data
library(qmethod)
library(psych) # required to calculate the loadings
```
##### 2. Calculate (and manipulate) Q-sort factor loadings
```{r}
mloa <- as.data.frame(unclass(principal(lipset[[1]], 
                                       nfactors = 3, 
                                       rotate = "varimax")$loadings))
mloa # Inspect the loadings
# Invert the loadings if necessary:
mloa[1] <- -mloa[1] # This example inverts the sign of the first factor 
                  # replace 1 with the number of the factor to invert
```
##### 3. Manual flagging (either a. or b.)
###### 3.a. Calculate automatic flagging and then modify any of the flags
*Note: for an easier inspection of flags, see how to print the loadings next to the flags [here](https://github.com/aiorazabala/qmethod/wiki/Cookbook#8-explore-the-factor-loadings).
```{r}
mflagged <- qflag(loa = mloa, nstat = 33) # Automatic flagging
mflagged # Inspect the automatic flags
# Modify flags:
mflagged["FR9", 3] <- FALSE # This example eliminates the flag 
                           # for Q-sort FR9 in factor 3
```

###### 3.b. Generate a completely new set of flags
```{r}
# Create a vector of flags for each factor
# ('TRUE' for flagged Q-sorts):
flags1 <- c(FALSE, FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALSE, FALSE)
flags2 <- c(TRUE, TRUE, FALSE, FALSE, FALSE, FALSE, FALSE, TRUE, FALSE)
flags3 <- c(FALSE, FALSE, FALSE, FALSE, FALSE, TRUE, TRUE, FALSE, FALSE)
# Bind the vectors together:
mflagged <- data.frame(flags1, flags2, flags3)
# Set the Q-sort names (not necessary, but useful):
rownames(mflagged) <- rownames(mloa)
```
##### 4. Run Q analysis with the modified loadings and/or flags
```{r}
nfactors <- 3 # The number of factors to extract and rotate
results <- qzscores(lipset[[1]], 
                  nfactors = nfactors, 
                  forced   = TRUE,
                  flagged  = mflagged, # modified flags in object 'mflagged'
                  loa      = mloa) # modified loadings in object 'mloa'
results # See your results
```

##### 5. Calculate distinguishing and consensus statements
```{r}
results[[8]] <- qdc(lipset[[1]], 
                  nfactors = nfactors, 
                  zsc      = results[[5]], 
                  sed      = as.data.frame(results[[7]][[3]]))
names(results)[8] <- "qdc"
results # See your results
```
