The n-step sarsa algo is on page 157 of Sutton.

From my previous batch solution ideas for TD(0), we generated big sets of data, storing <em>S<sub>t</sub>, <u>R</u><sub>t+1</sub>, <u>S</u><sub>t+1</sub></em>.

For n-step TD methods, we will be storing...

<em>S<sub>t</sub>, <u>R</u><sub>t+1</sub>, <u>S</u><sub>t+1</sub>, ..., <u>R</u><sub>t+n</sub>, <u>S</u><sub>t+n</sub></em>.

Note that <u>R</u><sub>t+2</sub>, <u>S</u><sub>t+2</sub>, ..., <u>R</u><sub>t+n</sub>, <u>S</u><sub>t+n</sub> will be chosen using the policy. So if the policy changes as a result of the State Action Value function improvements, our samples could become invalid.

The algo on page 157 of Sutton loops through the data on an episode by episode basis. For our batch version, we could

Repeat until convergence criteria met:

1. loop through a bunch episodes, storing the states and rewards
2. use the episodes to update <em>Q(s, a)</em> in one go