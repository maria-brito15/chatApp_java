# ChatApp Java

[Português](README.md) · **English**

A terminal chat for multiple users in real time, built in Java with TCP sockets and threads. It was my first Java project. The interface is in Portuguese.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)

## Features

- Multiple clients connected at once, each on its own thread
- Messages broadcast to everyone connected
- Commands to get help, leave and shut down the server
- Handling of lost connections and network errors

## Getting started

```bash
git clone https://github.com/maria-brito15/chatApp_java.git
cd chatApp_java
```

```bash
javac *.java
java Server      # terminal 1
java Cliente     # one terminal per user
```

The server uses port `18126`. To connect from another machine on the network, change `hostname` in `Cliente.java` to the server's IP.

## Project structure

```
Server.java                   # accepts connections and keeps the client list
ClientHandler.java            # serves one client on the server
DesligarHandler.java          # shuts down the server with /fechar
Cliente.java                  # connects and sends messages
ReceberMensagemHandler.java   # receives messages on the client
```

## Commands

| Where | Command | Action |
|---|---|---|
| Client | `/ajuda` | Shows the commands |
| Client | `/sair` | Leaves the chat |
| Server | `/fechar` | Shuts down the server and all connections |

---

Developed by [Maria Brito](https://mariabdev.netlify.app/)
