Your detfile must contain an `env` that is a dictionary. This environment allows you to specify several needed and optional values that control how detcord will operate.

A basic `env` will look similar to this:
```python
env = {}
env['hosts'] = ['192.168.1.2', '192.168.1.3']
env['user'] = 'root'
env['pass'] = 'toor'
```

The `env` however is capable of supporting many different options outlined below.


- [`hosts` _required_](#hosts) - An array of hosts to run the actions against.
- [`user` _required_](#user) - The default username to use on each host.
- [`pass` _required_](#pass) - The default password to use on each host.
- [`threading` _optional_](#threading) - Whether or not to thread the actions. Each host gets one thread.
- [`silent` _optional_](#silent) - Whether or not to allow actions to print.


## Silent
You may set 'silent' in the `env` to prevent actions from printing to stdout and stderr. To get the output of the detcord actions, implement the [`on_detcord_action` callback](Callback-functions).

```python
env['silent'] = True
```
