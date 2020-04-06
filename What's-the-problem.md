## First, a few general pieces of info
### We need to use phylogenies in the lab
* We are community ecologists and so we work on multiple species, but species are not independent so we need to consider that in our models. A good way to do that is by adding a phylogeny to your model.
### Fitting phylogenies in Stan seems hard
* So we often ask brms to do it.
### BRMS wants us to within-group center our data
* This seems weird but [here it is (check out 'repeated measures' part)](https://cran.r-project.org/web/packages/brms/vignettes/brms_phylogenetics.html)
* We want to know if (and if so, when) we should do this. 

## Our problem is understanding phylogenetic mixed models enough to know how to run them on our data!
* What does within-group centering do when you have data from experiments (like OSPREE)
* Should we do it on OSPREE data?
* If not, when should we do within-group centering?
* If not, how should we code our models with phylogeny?


