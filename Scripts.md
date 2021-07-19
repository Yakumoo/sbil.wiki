# Learn

```yaml
env: # REQUIRED
    import: my_gym_module # the module name to import if needed
    id: my_env-v0 # REQUIRED: The environement id
    # add additional arguments to the env maker
    my_arg: 42
    # wrapper options
    # If they are not specified, they are not applied.
    max_episode_steps: 1500 # time limit
    TimeLimitAware: false # use TimeLimitAware wrapper or not
    AbsorbingState: true # use AbsorbingState wrapper or not
    normalize: # dict: parse arguments to VecNormalize
        training: true # example
    n_envs: 2 # Number of environments to process
    VecEnv: Dummy # Either Dummy, SubProc

learner: # REQUIRED
    class: SAC # REQUIRED: Stable Baselines model class
    policy: # REQUIRED:
        class: MlpPolicy # policy class
        load: path/policy.zip # policy to load
    # alternative one-liner without load:
    # policy: MlpPolicy
    load: path/model.zip # learner to load
    # additional arguments
    batch_size: 512 # example

algorithm: # optional
    # choose decorator from a category
    # alternatives:
    # goal: rce
    # query: dagger
    demo: adversarial
    # additional arguments to parse to the decorator
    demo_buffer: path/demo_buffer.pkl
    state_only: false # example
```

# Evaluate

# Tune

# Configuration file