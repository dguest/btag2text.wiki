Some words that particle physicists and ML people may use differently. Or that ML people may not use at all.

Physics Things
--------------

**Event:** One proton-on-proton collision. Our detector is designed such that events can be considered statistically independent: what happens in one event should not influence what happens in the following or preceding event. Note that multiple jets may exist in a given event.

**Track:** (also tracker) Particles produced in a collision will leave energy deposits in the inner layers of sensors in ATLAS. These deposits or "hits" in the tracker are strung together by track fitting software to build tracks. Each track can be used to measure an associated momentum for the particle that left it.

**Cluster:** The _calorimeter_ is designed absorb particles after they leave the tracker, and measure their energy in the process. Energy deposits in the calorimeter are grouped into "clusters", each of which has an associated energy and direction. Note that calorimeter clusters are separate from the clustering that we use to define jets.

**Jet:** A collection of particles, both tracks and clusters, which are grouped together by a _jet clustering algorithm_ and assumed to come from a single (unstable) parent particle. Note that there are often multiple jets in an event. Jet _tagging_ is classifying jets based on which parent particle they come from.

**Fat Jet:** The "fatness" of a jet is a property of the clustering algorithm, but in our case this algorithm is approximately tuned to gather all the decay products from a Higgs decay into a single "fat" jet.

**Subjet:** A Higgs will decay to two b-hadrons, each of which results in a smaller subjet within the fat jet.

Data Things
-----------

These are the places that physicists use weird language.

**Dataset:** A single dataset is usually a specific simulated physical process, e.g. Higgs decays or background processes. Each dataset has a corresponding dataset ID (DSID), a number which identifies it and is usually in the file name. Note that each dataset can include multiple files.

**Sample:** See dataset.

