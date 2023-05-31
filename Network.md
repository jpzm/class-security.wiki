# Introduction

## Port Scan

```python
host = sys.argv[1]
port = int(sys.argv[2])
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.settimeout(1)
try:
    s.connect((host, port))
    print(host, port, "open")
except ConnectionRefusedError:
    print(host, port, "closed")
except (TimeoutError, socket.timeout):
    print(host, port, "filtered")
except Exception as e:
    print(host, port, "?", e)
```

## Host Discovery

```python
DEFAULT_PORT = 80
network = sys.argv[1]
address = ipaddress.ip_network(network)
up = {}
down = {}
for addr in address:
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.settimeout(1)
    try:
        s.connect((addr.exploded, DEFAULT_PORT))
        up[addr] = DEFAULT_PORT
    except ConnectionRefusedError as e:
        up[addr] = e
    except Exception as e:
        down[addr] = e
for addr in up:
    print(addr)
```

## Traceroute

```python
import socket
```