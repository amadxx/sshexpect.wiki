# sshexpect

Welcome to the `sshexpect` wiki!

This library adapts `pexpect` to work with `asyncssh` and `paramiko`

## Installation 
```shell
pip install git+https://github.com/amadxx/sshexpect.git
```

## `sshexpect.spawn`

### General syntax

```python
sshexpect.spawn(connection, command, *args, **kw)
```

### asyncssh

#### Usage example

```python
connection = await asyncssh.connect(...)

child = await sshexpect.spawn(connection, "bash")

await child.expect(...)
child.sendline(...)

child.terminate()
```

### paramiko

#### Usage example

```python
connection = paramiko.SSHClient()
connection.connect(...)

child = sshexpect.spawn(connection, "bash")

child.expect(...)
child.sendline(...)

child.terminate()
```

#### Arguments
- `connection`: (`paramiko.SSHClient`) object which represents SSH connection.
- `command`: (`str`) a shell command to execute.
- `window_size`: (optional `str`) window size for this session.
- `max_packet_size`: (optional `int`) max packet size for this session.
- `term`: (optional `str`) the terminal type to emulate (for example, `'vt100'`)
- `width`: (optional `int`) width (in characters) of the terminal screen
- `height`: (optional `int`) height (in characters) of the terminal screen



