* Problem installing vcd package

Solution: Most likely you are using an older version of R. Check the version of R your RStudio is using Tools->Global Options->General->R version. Make sure you update R to the latest.

* "Warning: Error in winDialog: winDialog() cannot be used non-interactively" 

Solution: Most likely, you are trying to run IDEAR.rmd by clicking "Run Document" from RStudio. To start IDEAR, you should not run IDEAR.rmd directly. You should source "Run-IDEAR.r" instead.

* "Error in sys.frame(1) : not that many frames on the stack"

Solution: You may have tried to execute code in Run-IDEAR.R line by line. You should source Run-IDEAR.r by clicking 'Source' in RStudio.  
  
* "Can't open connection"

Solution: Mostly likely the file specified in DataFilePath parameter in the yaml file is not accessible. Make sure that file path is specified correctly. 
