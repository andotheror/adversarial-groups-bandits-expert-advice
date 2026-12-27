# How Many Adversarial Groups Do Bandits Need?

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/adversarial-groups-bandits-expert-advice.html) | [DOI](https://doi.org/10.5281/zenodo.25686998)

How many groups of experts need adversarial outcomes to make a bandit problem with expert advice difficult?

The model has m pairs of complementary actions and n experts per pair. The learner sees current recommendations before choosing an action. Advice and exceptional groups’ outcomes are fixed in advance, while ordinary groups have independent fair labels. When n grows but stays below log m, forcing regret of order √(Tm log n) over T ≥ m log n rounds requires a number of exceptional groups proportional to m. The algorithm tests recurring advice patterns, admits groups progressively and adjusts exploration as prediction rewards accumulate.

Keywords: bandits with expert advice, oblivious adversary, minimax regret, online learning, grouped feedback
