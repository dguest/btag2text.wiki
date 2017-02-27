Running for single b-tagging
============================

Preprocessing for single b-tagging is much simpler than preprocessing for H->bb tagging. All you have to do is submit one job per dataset and wait for the result, which should take a few hours (maximum).

**Note:** all the scripts described here have a help flag (`-h`). Use it if you get confused!

Submitting the jobs
-------------------

It should be sufficient to download the dataset you need, go to a clean directory, and run

```bash
btag-batch-submit.sh -s -r <path-to-directory-with-datasets>
```

Where the path should point to the directory containing all the dataset directories (i.e. the directories that look like `group.perf.*_Akt4EMTo/`). 
This will submit one job for each dataset. Relative to the directory you submit from, the output should be in `./runs/output/results/` while the log files should be in `./runs/output/logs/`.

As it stands we write one HDF5 file per dataset. If this is a problem we could consider splitting it.

Examining the Output
--------------------

First check the log files. In general `cat runs/output/logs/stderr*` should print nothing (there should be no errors) and `cat runs/output/logs/stdout*` should say something about submitting the job and end with "done". 

Assuming the logs are fine, you can check the contents of the output file with `h5ls -v runs/output/results/<something>.h5`, where the `<something>` is the [DSID][dsid] This should print the contents of the file. There's also a [tab complete script][tcs] that you can source in your `~/.bashrc` file to make this command a bit more friendly.

[dsid]: https://github.com/dguest/btag2text/wiki/Glossary#data-things
[tcs]: https://gist.github.com/dguest/1453cf42a688525861610a9d3dcdf61d

Producing Text Files
--------------------

I'd recommend working with the HDF5 files directly. If text files are useful for some reason, though, you can produce them in the "one JSON entry per line" format that we've used in the past by running

```bash
./scripts/btag-dump-hdf2text.py <hdf5-file>
```

By default this will dump all the variables. You can also dump a subset of the variables with the `-t` and `-j` flags, and list all the variables in the file using `-d`.

This script might also serve as a useful example of how to read in the information in the dataset.

What are all these variables?
-----------------------------

The output file contains two datasets: `jets` and `tracks`. The `jets` dataset contains one entry per jet, i.e. the format is suitable for simple feed-forward networks and other more "traditional" discriminants. The `tracks` dataset is 2d, with the first index referencing the jet number and the second referencing the track number, where tracks are sorted by absolute d0 significance (more on this later).

The track dataset is zero-padded out to 40 tracks (in practice we'll almost never have this many). Each track has a boolean variable called `mask` which is `True` if the track is padding.

The variables themselves are described below.

#### Jet Properties (in `jets`) ####

The jet properties described here are relevant to every jet we classify in some way. They describe the location of
the jet in our detector:

   + `pt`: jet momentum transverse to the beam line
   + `eta`: "[pseudorapidity][eta]": something like a momentum along
     the beam line

[eta]: https://en.wikipedia.org/wiki/Pseudorapidity

#### Truth Labels (in `jets`) ####

As mentioned above, the single b-tagging samples include both signal and background samples mixed into a common file. The way to distinguish them is by the "flavor label". There are several such variables:

   + `LabDr_HadF`: We use the cryptic name because there are a number of ways to assign this but as a rough rule **use this as the label**.
   + `truthflav`: older version of `LabDr_HadF`. The differences are minor, but don't use this one.

Note that **neither of the truth flavor variables should be used in classification** since this would be cheating and we don't have labels in real data.

There are several flavors of jets we're interested in, but the simplest case is to use a binary classifier where `flavor == 5` is "signal" and everything else background. 
The more flexible approach is to create output node each flavor, which can be any of the labels in the table below:

| label | physical object | typical fraction | typical categorization                    |
| ----- | --------------- | ---------------- | ----------------------------------------- |
| 0     | light jet       | 65%              | background                                |
| 4     | charm jet       | 5%               | background (unless [charm tagging][ctag]) |
| 5     | bottom jet      | 26%              | signal (unless charm tagging)             |
| 15    | tau jet         | 3%               | background (tau discriminants are [more complicated][tau]) |

[ctag]: https://atlas.web.cern.ch/Atlas/GROUPS/PHYSICS/PUBNOTES/ATL-PHYS-PUB-2015-001/
[tau]: https://arxiv.org/abs/1512.05955#

After training a multi-class discriminant, one common approach has been to combine these outputs into a single discriminant using something like

```
discriminant = log( p_signal / sum_i (f_i * p_i) )
```

where the sum runs over all the backgrounds and the `f_i` factors can be adjusted according to the expected background in whatever data sample we may be interested in. Some examples are given in the table above but note that these are _very_ dependant on other selection criteria that we apply to our data.

