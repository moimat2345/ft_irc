*This project has been created as part of the 42 curriculum by matnusko, nkuydin, mmubina.*

# ft_irc

## Description

**ft_irc** is an IRC (Internet Relay Chat) server written in **C++98**. The executable, `ircserv`, listens on a TCP port, requires a connection password, and lets many clients talk to each other at the same time, either in public channels or through private messages.

IRC is one of the first protocols for large-scale real-time communication. It works much like modern chat software such as Slack or Discord: users connect to a server, pick a nickname, join channels and exchange messages.

The goal of the project is to understand how a network server works at a low level:

- TCP sockets (`socket`, `bind`, `listen`, `accept`, `recv`, `send`).
- Non-blocking I/O driven by a **single `poll()`** loop that handles accepting, reading and writing for every client.
- Handling of partial and fragmented messages: TCP can split or merge lines, so each client has its own receive buffer and complete lines are extracted from it.
- Parsing and implementing a real text protocol (RFC 1459 / RFC 2812 style).

Our reference client is **[irssi](https://github.com/irssi/irssi)**. Only the server is implemented: there is no client and no server-to-server communication.

![IRC overview](image.png)

![Client / server model](Service-Client.png)

### Features

- Password-protected connections (`PASS`), nickname (`NICK`) and user (`USER`) registration.
- Several clients at once, no forking, no blocking.
- Public channels (names start with `#`) and private messages between users (`PRIVMSG`).
- Channel operators and regular members.
- Operator commands: `KICK`, `INVITE`, `TOPIC`, `MODE`.
- Channel modes:

  | Mode | Effect |
  |------|--------|
  | `i`  | Invite-only channel |
  | `t`  | Only operators can change the topic |
  | `k`  | Channel key (password) |
  | `o`  | Give or take channel operator privilege |
  | `l`  | Limit the number of users |

- Standard numeric replies (401, 403, 433, 461, 464, 482, ...) so that a regular IRC client behaves as it would on an official server.

### Supported commands

| Command | Purpose |
|---------|---------|
| `PASS <password>` | Authenticate with the server password |
| `NICK <nickname>` | Set or change nickname |
| `USER <user> <mode> <unused> :<realname>` | Set username and real name |
| `JOIN <#channel> [key]` | Join (or create) a channel |
| `PART <#channel>` | Leave a channel |
| `PRIVMSG <target> :<text>` | Message a user or a channel |
| `KICK <#channel> <nick>` | Remove a user from a channel (operator) |
| `INVITE <nick> <#channel>` | Invite a user to a channel (operator) |
| `TOPIC <#channel> [:<topic>]` | View or change the channel topic |
| `MODE <#channel> [+/-modes] [params]` | View or change channel modes (operator) |
| `QUIT [:<reason>]` | Disconnect |

### Project structure

| File | Role |
|------|------|
| `src/main.cpp` | Argument validation (port, password) and server start |
| `src/serveur.cpp` | Sockets, the `poll()` loop, accepting / reading / flushing / removing clients |
| `src/serveur_commands.cpp` | Command dispatch and the implementation of every IRC command |
| `src/client.cpp` | One connected user: receive and send buffers, registration state |
| `src/channel.cpp` | One channel: members, operators, invites, topic, modes, broadcast |
| `src/message.cpp` | Parsing of a raw line into a command and its parameters |
| `header/` | Headers of the classes above and shared includes / log macros |

More details are available in [architecture.md](architecture.md) (the `poll()` loop and the life of a message), [plan.md](plan.md) (project plan) and [devlog.md](devlog.md) (development log).

## Instructions

### Requirements

- A C++ compiler supporting C++98 (`c++`, `g++` or `clang++`) and `make`.
- A Unix-like system (Linux or macOS).
- For testing: `nc` (netcat) and/or an IRC client such as `irssi`.

### Compilation

```sh
make        # builds ./ircserv
make clean  # removes the object files
make fclean # removes the object files and the executable
make re     # fclean + all
```

The code is compiled with `-Wall -Wextra -Werror -std=c++98`.

### Execution

```sh
./ircserv <port> <password>
```

- `port`: the port to listen on (1-65535). IRC's standard port is 6667.
- `password`: the password every client must provide to connect (non-empty, no spaces).

Example:

```sh
./ircserv 6667 mypassword
```

Stop the server with `Ctrl+C`.

### Connecting with the reference client (irssi)

```sh
irssi
/connect 127.0.0.1 6667 mypassword
/join #42
/msg #42 hello everyone
```

### Testing with `nc`

```sh
nc -C 127.0.0.1 6667
PASS mypassword
NICK alice
USER alice 0 * :Alice Example
JOIN #42
PRIVMSG #42 :hello everyone
```

`-C` makes `nc` send `\r\n` line endings, as IRC expects.

To test **fragmented messages**, type part of a command, press `Ctrl+D`, then type the rest and press Enter. For example `com`, `Ctrl+D`, `man`, `Ctrl+D`, `d`, Enter. The server buffers the pieces and only processes the command once the full line has arrived:

```sh
nc -C 127.0.0.1 6667
# send "PA", Ctrl+D, "SS mypassword", Enter
```

### Operator commands example

The first user to join a channel becomes its operator:

```
JOIN #42
MODE #42 +it             # invite-only, only operators change the topic
MODE #42 +k secret       # set a channel key
MODE #42 +l 10           # limit to 10 users
MODE #42 +o bob          # make bob an operator
INVITE bob #42
KICK #42 bob
TOPIC #42 :Welcome to the channel
```

### Known limitations

- `PING` / `PONG` are not implemented (they are not required by the subject).
- `KICK` does not accept a reason.
- User modes and `MODE #channel b` (ban list) are not supported.

## Resources

### Documentation and references

- [RFC 1459 - Internet Relay Chat Protocol](https://datatracker.ietf.org/doc/html/rfc1459)
- [RFC 2812 - IRC: Client Protocol](https://datatracker.ietf.org/doc/html/rfc2812)
- [Modern IRC Client Protocol](https://modern.ircdocs.horse/)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- [Explanation of core socket functions](https://www.tutorialspoint.com/unix_sockets/socket_core_functions.htm)
- `man 2 socket`, `man 2 bind`, `man 2 listen`, `man 2 accept`, `man 2 recv`, `man 2 send`, `man 2 poll`, `man 2 fcntl`
- [irssi](https://github.com/irssi/irssi): the reference IRC client used for testing.
- Subject of the project: [ft_irc.en.subject (1).pdf](<ft_irc.en.subject (1).pdf>)

### Use of AI

AI (Claude, through Claude Code) was used as a **helper**, not as a replacement for understanding the code. It was used for:

- **Explaining concepts**: how `poll()` and non-blocking sockets work, how IRC messages and numeric replies are structured.
- **Code review**: reading the existing code to find bugs (for example NULL dereferences, iterator invalidation when erasing from a `std::map`, wrong MODE broadcast format) that we then fixed and tested ourselves.
- **Documentation**: helping to write and structure this README and the project notes.

The design of the server, the code and its testing were done by the team, and every line was reviewed and understood by us before being kept.
