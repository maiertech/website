---
title: T3 Code
description: How to use T3 code.
---

## Connecting to remote servers

### SSH

T3 Code connects to a remote server over SSH using the host entries in your existing SSH
configuration. On each connection, it installs or updates the server runtime in `~/.t3/runtime` on
the remote host and starts the server if it isn't already running. The server listens only on the
remote host's localhost, so you reach it only through the SSH connection from your development
machine. Phones and other devices can't connect to it directly. For that, use a different setup,
such as T3 Connect.
