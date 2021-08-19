# Demonstration based control
In this category, the learner imitates given a set of demonstrations. Thus, the input is a ReplayBuffer containing the set of state-action pairs. For some algorithms, you can use `state_only` option to imitate from observations only.
The environment wrapper `AbsorbingState` is provided. It could be useful to learn whether reaching a particular [absorbing state](https://arxiv.org/abs/1809.02925) is a desired behaviour.

- `bc`: Behavioural cloning (BC), the BC process happens in `bc` not in `learn`, so you can easily do a BC initialization.
- `adversarial`: [GAIL](https://proceedings.neurips.cc/paper/2016/file/cc7e2b878868cbae992d1fb743995d8f-Paper.pdf) [DAC](https://arxiv.org/abs/1809.02925) [PURL](https://arxiv.org/abs/1911.00459)
- `double_buffer`: [SQIL](https://arxiv.org/abs/1905.11108)
- `dril`: [DRIL](https://openreview.net/forum?id=rkgbYyHtwB)
- `gmmil`: [GMMIL](https://www-users.cs.umn.edu/~hspark/mmd.pdf)
- `red`: [RED](https://arxiv.org/abs/1905.06750)
- `pwil`: [PWIL](https://arxiv.org/abs/2006.04678)
- `oril`: [ORIL](https://arxiv.org/abs/2011.13885)
- `value_dice`: [ValueDICE](https://arxiv.org/abs/1912.05032v1) [SoftDICE](https://arxiv.org/abs/2106.03155v1) [IQ-Learn](https://arxiv.org/abs/2106.12142)
- `awac`: [AWAC](https://arxiv.org/abs/2006.09359v6), this is not an imitation algorithm and the rewards of the demo_buffer matter.
