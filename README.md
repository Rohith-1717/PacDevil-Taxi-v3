# PacDevil-Taxi-v3

This project uses PPO from Stable-Baselines3 to train an agent on the Taxi-v3 environment. The goal is for the taxi to learn how to pick up and drop off the passenger with fewer mistakes and finish the episode faster.
We used PPO instead of DQN because PPO is generally more stable and easier to train with in SB3. It handles randomness better, doesn’t need replay buffers or target networks, and is less likely to explode when training. Since this task was mainly about understanding RL behavior, PPO made the experiments easier to observe and compare.
