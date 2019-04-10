# Basic Installation
__TODO: Install from the github releases latest__

# Installation from Source
To install the detcord package from source follow these steps. It is advised you do this in a virtual environment.

__Build the virtual environment:__
```
python3 -m venv ../venv
source ../venv/bin/activate
```

__Install the requirements:__
```
pip3 install -r requirements.txt
```

__Build and Install Detcord:__
```
python3 setup.py build
python3 setup.py install
```

You may now call `detonate` from anywhere to start running actions.