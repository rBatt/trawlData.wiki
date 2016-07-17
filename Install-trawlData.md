trawlData is an R package. To use it, you must first have R installed. 

Furthermore, you need to prepare your system for installing R packages from source.
  1. Linux: everything you need should already be installed
  2. Mac OSX: Install [XCode](https://developer.apple.com/xcode/) (in AppStore)
  3. Windows: Install [RTools](https://cran.r-project.org/bin/windows/Rtools/); [here for example instructions](https://github.com/stan-dev/rstan/wiki/Install-Rtools-for-Windows)

You will also need to download ([clone](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-clone)) this repository using Git. See [here]() for to get going with Git.

*Note:* [`install_github` currently doesn't work with Git LFS](https://github.com/hadley/devtools/issues/889).  So you have to clone the repo to install.

To install this repo, the easiest thing to do is to clone it, then then use `devtools:install()`:  
 * In terminal, type:  
 ```
cd path/to/folder/to/hold/repo
git clone https://github.com/rBatt/trawlData
cd trawlData
git lfs pull
 ```  

 * In R, type:
 ```{r}
library(devtools)
setwd("path/to/folder/to/hold/repo/trawlData")
devtools::install(update_packages=FALSE)
 ```

 * There is currently a problem with using the latest version of data.table; thus, to install 1.9.4:  

 ```{r}
 library(devtools)
 install_version("data.table", version="1.9.4")
 ```