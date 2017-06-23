## Generating Experience

For 1 step look-ahead models, we need to generate <em>S<sub>t</sub>, A<sub>t</sub>, R<sub>t+1</sub></em> and <em> S<sub>t+1</sub></em>. <em>A<sub>t+1</sub></em>, which is only used by the Sarsa algorithm, does not need to be generated as we can pick a value when training the model.

<em>A<sub>t</sub></em> can be chosen in an arbitrary manner, though if we want to explore more winning cases we should use some sort of epsilon greedy policy. If we want to cover the full state space, we can just use a random policy.

<em>A<sub>t+1</sub></em> should be chosen using an epsilon greedy policty.

### Steps ###

Setup by setting policy <em>&pi;(a|S<sub>t</sub>)</em>

1. Initialise state <em>S<sub>t</sub></em>, 
2. For each <em>a&in;&#120120;, where &#120120; is the set of all actions.</em>, get <em>R<sub>t+1</sub>, S<sub>t+1</sub>, A<sub>t+1</sub></em>. Remember to choose <em>A<sub>t+1</sub></em> greedily. Remember that if any state is terminal, then the reward is zero.
3. Choose <em>A<sub>t</sub></em>, an action to take, using <em>&pi;(a|S<sub>t</sub>)</em>.
4. Take action <em>A<sub>t</sub></em>, assigning its value to <em>S<sub>t</sub></em>.
5. If <em>S<sub>t</sub></em> is terminal, then re-initialise (i.e. start a new episode).
5. Go back to step 2 and repeat this up to some arbitray number.