# Quick notes on our slow model ... 
From December 2021

Deirdre needs to run her model on 1200 species, but it's really slow. So we wanted to add a cholesky -- see [https://github.com/lizzieinvancouver/pmm/issues/15](issue 15), which covers how you should add it.

But when we added it for the test data, some of the parameters values (sigma and lambda in the multinormals) were not looking as good as they used to. So what's up? Well, the code we got from Ben G. did not only add the cholesky properly, it also added a NCP and these are different things. 

Mike reminded Lizzie (orange notebook, 17 Dec 2021):
* Strong informative data? Centered parameterization is often best.
* Not so strong informative data? NCP can be best but it needs more leapfrog steps and can be finicky (and remember, performance of Stan depends not just on how many leapfrogs but how expensive is each one). 

This issue seems to be where we're stuck now. Basically the NCP code is getting stuck trying to find those whack parameters and taking teeny tiny steps to nowhere fast. How to fix it? Aki suggested a dense mass matrix (whatever that is, not sure yet) while Mike said we should probably undo the NCP, but keep the cholesky and we should be able to factor out that matrix. The matrix calculations are what's killing us. **Factor out the from the parameters so you can do them separately.** 

Deirdre had confirmed the step size issue and Lizzie is emailing Mike the code. 

Another thing to try ... Geoff suggested a change in code at Bayes a couple weeks back, but he had not yet shared it. [It's now pushed](https://github.com/lizzieinvancouver/pmm/commit/a7bcbee66e4aef61fda74f0da6aba5df086fe488) and may speed things up so worth trying?