Detcord implements several callback functions so that you may have tasks executed at certain times. An example use case (and the reason why its implemented) is for logging. You may log whenever detcord does anything.

The four callbacks implemented by detcord are:
- [on_detcord_begin(*arg, **kwargs)](#on_detcord_begin)
- [on_detcord_action(*arg, **kwargs)](#on_detcord_action)
- [on_detcord_action_fail(*arg, **kwargs)](#on_detcord_action_fail)
- [on_detcord_end(*arg, **kwargs)](#on_detcord_end)


## Implementing the callbacks
You may implement any of the callbacks by defining the functions in your [detfile](https://github.com/micahjmartin/detcord/wiki/Creating-a-Detfile).

> Note: The `begin` and `end` callbacks are called from `bin/detonate`. The `action` and `action_fail` are called from the `@action` decorator. The decorator calls `__main__.on_detcord_action()`. If you are loading detcord through your own python code, try to make sure that you call `begin` and `end` and import `action` and `action_fail` from the detfile.


## on_detcord_begin(*arg, **kwargs)
This callback is called right before an `@action` is run. This function is called in `detonate` right before it starts executing actions.

```python
def on_detcord_begin(detfile="", hosts=[], actions=[], threading=False):
```

### Arguments
- `detfile`     _(str)_:  The file location of the detfile that is being called
- `hosts`       _(list)_:  An array of the hosts that the actions are being run against
- `actions`     _(list)_:  An array of the actions that are being run
- `threading`   _(bool)_: Whether or not the actions are being threaded


## on_detcord_action(*arg, **kwargs)
(detfile=None, host=None, action=None)

## on_detcord_action_fail(*arg, **kwargs)
(detfile=None, host=None, action=None, exception=None)

## on_detcord_end(*arg, **kwargs)
(detfile="")
