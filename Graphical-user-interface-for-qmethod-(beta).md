For those users not familiar with R, there is a graphical user interface (GUI) that can be used either online (without any installation required) or offline.

![](http://az296.user.srcf.net/qmethod/gui.png)

Please note that the GUI has limitations with respect to the full package (See 'Technical notes' in the GUI). Many of the additional functions and arguments for advanced Q analysis are not available in the GUI.
### [Go to online version](https://azabala.shinyapps.io/qmethod-gui/)
### Install the offline version
Choose any of these two options to install the GUI on your computer:
***
#### A. Copy and paste the following code in the R console
```{r}
source('http://people.ds.cam.ac.uk/az296/qmethod-gui/qmethod-gui-install.R')
```
The graphical interface will open in your web browser.

<sup>This code does the following: it creates a folder named ```qmethod-gui```, downloads the two files for the visual interface (```server.R``` and ```ui.R```), installs the two R packages required for the visual interface (```qmethod``` and [shiny](http://cran.r-project.org/web/packages/shiny/index.html)), loads the two packages, and finally runs the interface, which will open in your web browser.</sup>

Once installed, to run it again follow these steps:
* Open R
* Copy and paste the code below. Replace ```'C://Mypath'``` with the location of the folder ```qmethod-gui``` on your computer, e.g. if the folder is *C://My Documents/qmethod-gui/*, use ```setwd("C://My Documents")```
```{r}
setwd("C://Mypath")   #Set the location of the folder 'qmethod-gui'
library(shiny)        #Load the package
runApp("qmethod-gui") #Run the application
```

***
#### B. Do the above steps manually
1. Create a folder, e.g. ```qmethod-gui```
2. Download these two files in the above folder:
[http://people.ds.cam.ac.uk/az296/qmethod-gui/server.R](http://people.ds.cam.ac.uk/az296/qmethod-gui/server.R)
[http://people.ds.cam.ac.uk/az296/qmethod-gui/ui.R](http://people.ds.cam.ac.uk/az296/qmethod-gui/ui.R)
3. Load the required libraries and run the application
```{r}
# Load shiny, the package for visual interfaces
library(shiny)       
runApp("qmethod-gui")
```
Within quotations in ```runApp("qmethod-gui")```, put the name of the folder where you downloaded the files ```'ui.R'``` and ```'server.R'```