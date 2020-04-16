## 15 April 2020 -- lab meeting

- We should rescale our VCV (corr=TRUE) so it a correlation (diagonals to be 1); brms doesn’t but it doesn’t need to because it has some funny tree?
- Get the textbook chapter that BRMS vignette uses
- Update the runs using set.seed or such -- note that if you set.seed you get the same tree (but each draw is unique, so for us all to use the SAME trees we need to run the code exactly, if I run simd line once and someone runs it twice and takes the second run we'll have different trees)
- Read up a little on when/why you need cholesky decomposition
- Do we also need to use the correlation VCV for simulations?
- Need to check we have stan code with ranef for phylogeny and within-species.
- Max said something about a star phylogeny defaulting too (Max, can you update this?)
- Max wants to move into OU models -> Check Will’s code thinks Lizzie
- Meet with Nacho and Max next, invite anyone who wants to join?