Action functions are the commands that you can call on a host object. Combinations of these commands allow you to create
action functions that achieve complex tasks. This page documents the action functions that are available and how to use them
- [_host_.run(*args, **kwargs)](#hostrunargs-kwargs)
- [_host_.put(*args, **kwargs)](#hostputargs-kwargs)
- [_host_.get(*args, **kwargs)](#hostgetargs-kwargs)

## _host_.run(*args, **kwargs)

Run commands on the remote host.

> __Notes__ `stdin` can be passed into the program for scripts execution. Interactive mode does not shutdown stdin until the status has closed, do not use interactive with commands that read from stdin constantly (e.x. 'bash').

```python
def run(self, command: str, stdin=None, sudo=False, silent=True, interactive=False,
        connection=None, shell=False) -> dict:
```

### Arguments
- `command`     _(str)_:  The command to run on the remote host
- `stdin`       _(str, optional)_:  The stdin to be passed into the running process
- `sudo`        _(bool, optional)_: Whether or not the command should be run as sudo. _Defaults to False._
- `silent`      _(bool, optional)_: Whether or not to print the output coming from the hosts. _Defaults to False._
- `interactive` _(bool, optional)_: Whether or not the program requires further interaction. _Defaults to False._
- `connection`  _(paramiko.SSHClient, optional)_: The connection to use for the interaction
- `shell`       _(bool, optional)_: Whether to invoke a shell or not. May be required for certain commands to run. _Defaults to False._

### Returns
This function return the [standard return format](#standard-return-format).


## _host_.put(*args, **kwargs)
Push a local file (via SCP) onto the remote host.

```python
def put(self, local, remote, sudo=False, tmp=None) -> dict:
```

### Arguments
- `local` _(str)_: the local file path to send
- `remote` _(str)_: the remote location to store the file
- `sudo` _(bool, optional)_: Needed to copy the file into a privileged location
- `tmp` _(str, optional)_: If using sudo, the temporary location to write to, needs to be accessible to the unprivileged user. _Defaults to "/tmp/det_tmp_file"_

### Returns
This function return the [standard return format](#standard-return-format).

## _host_.get(*args, **kwargs)
Download a file (via SCP) from the remote host.

```python
def get(self, remote, local, sudo=False, tmp=None) -> dict:
```

### Arguments
- `remote` _(str)_: the remote location to get the file from
- `local` _(str)_: the local file path to save the file to
- `sudo` _(bool, optional)_: Needed to get the file from a privileged location
- `tmp` _(str, optional)_: If using sudo, the temporary location to write to, needs to be accessible to the unprivileged user. _Defaults to "/tmp/det_tmp_file"_

### Returns
This function return the [standard return format](#standard-return-format).

## Standard Return Format
All of the exposed action functions return a dictionary object containing information about the command that was run. This information is output in the following format.
```
{
    'host': host,        # The host that the command was run on
    'stdout': stdout,    # The stdout of the command
    'stderr': stderr,    # The stderr of the command
    'status': status,    # The status code of the command (exit code)
    'command': command   # The command that was run
}
```