Welcome to the reinforcement_learning wiki!

<b>SARSA</b>

<i>Q(S<sub>t</sub>, A<sub>t</sub>) &#8592; Q(S<sub>t</sub>, A<sub>t</sub>) + &alpha;[R<sub>t+1</sub> + &gamma; Q(S<sub>t+1</sub>, A<sub>t+1</sub>) - Q(S<sub>t</sub>, A<sub>t</sub>)]</i>

<b>Q-Learning</b>

<i>Q(S<sub>t</sub>, A<sub>t</sub>) &#8592; Q(S<sub>t</sub>, A<sub>t</sub>) + &alpha;[R<sub>t+1</sub> + &gamma; max<sub>a</sub> Q(S<sub>t+1</sub>, a) - Q(S<sub>t</sub>, A<sub>t</sub>)]</i>

<b>Expected Sarsa</b>

<i>Q(S<sub>t</sub>, A<sub>t</sub>) &#8592; Q(S<sub>t</sub>, A<sub>t</sub>) + &alpha;[R<sub>t+1</sub> + &gamma; 	&#120124; Q(S<sub>t+1</sub>, a) - Q(S<sub>t</sub>, A<sub>t</sub>)]</i>

<i>&#8592; Q(S<sub>t</sub>, A<sub>t</sub>) + &alpha;[R<sub>t+1</sub> + &gamma; 	&sum;<sub>a</sub> &pi; (a | S<sub>t+1</sub>) Q(S<sub>t+1</sub>, a) - Q(S<sub>t</sub>, A<sub>t</sub>)]</i>