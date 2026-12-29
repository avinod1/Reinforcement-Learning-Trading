# Reinforcement-Learning-Trading
A trading strategy that uses q-learning and SARSA to create an optimal action policy.
The final implementation uses an improved Q-Learning.

Built a custom Gymnasium trading environment with Short, Flat, and Long actions, incorporating
transaction costs on position switches, stop-loss rules, and opportunity cost for holding cash.

Trained and evaluated on historical SPY (S&P 500) data, growing the initial capital of $10,000 to
$15,625.89 (+56.26%) vs. $12,837.34 (+28.37%) for buy-and-hold baseline.

![Project screenshot](Q-Learning - highest return.jpg)
<p align="center">
  <img src="Q-Learning - highest return.jpg" alt="Project screenshot" width="500">
</p>
