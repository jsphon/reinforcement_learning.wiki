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