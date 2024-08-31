# Tips for Running the Site

## renv

From inside the console of RStudio

```text
 renv::restore()
- The library is already synchronized with the lockfile.
> 
```

If packages need updating, you will see something like this:

```text
> renv::restore()
The following package(s) will be updated:

# CRAN -----------------------------------------------------------------------
- lattice   [0.22-6 -> 0.22-5]
- MASS      [7.3-60.2 -> 7.3-60.0.1]
- Matrix    [1.7-0 -> 1.6-5]

Do you want to proceed? [Y/n]: 
```

If the build fails, you may need to install libraries on your computer.

## Mac 

you may need some of the tools here:

https://mac.r-project.org/tools/

To install tidyverse, I needed to install the gfortran package on the site above.
I also installed Xcode command line tools.  I'm not sure of the exact requirements as I installed both and then the build for Matrix worked.