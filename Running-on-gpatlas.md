How to run this code on gpatlas
===============================

First, note that this code is a work in progress: I'm trying to make it as robust as possible and most of the scripts have an `-h` option defined, but some scripts may be out of date, some things may not work, and some things may be confusing. If you have problems let me know.

Installation
============

This is academic code. That means it's a bit messy. My apologies.

Dependencies
------------

There are a few dependencies just to compile the C++ parts of the code:
 - HDF5: for normalizing data, also an output format
 - Boost `property_tree`: to parse command line arguments
 - ROOT 6: for reading in data files
 - Eigen 3: for jet image processing

The various python code requires some other things:
 - Python 3
 - h5py: for reading data files
 - matplotlib: for making plots

Fortunately most of this stuff should exist on gpatlas already, and should be relatively simple to install on your local setup.

Existing Libraries on gpatlas
-----------------------------

 - To use hdf5, it should be sufficient to add `/data11/home/dguest/install/lib/hdf5/bin` to your `PATH` environment variable
 - For Eigen 3, add `~dguest/setup/gpatlas/pc` to your `PKG_CONFIG_PATH`
 - For python 3, add `/data11/home/dguest/install/lib/python/bin` to your `PATH`
 - For matplotlib and h5py (once you have hdf5 and python 3 installed), use `pip3 install <package>`

We can get the remaining libraries from `/cvmfs/` (the CERN filesystem). Putting the following lines in your `.bashrc` should be sufficient:

```sh
# base for most of the packages
ABASE=/cvmfs/atlas.cern.ch/repo/ATLASLocalRootBase/x86_64

# gcc 4.8
GCC_BASE=${ABASE}/Gcc/gcc481_x86_64_slc6/slc6/gcc48
GCC_BIN=${GCC_BASE}/bin
export PATH=${GCC_BIN}:$PATH
export CC=$GCC_BIN/gcc
export CPP=$GCC_BIN/cpp
export CXX=$GCC_BIN/g++
alias gcc=$CC
alias g++=$CXX
export LD_LIBRARY_PATH=${GCC_BASE}/lib64:${GCC_BASE}/lib:${LD_LIBRARY_PATH}

# Boost
BOOST_BASE=boost-1.55.0-python2.7-x86_64-slc6-gcc48
export BOOST_PATH=$ABASE/boost/$BOOST_BASE/$BOOST_BASE
export LD_LIBRARY_PATH=$BOOST_PATH/lib:${LD_LIBRARY_PATH}
export CPLUS_INCLUDE_PATH=$BOOST_PATH/include:${CPLUS_INCLUDE_PATH}

## root setup
export ROOTSYS=${ABASE}/root/6.04.10-x86_64-slc6-gcc48-opt
cd $ROOTSYS
. bin/thisroot.sh
cd ~/
```

Installation
------------

Get the latest code from github:

```sh
git clone --recursive git@github.com:dguest/btag2text.git
git checkout master
```

note that you need the `--recursive` flag because this package includes a submodule. If you already have the code switch to the master branch, update to the latest version on github, and use `git submodule update --init` to check out the required submodules.

Then go to `btag2text` and type

```sh
make
```

This should build everything, please report any errors if it doesn't. After building, I recommend that you add the `bin/` and `scripts/` to your `PATH` environment variable.

Running The Code
================

Producing the training datasets is complicated by the need to reweight data samples, where the reweighting depends on some information about the input files. Specifically, we need to know how many events each file contains _before_ we write out the final training ntuple. 

Producing "Metadata"
--------------------

Here metadata refers to the number of events in the file, and other information about data files. To collect this information we run a batch job that produces some diagnostic information alongside the event counts.

```sh
btag-batch-submit.sh -s btag-batch-run-fatdists.sh -r inputs/
```

where `inputs/` is the directory where all the input ROOT files are stored. This will build a list of root files and submit a batch job that produce histograms and metadata for all of them. Note that the outputs will be produced in the directory you call this script from, make sure you're currently on a disk with lots of space!

After these jobs have run, you should see a directory called `runs/output/results` which will contain the output histograms. Now you want to collect the metadata stored in these files:

```sh
btag-metadata-collect.py <list of files to collect metadata from>
```

This will produce a file called `meta.json`, which is just a lookup table mapping from the dataset ID to the information we need.