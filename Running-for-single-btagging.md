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

| label | name       | abb | typical fraction | typical categorization                    |
| ----- | ---------- | --- | ---------------- | ----------------------------------------- |
| 0     | light jet  | u   | 65%              | background                                |
| 4     | charm jet  | c   | 5%               | background (unless [charm tagging][ctag]) |
| 5     | bottom jet | b   | 26%              | signal (unless charm tagging)             |
| 15    | tau  jet   | tau | 3%               | background (tau discriminants are [more complicated][tau]) |

[ctag]: https://atlas.web.cern.ch/Atlas/GROUPS/PHYSICS/PUBNOTES/ATL-PHYS-PUB-2015-001/
[tau]: https://arxiv.org/abs/1512.05955#

After training a multi-class discriminant, one common approach has been to combine these outputs into a single discriminant using something like

```
discriminant = log( p_signal / sum_i (f_i * p_i) )
```

where the sum runs over all the backgrounds and the `f_i` factors can be adjusted according to the expected background in whatever data sample we may be interested in. Some examples are given in the table above but note that these are _very_ dependant on other selection criteria that we apply to our data.

#### Top Level Variables (in `jets`) ####

The top level variables are the highest level of discriminant that we want to compare our final tagger with. At the moment there's only one of these:

 - `mv2c10`: This is a BDT which is based on all the "high level" variables described below.

**NOTE:** we do **not** want to use these as inputs except for sanity checks. We should be able to beat this with a sufficiently well tuned NN or BDT.

#### High Level Variables (in `jets`) ####

Some of these "high level" variables should be used as inputs, while there are others that we'd like to replace (with lower level variables).

 - `ip{2,3}d_p*`: these are likelihoods from with a naive bayes classifier (IP3D or IP2D, the later isn't used much any more). In general they serve as a benchmark which we should be able to beat using track information. They can also be used as inputs for the top level algorithms.
 - `ip3d_ntrk`: number of tracks used by IP3D.
 - `rnnip_p{u,c,b,tau}`: recurrent network outputs from a neural network based on the IP3D inputs. This using only track variables we should be able to beat this.
 - `mu_*`: "soft" muon variables. Atlas has a specific subsystem just for muons, and muons can be useful to find b-hadrons. We should use these as inputs to a top level algorithm.
 - `jf_*`: these are high-level outputs from "JetFitter" which reconstructs several vertices in a b-hadron decay. These variables summarize things like invariant mass (`m`) and displacement of the reconstructed vertices, and the topology of the reconstructed decay.
 - `sv1_*`: these are similar to the JetFitter variables, but SV1 only fits a single secondary vertex with a simpler algorithm.
