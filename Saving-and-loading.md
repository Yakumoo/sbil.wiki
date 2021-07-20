# Saving
```python
leaner.save('path/learner.zip')
```
This will save additional modules as well for algorithms like `adversarial` (discriminator) for instance.

# Loading
When loading a learner, its methods are back to the originals. Thus, you need to decorate after loading to resume an imitation training. Here is how to do:
## Algorithms without any additional modules
For simple algorithms without any additional modules like `bc`, `gmmil`, `double_buffer`, you can simply do:
```python
learner = SAC.load(`path/learner.zip`, env=env)
learner = double_buffer(learner, demo_buffer='path/demo_buffer.pkl')
```
## Algorithms with additional modules
For more complex algorithms with additional modules like `adversarial` (discriminator), `red` (rnd), you might want to load the saved modules. Otherwise, they are initialised from scratch (not trained).
```python
learner_path = `path/learner.zip`
learner = SAC.load(learner_path, env=env) # load learner
learner = adversarial(learner, demo_buffer='path/demo_buffer.pkl', load=learner_path) # load discriminator
```