# Minitalk

A C client and server that exchange messages through Unix signals.
The client encodes a string bit by bit using `SIGUSR1` and `SIGUSR2`.
The server decodes the signals into characters.

```sh
make
./server
```

In a second terminal, pass the PID printed by your own local server:

```sh
./client <server-pid> "hello"
```

The output appears in the server terminal. The separate `make bonus`
target builds `client_bonus` and `server_bonus`, which include a
signal-based acknowledgement flow.

If a newer compiler stops on unused-variable warnings, run
`make FLAGS='-Wall -Wextra'`. The local client-to-server smoke check
used this fallback successfully.
