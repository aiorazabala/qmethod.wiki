```r 
data(lipset)

results <- qmethod(lipset[[1]], nfactors = 3, rotation = "varimax")

title <- "Q method z-scores, 'lipset' dataset.
Filled symbols indicate distinguishing statements.
Statements ordered from most distinguising (top) to most consensus (bottom)"

subtitle <- paste0("Three factors, PCA, varimax. Printed on ",
                   Sys.Date())

# Plot into a PNG file
png("qplot.png", 700, 600, family="Open Sans")
plot(results, main = title, sub = "", 
     colours = c("#e41a1c",  "#377eb8", "#4daf4a"), 
     xlim=c(-2.2, 2.2), cex=1.1, cex.axis=0.8, 
     leg.pos="bottomleft")
dev.off()
```