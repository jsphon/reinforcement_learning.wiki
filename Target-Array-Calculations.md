We can use experience to generate targets

e.g.

States, Actions, Rewards.

Or, if we have a model, we can just have a list of states, then:

 - use the model to sample rewards and actions
 - use the sampled rewards and actions to calculate the targets.