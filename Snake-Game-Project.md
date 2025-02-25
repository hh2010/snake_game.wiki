# Overview
I wanted to learn about how to teach computers to solve games. So I worked with AI tools to make a Python version of the snake game, and implement some "reinforcement learning" algorithms to solve it and track/visualize results.

# Game setup
It is the classic snake game where it starts off as one square going in one direction and you use the arrow keys to change direction and guide it toward eating food that randomly pops up. When the snake hits a wall or itself, the game is over.

[add screenshot of game]

The game state, actions, and rewards are all tracked by the code. It can be played either in GUI or programmatically.

[show a Q-table, here or in later section]

# Metrics
Tracked metrics are total score, time elapsed, and number of actions taken.

For now I am just focusing on total score. Specifically, it will be the test score of a given generated model.

# Approach 1: Q-Learning from Scratch
Q-Learning is a type of reinforcement learning algorithm that maximizes this equation:

It takes essentially random actions until it gathers data on states, actions, and rewards, such that it follows the path toward maximum cumulative reward. I wanted to see how I can iterate on this simple algorithm, written from scratch, to improve the game score.

## Initial Assumptions

```
alpha=0.1,
gamma=0.9,
epsilon=1.0,
epsilon_decay=0.995,
epsilon_min=0.01,
num_episodes=5000,
```

food reward = +10
die reward = -10

Still thinking these through

## Attempts

Just going to list out the things I tried and the score they had:
* Out of the box: 400? 
* Add randomization: no change
