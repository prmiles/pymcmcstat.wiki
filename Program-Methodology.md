The [pymcmcstat](https://github.com/prmiles/pymcmcstat/wiki/Home/) package contains programs useful for running Markov Chain Monte Carlo (MCMC) simulations; however, it must be noted that the [pymcmcstat](https://github.com/prmiles/pymcmcstat/wiki/Home/) package makes specific assumptions regarding the statistical model being evaluated.  In general, it assumed that the statistical model has the form 

![\Upsilon_i = f_i(Q)+\varepsilon_i \;,\; i = 1, ... , n](https://latex.codecogs.com/svg.latex?%5CUpsilon_i%20%3D%20f_i%28Q%29&plus;%5Cvarepsilon_i%20%5C%3B%2C%5C%3B%20i%20%3D%201%2C%20...%20%2C%20n)

where ![\Upsilon_i](https://latex.codecogs.com/svg.latex?%5CUpsilon_i), ![\varepsilon_i](https://latex.codecogs.com/svg.latex?%5Cvarepsilon_i), and ![Q](https://latex.codecogs.com/svg.latex?Q) are random variables representing measurements, measurement errors, and model parameters, respectively.  The parameter-dependent model response is denoted by ![f_i(Q)](https://latex.codecogs.com/svg.latex?%5Cinline%20f_i%28Q%29).  We assume that the modeling and measurement errors ![\varepsilon_i](https://latex.codecogs.com/svg.latex?%5Cvarepsilon_i) are unbiased and independent and identically distributed (iid), i.e., ![\varepsilon_i \sim \mathcal{N}(0,\sigma_i^2)](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Cvarepsilon_i%20%5Csim%20%5Cmathcal%7BN%7D%280%2C%5Csigma_i%5E2%29).

We note that Bayes' Theorem for inverse problems can be expressed as

![\pi(q|v_{obs})= \frac{\pi(v_{obs}|q)\pi_0(q)}{\pi(v_{obs})} = \frac{\pi(v_{obs}|q)\pi_0(q)}{\int_{\mathbb{R}^p}\pi(v_{obs}|q)\pi_0(q)dq}](https://latex.codecogs.com/svg.latex?%5Cpi%28q%7Cv_%7Bobs%7D%29%3D%20%5Cfrac%7B%5Cpi%28v_%7Bobs%7D%7Cq%29%5Cpi_0%28q%29%7D%7B%5Cpi%28v_%7Bobs%7D%29%7D%20%3D%20%5Cfrac%7B%5Cpi%28v_%7Bobs%7D%7Cq%29%5Cpi_0%28q%29%7D%7B%5Cint_%7B%5Cmathbb%7BR%7D%5Ep%7D%5Cpi%28v_%7Bobs%7D%7Cq%29%5Cpi_0%28q%29dq%7D)

where we have assumed that the ![p](https://latex.codecogs.com/svg.latex?p) model parameters ![Q](https://latex.codecogs.com/svg.latex?Q) have a known, but potentially noninformative, prior density ![\pi_0(q)](https://latex.codecogs.com/svg.latex?%5Cpi_0%28q%29).  Note, ![q](https://latex.codecogs.com/svg.latex?q) and ![v_{obs}](https://latex.codecogs.com/svg.latex?v_%7Bobs%7D) are realizations of the model parameters (![Q](https://latex.codecogs.com/svg.latex?Q)) and observations (![\Upsilon_i](https://latex.codecogs.com/svg.latex?%5CUpsilon_i)), respectively.  Bayes' Theorem yields the posterior density ![\pi(q|v_{obs})](https://latex.codecogs.com/svg.latex?%5Cpi%28q%7Cv_%7Bobs%7D%29) of ![Q](https://latex.codecogs.com/svg.latex?Q), given the measurements ![v_{obs}](https://latex.codecogs.com/svg.latex?v_%7Bobs%7D).

As a result of the assumptions made regarding observation errors, this leads to a very specific form of the likelihood function in Bayes' Theorem.  In this case we find that the likelihood function is

![\pi(v|q) = L(q,\sigma^2|v) = \frac{1}{(2\pi\sigma^2)^{n/2}}e^{-SS_q/2\sigma^2}](https://latex.codecogs.com/svg.latex?%5Cpi%28v%7Cq%29%20%3D%20L%28q%2C%5Csigma%5E2%7Cv%29%20%3D%20%5Cfrac%7B1%7D%7B%282%5Cpi%5Csigma%5E2%29%5E%7Bn/2%7D%7De%5E%7B-SS_q/2%5Csigma%5E2%7D)

where

![SS_q = \sum_{i=1}^n[v_i-f_i(q)]^2](https://latex.codecogs.com/svg.latex?SS_q%20%3D%20%5Csum_%7Bi%3D1%7D%5En%5Bv_i-f_i%28q%29%5D%5E2)

is the sum-of-squares error.  This is the only likelihood function currently available in the [pymcmcstat](https://github.com/prmiles/pymcmcstat/wiki/Home/) package.  In practice this is a reasonable assumption to make for many real world applications, which makes [pymcmcstat](https://github.com/prmiles/pymcmcstat/wiki/Home/) still useful for a wide array of scientific and engineering problems.  However, if a more customizable likelihood function is desired, user's are recommended to consider alternative MCMC packages such as [PyMC3](https://github.com/pymc-devs/pymc3).

For more details regarding parameter estimation from a Bayesian perspective, please consider Chapter 8 of the following resource:

- Smith, R. C. (2014). Uncertainty Quantification: Theory, Implementation, and Applications (Vol. 12). SIAM.