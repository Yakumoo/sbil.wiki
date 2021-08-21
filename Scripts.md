Sbil provides some useful scripts. To make it work, a yaml configuration file is required.

# Configuration file

```yaml
env: # REQUIRED
    gym package: my_gym_module # the module name to import if needed
    id: my_env-v0 # REQUIRED: The environement id
    # add additional arguments to the env maker
    my_arg: 42
    # wrapper options
    # If they are not specified, they are not applied.
    max_episode_steps: 1500 # time limit
    TimeLimitAware: false # use TimeLimitAware wrapper or not
    AbsorbingState: true # use AbsorbingState wrapper or not
    normalize: # VecNormalize arguments
        training: true # example
    n_envs: 2 # Number of environments to process
    VecEnv: Dummy # Either Dummy, SubProc

learner:
    class: SAC # REQUIRED: Stable Baselines model class
    policy: # REQUIRED:
        class: MlpPolicy # policy class
        load: path/policy.zip # policy to load
    # alternative one-liner without load:
    # policy: MlpPolicy
    load: path/model.zip # learner to load
    # additional arguments
    batch_size: 512 # example
    # optional: load a replay buffer
    # set to true if it can be deduced from demo_buffer in algorithm
    load_replay_buffer: path/buffer.pkl

algorithm:
    # choose decorator from a category, alternatives:
    # goal: rce
    # query: dagger
    demo: adversarial
    # additional arguments for the decorator
    demo_buffer: path/demo_buffer.pkl
    state_only: false # example

learn:
    total_timesteps: 1000000
    # additional arguments
    callback: # you can use multiple callbacks
        EvalCallback:
            n_eval_episodes: 2
            deterministic: true
    # optional: pretrain with behavioural cloning initialization
    # If demo_buffer can be deduced fro algorithm, you can directly give
    # the gradients_steps value instead of the dict 
    pretrain:
        gradients_steps: 1000
        demo_buffer: path/demo_buffer.pkl # you can omit if it can be deduced 

save:
    learner: # save the leaner given the path
    policy: # save the policy given the path
    buffer: # save the replay buffer if off policy
    env: # save env if VecNormalize

evaluate:
    # You must specify either learner: load or learner: policy: load, the policy has the priority
    # Otherwise, the learner is loaded from scratch (not trained).
    # https://github.com/DLR-RM/stable-baselines3/blob/master/stable_baselines3/common/evaluation.py
    deterministic: true
    n_eval_episodes: 2

tune:
    log:
    n_jobs:
    learner: # hyperparameters of the learner to tune
    algorithm: # hyperparameters of the algorithm to tune


# Define your classes, functions and variables, for example
# You can define your custom callback or policy
# Specify a python script .py or use | and write your python code
# available modules are:
#   numpy as np
#   torch as th
#   stable_baselines3 as sb
#   pandas as pd
declare: |
    a = 2
    def b():
        print("sbil", np.arange(2))
```
You can set `ok: false` to an optional key to disable it with one line
# Learn
Train a learner with an algorithm.

Required: `env`, `learner`
Optional: `algorithm`, `learn`, `save`, `declare`
```
python -m sbil.learn -c path/my_config.yaml
```

# Evaluate
Evaluate a learner.

Required: `env`, `leaner`, `evaluate`
Optional: `declare`
```
python -m sbil.evaluate -c path/my_config.yaml
```
# Tune
Tune a learner and an algorithm.

Required: `env`, `leaner`, `tune`
Optional: `algorithm`, `declare`
```
python -m sbil.tune -c path/my_config.yaml
```



Maybe add `generate_demo`