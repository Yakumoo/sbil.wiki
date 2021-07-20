# Installation
```shell
pip install git+https://github.com/Yakumoo/sbil.git
```

# Quickstart
## Custom script
```python
from stable_baselines3 import SAC
from sbil import adversarial

model = SAC('MlpPolicy', 'CartPole-v1')
model = adversarial(model, demo_buffer='path/buffer.pkl') # decorate
model.learn(total_timesteps=10000) # imitation learning process
```

## Provided script
`my_config.yaml`:
```yaml
env:
    id: CartPole-v1

learner:
    class: SAC
    policy: MlpPolicy

algorithm:
    demo: adversarial
    demo_buffer: path/buffer.pkl

learn:
    total_timesteps: 100000
```
```shell
python -m still.learn -c path/my_config.yaml
```