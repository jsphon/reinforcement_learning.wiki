# A Comparison of Sarsa, Q-Learning and Expected Sarsa

<b>SARSA</b>

<i>Q(S<sub>t</sub>, A<sub>t</sub>) &#8592; Q(S<sub>t</sub>, A<sub>t</sub>) + &alpha;[R<sub>t+1</sub> + &gamma; Q(S<sub>t+1</sub>, A<sub>t+1</sub>) - Q(S<sub>t</sub>, A<sub>t</sub>)]</i>

<b>Q-Learning</b>

<i>Q(S<sub>t</sub>, A<sub>t</sub>) &#8592; Q(S<sub>t</sub>, A<sub>t</sub>) + &alpha;[R<sub>t+1</sub> + &gamma; max<sub>a</sub> Q(S<sub>t+1</sub>, a) - Q(S<sub>t</sub>, A<sub>t</sub>)]</i>

<b>Expected Sarsa</b>

<i>Q(S<sub>t</sub>, A<sub>t</sub>) &#8592; Q(S<sub>t</sub>, A<sub>t</sub>) + &alpha;[R<sub>t+1</sub> + &gamma; 	&#120124; Q(S<sub>t+1</sub>, a) - Q(S<sub>t</sub>, A<sub>t</sub>)]</i>

<i>&#8592; Q(S<sub>t</sub>, A<sub>t</sub>) + &alpha;[R<sub>t+1</sub> + &gamma; 	&sum;<sub>a</sub> &pi; (a | S<sub>t+1</sub>) Q(S<sub>t+1</sub>, a) - Q(S<sub>t</sub>, A<sub>t</sub>)]</i>

<b>Common Components</b>

<em>Q(S, a)</em> - State Action function

<em>S<sub>t</sub>, A<sub>t</sub>, R<sub>t+1</sub>, S<sub>t+1</sub>,</em>

<b>SARSA Only Components</b>

<em>A<sub>t+1</sub></em> - The next action, which could be chosen using an &epsilon;-greedy method. If <em>&epsilon;=0</em>, then the method is the same as Q-Learning with <em>&epsilon;=0</em>.

<b>Expected Sarsa Only Components</b>

<em>&pi;(a|S<sub>t+1</sub>)</em> - The probability of taking action a, given <em>S<sub>t+1</sub></em>. The action could be chosen as a function of <em>Q(S, a)</em>.

## How To Fit The Models

### Data

To fit all models, we will need to record:

<em>S<sub>t</sub>, A<sub>t</sub>, R<sub>t+1</sub>, S<sub>t+1</sub>, A<sub>t+1</sub></em>

Note that <em>A<sub>t+1</sub></em> will only be used by SARSA.

Note that in practice, Q(S, a) is often calculated as Q(s), which returns a vector of values - one for each action. This is because

1. We need all the action values if we want to find the max.
2. Doing them all in one go benefits from vectorisation.

However, if we only fit on 1 of n actions during the optimisation phase we are wasting CPU cycles.

For time travel models (where can can step back and forth in time). So for each state that we visit, we should also calculate <em>R<sub>t+1</sub>, S<sub>t+1</sub>, A<sub>t+1</sub> for each possible action.

## Generating Experience

So we need to generated <em>S<sub>t</sub>, A<sub>t</sub>, R<sub>t+1</sub>, S<sub>t+1</sub>, A<sub>t+1</sub></em>

<em>A<sub>t</sub></em> can be chosen in an arbitrary manner, though if we want to explore more winning cases we should use some sort of epsilon greedy policy. If we want to cover the full state space, we can just use a random policty.

<em>A<sub>t+1</sub></em> should be chosen using an epsilon greedy policty.

### Steps ###

Setup by setting policy <em>&pi;(a|S<sub>t</sub>)</em>

1. Initialise state <em>S<sub>t</sub></em>, 
2. For each <em>a&in;&#120120;, where &#120120; is the set of all actions.</em>, get <em>R<sub>t+1</sub>, S<sub>t+1</sub>, A<sub>t+1</sub></em>. Remember to choose <em>A<sub>t+1</sub></em> greedily. Remember that if any state is terminal, then the reward is zero.
3. Choose <em>A<sub>t</sub></em>, an action to take, using <em>&pi;(a|S<sub>t</sub>)</em>.
4. Take action <em>A<sub>t</sub></em>, assigning its value to <em>S<sub>t</sub></em>.
5. If <em>S<sub>t</sub></em> is terminal, then re-initialise (i.e. start a new episode).
5. Go back to step 2 and repeat this up to some arbitray number.