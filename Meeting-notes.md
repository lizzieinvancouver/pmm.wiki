## 21 April 2020 (later)
Dan and Lizzie

When does within-group centering matter?
* Trying to do it with both binary and continuous predictors (so then pollination syndrome, which is 0/1, gets predicted a lot)
* Some bias in x across species, *and* non-linearity in the response (y)
* Slopes within species is opposite direction to slope between species
* Simulations done in the van der Pol include examples

## 21 April 2020 at 9am PDT
Subgroup of Max, Nacho, Jonathan and Lizzie

Discussed:
- When should within-group centering matter (and why)? We're still not sure; it's clearly said in the book chapter leading to the BRMS vignette but really nowhere else. We need some examples of where it matters. 
- corr=TRUE, do we need it? Pearse code doesn't have it. But it's stated pretty clearly in the book chapter that you should, and it makes sense that you would if partitioning variance out of 1. See below on sims.
- Did not get to: How to write Stan code for the correct mixed model, but discussed that it seems to make the most sense to have a multinormal with phylogeny as the random effect for species, then next within-species effects under that (hmm, but individual is not usually in the model, so this could be non-identifiable)
- We also discussed how to create simulated data where lambda is known; one way is to scale the tree. We think the code we have may also do it (since you can calculate heritability from the initial parameters used to build  the simulated data), we should check! One way to check is to add PGLS with adjusted lambda to the output code. 
- Max pointed out it would be fantastic if we could develop Stan code where we ask Stan to figure out which model fits best -- somewhere between Brownian (linear transform) to OU (exponential transform). 

Next steps: 
- Nacho will adjust our sims code to include corr=TRUE *or not* so that we can see how this matters. We should text across a breath of tree depths and vary sigsq_p (phylogenetic component)? Do we want to also vary sigsq_c? Maybe not for now. 

## lab meeting follow-up

- Max has sent the book chapter to Lizzie and Nacho (and Lizzie added it to repo to use for non-commercial purposes)
- Cholesky decomposition is used for building non-centered Gaussian Processes (a good outline is offered in Statistical Rethinking 2nd Ed). This might be important when trying to speed up phylogenetic models. Also, note that the cholesky is called in Simon Joly's simulation code when adding the phylogenetic effect and when adding the within-species effect:

`n.sp <- nspecies*nindividuals # number of samples`

`P <- inter.mat # phylogenetic correlation matrix`

`C <- intra.mat # infraspecific correlation matrix`

`# Random deviates from the normal distribution for the different effects:`

`u <- rnorm(n=n.sp,mean=10) `

`v <- rnorm(n=nspecies,mean=0) `

`w <- rnorm(n=n.sp,mean=0) `

`z <- rnorm(n=n.sp,mean=0) `
    
`# Get values for x (not phylogenetically correlated)`

`x <- matrix((sqrt(sigma.sq.x) * u), ncol=1)`

`rownames(x) <- mat.names`
    
`# Phylogenetic random effect`
`p <- t(chol(P*sigma.sq.p)) %*% v`

`# Expand for all individuals within species`

`p <- matrix(rep(p[,1],times=rep(nindividuals,nspecies)),ncol=1)`

`rownames(p) <- mat.names`

`# Intraspecific random effect`

`c <- t(chol(C*sigma.sq.c)) %*% w`

`# residual error (not phylogenetically correlated)`

 `e <- matrix((sqrt(sigma.sq.e) * z), ncol=1)`

`rownames(e) <- rownames(mat.names)`
 
`# Calculate response variable`

`y <- x %*% B + p + c + e`

- I'm not sure if you need to use the correlation for simulations, but if you are trying to get back your original simulated parameters, including H2, perhaps you should?

- As for a start phylogeny defaulting to an identity matrix, you can see this if you do a lambda=0 transformation of a tree with geiger::rescale(), then do vcv(x, cor=T). This results in an identity matrix, so my main point was that you can just include species names as a hierarchical effect without the bother of rescaling the tree, and including the vcv matrix as the random effect structure.

- If OU models are in Will's code let me know! McElreath already has a way of implementing it in Stan if you want to try it. I was hoping to expand to other models or uncertainty among models... 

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
 