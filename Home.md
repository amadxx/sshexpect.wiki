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

#### Arguments
- `connection`: `asyncssh.SSHClientConnection` Object which represents SSH connection (required).
- `command`: `str` A shell command to execute (required).
- `bufsize`: `int` Buffer size to use when feeding data from a file to stdin
- `subsystem`: `str` The name of a remote subsystem to start up.
- `env`: The  environment variables to set for this session.
- `send_env`: A list of environment variable names to pull from `os.environ` and set for this session.
- `term_type`: `str` The terminal type to set for this session.
- `term_size`: The terminal width and height in characters and optionally the width and height in pixels
- `encoding`: `str` The Unicode encoding to use for data exchanged on this session.
- `errors`:  `str` The error handling strategy to apply on Unicode encode/decode
- `window`: `int` The receive window size for this session
- `max_pktsize`: `int` The maximum packet size for this session.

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
- `encoding`: `str` The Unicode encoding to use for data exchanged on this session.
- `errors`:  `str` The error handling strategy to apply on Unicode encode/decode




