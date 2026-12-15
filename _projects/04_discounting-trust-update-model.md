---
title: "Trust Dynamics with Discounting of Performance History"
excerpt: "In an earlier project, along with some collaborators, we found three distinct types of trust dynamics exhibited by people when interacting repeatedly with robots and automation. The figure below shows the three clusters using two distinguishing features: The root mean squared error $$E_{RMS}$$ between the trust reports given by the participants and the values predicted by a performance-based trust model and the average logarithm of trust reports given by the participants. <br/><img src='/images/trust-dynamics-clusters.png'><br/>In this project, we focus on the oscillators cluster..."
collection: projects
---

# Trust Dynamics with Discounting of Performance History

In an earlier study ([Clustering Trust Dynamics in a Human-Robot Sequential Decision-Making Task](/publication/clustering-paper-RAL)), we identified three distinct types of trust dynamics exhibited by people when interacting repeatedly with robots and automation: Bayesian decision makers, oscillators, and disbelievers.

<img src='/images/trust-dynamics-clusters.png'>

The figure above illustrates these three clusters along two distinguishing features: the root mean squared error $$E_{RMS}$$ between participants' self-reported trust and the values predicted by a performance-based trust model, and the average logarithm of trust reports.

In this follow-up project, we focus on the *oscillators* cluster and propose a personalized trust prediction framework combining two components:
1. **A discounting trust update model** that weights recent interactions more heavily than older ones (optimal discount factor $$\lambda = 0.8$$) to capture volatile trust fluctuations.
2. **A personal-characteristic screening classifier** built from seven user traits to identify likely oscillators so the discounting model is applied selectively.

Evaluated across development ($$N = 130$$) and validation ($$N = 41$$) datasets, the discounting model significantly reduced trust prediction errors for identified oscillators compared to a non-discounting baseline ($$p < .001$$). Code is available at [https://github.com/shreyasb032/discounting_trust_model](https://github.com/shreyasb032/discounting_trust_model).

### Selected Publications

- [Personalized Trust Prediction in Human–Autonomy Interaction: A Discounting Model](https://doi.org/10.1109/THMS.2026.3718891), *IEEE Transactions on Human-Machine Systems*, 2026
