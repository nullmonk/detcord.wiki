To install the detcord package from source follow these steps. It is advised you do this in a virtual environment.

__Build the virtual environment:__
```
python3 -m venv ../venv
source ../venv/bin/activate
```

## Install from Github

```
pip3 install git+https://github.com/micahjmartin/detcord
```

## Install from directory
__Install the requirements:__
```
pip3 install -r requirements.txt
```

__Build and Install Detcord:__
```
python3 setup.py build install
```

You may now call `detonate` from anywhere to start running actions.