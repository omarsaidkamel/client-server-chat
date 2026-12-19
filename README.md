# Python Client–Server Chat

A local chat experiment combining Python sockets, threads and Tkinter desktop forms. The main server/client pair lets clients send text to a server window and receive messages sent by the server.

## Start with these files

| File | Role |
| --- | --- |
| [Server.py](Server.py) | Listens on the local hostname, port `1234`, and displays connected-client messages |
| [Client.py](Client.py) | Connects to the local hostname on port `1234` and opens a client window |
| [main.py](main.py) | Separate UI-only experiment |
| [chat.py](chat.py), [test_client.py](test_client.py) | Alternative unfinished experiments, not the documented runnable pair |

## Run locally

Use Python 3 with Tkinter installed and a graphical desktop. Start from the repository root so `chat.ico` can be found. Windows is the simplest match for the existing `iconbitmap()` calls.

In the first terminal:

```bash
python3 Server.py
```

In another terminal on the same computer:

```bash
python3 Client.py
```

On Windows, `python` may be the interpreter command instead of `python3`. No third-party Python imports are needed; the committed `venv/` is not required.

## Example walkthrough

1. Start the server before the client.
2. Send `Hello server` from the client and look for it in the server window.
3. Type a reply in the server window and send it to connected clients.
4. Open another client to explore multiple local connections.

The server displays client messages but does not automatically rebroadcast each client message to every other client.

## Scope

This is a local networking exercise, with no authentication, transport encryption or robust disconnect handling. Tkinter updates also happen from background threads. Keep it on a trusted local test machine. The alternative `chat.py`/`test_client.py` files have mismatched connection settings and unfinished code; `test_client.py` is not a passing automated test suite.

The bundled icon/button image are UI assets, not application screenshots.
