# Q-Learning and Deep Q-Learning

### What is Q-Learning?

Q-learning is a type of reinforcement learning where the agent learns by directly interacting with the environment. By doing so, the agent aims to find the optimal policy. As the agent spends more time interacting with the environment, it updates Q-values. 

### What are Q-Values?

Q-values represent the quality of a certain state and action pair. It tells us how good it is to take an action _a_ from state _s_. Q-values estimate how much additional reward is attainable through all remaining steps of current episode if the agent is in state _s_ and takes action _a_. In other words, Q-values are the current estimates of sum of future rewards. 

### How are Q-Values Stored?

In Q-learning, Q-values are stored in a Q-table. There is one row for every state, and one column for every possible action from that state. The Q-table represents the agent's policy.

### How are Q-Values Calculated?

Q-values are calculated using the Bellman Equation: 

![](https://github.com/vmtang11/deep_rl_atari/blob/main/videos/bellman.png)

The Bellman Equation determines how the Q-values for the previous state are updated based on what the agent learns from moving from the previous state into the next state. The part inside the parenthesis is called the temporal difference equation. It helps adjust the old Q-value by accounting for the immediate reward _r<sub>t</sub>_, the discount factor _gamma_, the largest possible Q-value for any action in the next state, and the Q-value for the current state and action. The discount factor falls between 0 and 1 and determines how much the agent should care about the near future (0) or the far future (1). We take the max Q-value for the next state and action because the agent now knows how good taking the action from the previous state actually ended up being. This gives us the temporal difference value, which is then multiplied by the learning rate to update the prior state and action's Q-value. The learning rate falls between 0 and 1 and determines by how much to update the Q-value.

In summary, the Bellman Equation is the key to reinforcement learning. It determines how Q-values for the previous state are updated based on what the agent learns from taking action _a_ from state _s_. 

### Deep Q-Learning

Deep Q-learning uses a deep neural network (deep q-network) to estimate the optimal Q-value function. It inputs the states and outputs the estimated Q-values for each possible action from that state. When working with the Atari Games, the state is represented by the game pixels. 

### Resources
* [Foundations of Q-Learning](https://www.youtube.com/watch?v=__t2XRxXGxI)
* [Deep Q-Learning](https://www.youtube.com/watch?v=wrBUkpiRvCA)