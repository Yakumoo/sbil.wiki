# Welcome to the sbil wiki!

Sbil stands for Stable Baselines Imitation Learning. It is an imitation learning library based on the [Stable Baselines](https://github.com/DLR-RM/stable-baselines3) framework.

The core idea is to decorate a Stable Baseline learner (or model) object with an imitation learning algorithm to enable a seamless training process. Methods like `train` or `ReplayBuffer.sample` are overwritten in order to change the training process and the reward function.

Three main categories of algorithm are proposed: [demo](https://github.com/Yakumoo/sbil/wiki/Demo), [goal](https://github.com/Yakumoo/sbil/wiki/Goal) and query.
Some scripts are provided for training and tuning.