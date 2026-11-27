# Chat-app: Peer-to-Peer Chat with Leader Election

A peer-to-peer chat app in Python. Peers can send a message to one peer or broadcast to all.
The app also simulates distributed leader election: one peer is the leader, and if it dies the others elect a new one.

Built as a B.Tech semester 6 Distributed Systems course project (team of 4). The project report is in `DS project - Final.pdf`.

## How it works

- A new peer always connects to the leader first. The leader tells it about the other peers.
- If the leader is lost, the remaining peers elect a new leader with an election algorithm.
- Each peer runs on a single thread. It uses `select` to wait on all its sockets and on stdin at the same time.
- Messages go over TCP sockets.

Election algorithms in `election_consensus/`:

| Class | File |
|---|---|
| `BullyAlgorithm` (default) | `bully_algorithm.py` |
| `TCPConnectionElection` | `tcp_connection.py` |
| `Paxos` | `paxos.py` |
| `Raft` | `raft.py` |

The algorithm is chosen in `components/node.py` (`self.election_manager = BullyAlgorithm(...)`).

### Adding a new election algorithm

The class takes the network as a parameter and implements:

- `process_election_msg(msg)`: called when an election message arrives.
- `check_win()`: called every second, or whenever the state changes.
- `start_election()`: called to start an election.

## Setup

Requires Python 3 and `tabulate` (`pip install tabulate`). Tested on Pop!_OS; it should work on any Linux.

Start the first (genesis) node:

```
python3 main.py [PORT]
```

Add more peers by pointing them at the leader's port:

```
python3 main.py [LEADER_PORT] [PORT]
```

## Commands (type in a running peer)

| Command | What it does |
|---|---|
| `list` | List known peers (id, port) |
| `myport` | Print this peer's port |
| `leader` | Print the leader's id and port |
| `send <id> <message>` | Send a message to one peer |
| `broadcast <message>` | Send a message to all peers |
| `help` | Show the commands |
| `terminate` | Close this peer |
