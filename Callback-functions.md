Detcord implements several callback functions so that you may have tasks executed at certain times. An example use case (and the reason why its implemented) is for logging. You may log whenever detcord does anything.

The four callbacks implemented by detcord are:
- [on_detcord_begin(*args, **kwargs)](#on_detcord_beginargs-kwargs)
- [on_detcord_action(*args, **kwargs)](#on_detcord_actionargs-kwargs)
- [on_detcord_action_fail(*args, **kwargs)](#on_detcord_action_failargs-kwargs)
- [on_detcord_end(*args, **kwargs)](#on_detcord_endargs-kwargs)


## Implementing the callbacks
You may implement any of the callbacks by defining the functions in your [detfile](https://github.com/micahjmartin/detcord/wiki/Creating-a-Detfile).

> Note: The `begin` and `end` callbacks are called from `bin/detonate`. The `action` and `action_fail` are called from the `@action` decorator. The decorator calls `__main__.on_detcord_action()`. If you are loading detcord through your own python code, try to make sure that you call `begin` and `end` and import `action` and `action_fail` from the detfile.


## on_detcord_begin(*args, **kwargs)
This callback is called right before the first `@action` is run. This function is called in `detonate` right before it starts executing actions.

```python
def on_detcord_begin(detfile="", hosts=[], actions=[], threading=False):
```

### Arguments
- `detfile`     _(str)_:  The file location of the detfile that is being called
- `hosts`       _(list)_:  An array of the hosts that the actions are being run against
- `actions`     _(list)_:  An array of the actions that are being run
- `threading`   _(bool)_: Whether or not the actions are being threaded


## on_detcord_action(*args, **kwargs)
This callback is called whenever an `@action` is completed.

> `return_value` will always be `None` unless `silent` is specified in the [environment](Detfile-Environment).

```python
def on_detcord_action(host="", action="", return_value=None):
```

### Arguments
- `host`        _(str)_:  The name of the host that the action was run against
- `action`      _(str)_:  The name of the action that was being run
- `return_value` _(obj)_: The return value of the function.`None`

## on_detcord_action_fail(*args, **kwargs)
This callback is called whenever an `@action` fails.

```python
def on_detcord_action_fail(host="", action="", exception=None):
```

### Arguments
- `host`        _(str)_:  The name of the host that the action was run against
- `action`      _(str)_:  The name of the action that was being run
- `exception`   _(Exception)_:  The exception that was raised by the action

## on_detcord_end(*args, **kwargs)
This callback is called whenever a detfile is finished running.

```python
def on_detcord_end(detfile=""):
```

### Arguments
- `detfile`     _(str)_:  The file location of the detfile that was called