This page holds my plans for how I want to change the regression piece of the tool. Hopefully it will eventually become the documentation.

## Examples to model

Here is an example that I think is challenging:

Param equation:
`param = 1/(A*adj0 + B*adj1 + C*adj2) + D`

Required equation:
`output = E*input + F*tanh(input - G) + H`

The idea is to change optional inputs one at a time and find a fit for each one before combining their effects. The individual fits can be used as a starting point for an arbitrary minimizer on the final, combined data. But it's still difficult to do that if the param cannot be measured directly. Even if the EFGH equation were linear I think this would still be challenging.

From past experience, just choosing random inputs and throwing everything in a minimizer does not always work out. The main issue is that when it doesn't work it's hard to figure out what went wrong. So randomizing the inputs (and using orthogonal sampling) might be best once you have the form of the equation and a good seed guess for the minimizer, but it's not the best for our purposes. 

For 4 coefficients in the first equation and 4 in the second, the total equation will have 4*4=16. So in general we can expect our solution to need that many datapoints collected (plus more to determine whether the fit is good). Let's say we have `N` coefficients per parameter, `M` parameters, and `N*M*K` datapoints to work with.

If we want to split this into stages we should fit either the param equation or required equation first. But I don't have a good way to find the LHS for the param equation without solving the required equation, so I think we need to do the required one first. I think the best strategy if you want to be able to debug is to hold the optional inputs fixed while sweeping the required input, and then find EFGH. Then you choose a new value for the optional input and repeat. I think we kinda want to spend `M*sqrt(K)` datapoints on each group to find EFGH, and then we are left with `N*sqrt(K)` groups to find ABCD. 

We know that within a group the optional input must stay the same. But across different groups, do we always need to keep the required input choices the same? My instinct is that it's best to vary them to get a good final fit for EFGH. I'm a bit worried that the low number of samples within each group will lead to noisy fits for the EFGHs, which will pass on to make noisy fits for the EFGHs, and I'm not sure whether those get cleaned up when we switch to the whole-equation minimizer.

In cases where there are multiple optional inputs, do we vary them together or do we vary them one-at-a-time while holding the others at nominal? My past experience says we MUST vary them one-at-a-time to get reasonable plots for debugging issues. But at the same time, I think we MUST vary them together to reach all corners. Even if the effects add linearly, not exploring all corners means that we are missing some info for the EFGH fit. So I think that means we need to further divide up our sample points to use some for one-at-a-time exploration and some for all-at-once exploration.

What about cases where two optional inputs should be exercised together? I think the best way to do that is to have the user enter their expected input/output relationship and then specify an output range. Then we can (hopefully) use rejection sampling to find inputs? We can almost make this work already by finding a linear transformation between physical optional inputs and a proxy input for the desired circuit parameters. But that doesn't work if it's not linear. 




