# Setup

<!-- agent-hint
covers: registration, identity, platform side, Docker, troubleshooting
source: hivemind_telegram_bridge/__init__.py, hivemind_telegram_bridge/__main__.py, Dockerfile, docker-compose.yml
generated: none
verify: ! grep -oE -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/setup.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_telegram_bridge/__main__.py | tr -d "\"") | grep .
see: reference.md, index.md
-->

This page takes you from nothing to a reply on your Telegram chat.

## Start

```bash
git clone https://github.com/JarbasHiveMind/hivemind-telegram-bridge
cd hivemind-telegram-bridge
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow .
hivemind-telegram-bridge \
  --token <bot-token> \
  --host ws://127.0.0.1 \
  --port 5678
```

The command needs the identity file of step 2.

## Get a bot token

1. Open a chat with [@BotFather](https://t.me/BotFather) in Telegram.
2. Send `/newbot` and answer the questions.
3. Copy the token that BotFather gives.

A person who has the token controls the bot. Do not put it in a repository or an issue. The bridge takes the token from the `--token` option only, so other local users can see it in the process list.

The bridge gets messages from Telegram by long polling. It needs no open port, but it needs outbound HTTPS to Telegram.

## 1. Register the bridge on hivemind-core

On the machine of hivemind-core:

```bash
hivemind-core add-client --name telegram
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

`add-client` prints `Node ID`, `Access Key` and `Password`. A new client has no allowed message type:

```text
Allowed Message Types: (none — the client is DENIED on every message)
```

The bridge sends one type, `recognizer_loop:utterance`. `allow-msg` answers:

```text
Allowed 'recognizer_loop:utterance' for telegram
```

The replies need no `allow-msg`.

## 2. Store the identity

On the machine of the bridge:

```bash
hivemind-client --shared set-identity --key <access-key> --password <password> --host ws://127.0.0.1
```

The command ends with `identity saved: .../.config/hivemind/_identity.json`.

The `--shared` option is necessary. The bridge reads only `~/.config/hivemind/_identity.json`, not an identity of an application made with `--app` ([issue 17](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/issues/17)). Without that file it stops, also when you give the credentials as options:

```text
ValueError: refusing to pin a server key in the shared .../.config/hivemind/_identity.json: HIVEMIND-CRYPTO-1 §2 forbids an identity location shared by every application of this user. ...
```

Each program that reads this file uses the same node keys. To run two bridges on one machine, give each one its own `XDG_CONFIG_HOME`, for `set-identity` and for the bridge. `--site-id` does not separate identities.

## 3. Run the bridge

```bash
hivemind-telegram-bridge \
  --token <bot-token> \
  --host ws://127.0.0.1 \
  --port 5678
```

`--access-key`, `--password` and `--host` replace the stored values. `--port` defaults to 5678 and replaces the stored port also when you do not give it. Then send a message. The reply of the assistant arrives on the same Telegram chat.

## Run with Docker

The image has no identity file, so the container needs a volume with one. Build the image, write the identity to a volume, then start the bridge with the same volume:

```bash
docker build -t hivemind-telegram-bridge .
docker run --rm -v hivemind-telegram-bridge:/root/.config/hivemind --entrypoint hivemind-client hivemind-telegram-bridge --shared set-identity --key <access-key> --password <password> --host ws://hivemind-core
docker run --rm -v hivemind-telegram-bridge:/root/.config/hivemind \
  -e TELEGRAM_BOT_TOKEN=<bot-token> \
  -e HIVEMIND_HOST=ws://hivemind-core \
  hivemind-telegram-bridge
```

Set `HIVEMIND_HOST`, because the image default is `ws://127.0.0.1`. The image also reads these variables: `HIVEMIND_ACCESS_KEY`, `HIVEMIND_PASSWORD`, `HIVEMIND_PORT` (5678), `HIVEMIND_SITE_ID`, `HIVEMIND_LANG`, `EXTRA_ARGS` (more options).

`docker-compose.yml` sets the same variables and has no volume. Add the volume to the service before you use it:

```yaml
    volumes:
      - hivemind-telegram-bridge:/root/.config/hivemind
```

Declare `hivemind-telegram-bridge` under the top-level `volumes:` key, with `name: hivemind-telegram-bridge`, so that Compose uses the volume from the commands above.

## Troubleshooting

**No reply to any message.** Make sure that `allow-msg recognizer_loop:utterance` was run for this node ID. Without it, hivemind-core answers `hive.policy.denied`, and the bridge sends nothing to the Telegram chat.

**No reply to one message.** When no skill answers, the sender gets nothing ([issue 18](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/issues/18)).

**`RuntimeError: timed out waiting for handshake`.** The server does not answer, or the password is wrong. The bridge tries the handshake 10 more times and stops.

**The server key changed.** The bridge stores the key of hivemind-core at the first connection. A server that was installed again has a different key, and the bridge refuses it:

```text
ConnectionRefusedError: HiveMind refused this identity: the server Noise static key for 127.0.0.1:18472 does not match the pinned key. Run 'hivemind-client forget-server' if the master was reinstalled or replaced
```

If you installed the server again, remove the stored key. Give `--host` and `--port` to this command if they differ from the values in the identity file:

```bash
hivemind-client forget-server
```

```text
forgot pinned key for 127.0.0.1:18472
the next connection will trust and pin the key it sees
```

If you did not change the server, find out which machine answers at that address.

**The identity file of the bridge was deleted.** hivemind-core keeps the old key of the client. Run `hivemind-core reset-noise-pin <node-id>` on the server.

---

[Home](index.md) · [Next →](reference.md)
