The uboonecode singularity container is made by using the FNAL/scisoft script `pullProducts` to copy libraries from `/cvmfs` into the container's `/products` folder. This `/products` folder then serves as a replacement for `cvmfs`.

However, for the `DL_br_larcv2` branch of `uboonecode`, there is a dependency on `larcv2`, which is not a part of the scisoft `uboonecode` kit.  So we have to message the `uboonecode/ups/product_deps` file to get things to work.  Note that, there are a bunch of other small hacks that need to be done to fix some missing products.

### Prelim

First, do the usual thing of setting up a new uboonecode development environment using `mrb newDev`.

### Edit product_deps

Next, make the following edits to `product_deps`

* comment out `larcv2`

### run `mrbsetenv` (then unset some missing products, and iterate)

