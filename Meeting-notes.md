## 21 April 2020 at 9am PDT

Aims:
- Answer when should within-group centering matter (and why)?
- corr=TRUE, do we need it? Pearse code doesn't have it. Should we develop sims to check? Or just add it (if so, where)?
- Define questions we want simulations to answer
- Maybe: How to write Stan code for the correct mixed model

## 15 April 2020 -- lab meeting

- We should rescale our VCV (corr=TRUE) so it a correlation (diagonals to be 1); brms doesn’t do this explicitly because their input tree has a depth of 1 already.
- Get the textbook chapter that BRMS vignette uses
- Update the runs using set.seed or such -- note that if you set.seed you get the same tree (but each draw is unique, so for us all to use the SAME trees we need to run the code exactly, if I run simd line once and someone runs it twice and takes the second run we'll have different trees)
- Read up a little on when/why you need cholesky decomposition
- Do we also need to use the correlation VCV for simulations?
- Need to check we have stan code with ranef for phylogeny and within-species.
- Max said something about a star phylogeny defaulting too (Max, can you update this?)
- Max wants to move into OU models -> Check Will’s code thinks Lizzie
- Meet with Nacho and Max next, invite anyone who wants to join?


## lab meeting follow-up

- Max has sent the book chapter to Lizzie and Nacho
- Cholesky decomposition is used for building non-centered Gaussian Processes (a good outline is offered in Statistical Rethinking 2nd Ed). This might be important when trying to speed up phylogenetic models.
- I'm not sure if you need to use the correlation for simulations, but if you are trying to get back your original simulated parameters, including H2, perhaps you should?

- As for a start phylogeny defaulting to an identity matrix, you can see this if you do a lambda=0 transformation of a tree with geiger::rescale(), then do vcv(x, cor=T). This results in an identity matrix, so my main point was that you can just include species names as a hierarchical effect without the bother of rescaling the tree, and including the vcv matrix as the random effect structure.

- If OU models are in Will's code let me know! McElreath already has a way of implementing it in Stan if you want to try it. I was hoping to expand to other models or uncertainty among models...  