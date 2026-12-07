
## Finite-Sample Guarantees for Structured Variational Bayes in Hidden Markov Models

*Ongoing work under the guidance of [Prof. Bodhisattva Sen](https://stat.columbia.edu/people/profile/bodhisattva-sen/), Department of Statistics, Columbia University.*

Mean-field variational inference is computationally convenient, but its independence assumption can poorly represent dependence among latent states in latent-variable models. We study Markov-structured variational approximations to the posterior distribution of the hidden states in Hidden Markov models (HMMs) after integrating out the model parameters, and establish finite-sample bounds on the reverse Kullback-Leibler (KL) divergence in both finite-categorical and Gaussian-emission HMMs.

For categorical observations with Dirichlet priors and fixed numbers of states and categories, we show that the KL divergence from a globally optimal structured variational approximation to the exact collapsed posterior is $\mathcal{O}(\log(T))$ for every observed sequence of length T. For Gaussian observations, we obtain an $\mathcal{O}(\log(T))$ upper bound with high probability for the same. We also discuss lower bounds on the approximation error and establish an example where the lower bound on the error matches the rate of the upper bound.

Separately, we develop a fixed-point algorithm for computing structured variational approximations in practice.
