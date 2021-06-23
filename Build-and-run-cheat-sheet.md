## Prerequisites

1. Install rust

    ```bash
    $ brew install rust
    ```

2. Install GNU grep

    ```bash
    $ brew install ggrep
    ```

3. Alias `grep` to `ggrep`, in `.bash_profile`

    ```bash
    alias grep="ggrep"
    ```
## Build the client
1. Build the chat example

    ```bash
    $ make LOG_LEVEL=TRACE RUN_AFTER_BUILD=false V=1 chat
    ```

## Tail the logs to filter out libp2p chatter

```bash
$ tail -F data/chat.log | grep --line-buffered -E -v 'behavior\.nim|gossipsub\.nim|libp2p|protobuf\.nim|scoring\.nim'
```

## Run chat

```bash
$ build/chat
```

## Run chat for specific topic

```bash
$ build/chat --waku-content-topic:"/toy-chat/2/nim-status-client-test/proto"
```

## Run chat with specific log-level

```bash
$ build/chat --waku-content-topic:"/toy-chat/2/nim-status-client-test/proto" --log-level=trc
```