### Data

To fit all models, we will need to record:

<em>S<sub>t</sub>, A<sub>t</sub>, R<sub>t+1</sub>, S<sub>t+1</sub></em>

Note that <em>A<sub>t+1</sub></em> can be chosen when we train the model.

In practice, Q(S, a) is often calculated as Q(s), which returns a vector of values - one for each action. This is because

1. We need all the action values if we want to find the max.
2. Doing them all in one go benefits from vectorisation.

However, if we only fit on 1 of n actions during the optimisation phase we are wasting CPU cycles.

For time travel models (where can can step back and forth in time). So for each state that we visit, we should also calculate <em>R<sub>t+1</sub>, S<sub>t+1</sub>, A<sub>t+1</sub> for each possible action.