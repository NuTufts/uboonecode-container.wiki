The uboonecode singularity container is made by using the FNAL/scisoft script `pullProducts` to copy libraries from `/cvmfs` into the container's `/products` folder. This `/products` folder then serves as a replacement for `cvmfs`.

However, for the `DL_br_larcv2` branch of `uboonecode`, there is a dependency on `larcv2`, which is not a part of the scisoft `uboonecode` kit.  So we have to message the `uboonecode/ups/product_deps` file to get things to work.  Note that, there are a bunch of other small hacks that need to be done to fix some missing products.

### Prelim

First, do the usual thing of setting up a new uboonecode development environment using `mrb newDev`.

### Edit product_deps

Next, make the following edits to `product_deps`

* comment out `larcv2`

```
product          version
#genie          ncdelta_2_12_2alt
swtrigger       v02_02_03
larlite         v06_26_01_01
#larcv2          v06_26_01_10
genie_xsec      v2_12_0
larsoft         v06_26_01_14
ubutil          v06_26_01_20
uboonedata      v01_17_00_07
uboonedaq_datatypes v6_19_01_e10
#uboone_example_data v01_00_00
```


### run `mrbsetenv` (then unset some missing products, and iterate)

When you first run `mrbsetenv` to setup all the environment variables, you'll get the following error


### setup larcv2 that's in the container

### finally, you can build

## Setting up the environemnt after building

* go into the container
* source localProducts setup script
* run mrbsetenv
* hacks
* run configure.sh for larcv2
* you are ready to run code

Note, we prepare a script in this repo that does this for you, assuming you are running at the Tufts cluster.


