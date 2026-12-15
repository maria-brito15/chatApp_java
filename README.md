# ChatApp Java

**Português** · [English](README.en.md)

Chat de terminal para vários usuários em tempo real, feito em Java com sockets TCP e threads. Foi meu primeiro projeto em Java.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)

## Funcionalidades

- Vários clientes conectados ao mesmo tempo, cada um em sua thread
- Mensagens retransmitidas a todos os conectados
- Comandos para pedir ajuda, sair e encerrar o servidor
- Tratamento de perda de conexão e de erros de rede

## Como executar

```bash
git clone https://github.com/maria-brito15/chatApp_java.git
cd chatApp_java
```

```bash
javac *.java
java Server      # terminal 1
java Cliente     # um terminal para cada usuário
```

O servidor usa a porta `18126`. Para conectar por outra máquina da rede, altere o `hostname` em `Cliente.java` para o IP do servidor.

## Estrutura do projeto

```
Server.java                   # aceita conexões e mantém a lista de clientes
ClientHandler.java            # atende um cliente no servidor
DesligarHandler.java          # encerra o servidor com /fechar
Cliente.java                  # conecta e envia mensagens
ReceberMensagemHandler.java   # recebe mensagens no cliente
```

## Comandos

| Onde | Comando | Ação |
|---|---|---|
| Cliente | `/ajuda` | Mostra os comandos |
| Cliente | `/sair` | Sai do chat |
| Servidor | `/fechar` | Encerra o servidor e as conexões |

---

Desenvolvido por [Maria Brito](https://mariabdev.netlify.app/)
