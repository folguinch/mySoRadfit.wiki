# Create a model
The easiest way to configure a model is through configuration files.

## From configuration files
There are 3 types of configuration files required to start your model. The first one contains the general settings of the model, like the model name. If the names of the other two configuration file names are included these files are loaded. The second configuration file includes the model physical parameters which depend on the type of physical model you want to fit. The third configuration file includes the setup of your radiative transfer code.

To create a model from a configuration file:
```python
from mySoRadfit import Model

# Configuration file
config = 'configuration.cfg'

# Load model
model = Model('model_name', config=config)
```
The `model_name` is optional and takes precedence over the model name in the configuration file.

The model configuration should include a section for each source in the model with its location. Each source can have its own `param` configuration file. A basic configuration file should include the following:
```cfg
[DEFAULT]
name = model_name
setup = setup.cfg
params = params.cfg

[source]
loc = 0 0 0
```

Examples of configuration files can be found in the `config` directory.

### `argparse` action
If you use the `argparse` python package you can use the `ModelfromConfig` class to load your model from a file name given through the command line:
```python
import argparse
from mySoRadfit import ModelfromConfig
...
parser = argparse.ArgumentParser()
parser.add_argument('model', action=ModelfromConfig, help='Model configuration file')
...
```