# Setup

<!-- agent-hint
covers: bot token, registration, identity, chat limits, Docker, troubleshooting
source: hivemind_telegram_bridge/__init__.py, hivemind_telegram_bridge/__main__.py, Dockerfile, docker-compose.yml
generated: none
verify: ! grep -ohE -e "hivemind-telegram-bridge( +-{2}[a-z-]+( +<[a-z-]+>)?)+" -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/setup.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_telegram_bridge/__main__.py | tr -d "\"") | grep .
see: reference.md, index.md
-->

This page takes you from nothing to a reply on your Telegram chat.

## Short form

On the machine of hivemind-core:

```bash
hivemind-core add-client --name telegram
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

On the machine of the bridge:

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow hivemind-telegram-bridge
hivemind-client --app telegram-bridge set-identity --key <access-key> --password <password> --host ws://<hivemind-host>
hivemind-telegram-bridge --token <bot-token>
```

## Before you start

You need a hivemind-core with an agent behind it. To install and start hivemind-core, use Python 3.11 or later:

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow hivemind-core
hivemind-core listen
```

The default agent is OpenVoiceOS. hivemind-core connects to the OVOS message bus on `127.0.0.1:8181`. With no agent, a message gets no reply. The [HiveMind quickstart](https://jarbashivemind.github.io/HiveMind-community-docs/quickstart/) gives the server steps.

## Get a bot token

1. Open a chat with [@BotFather](https://t.me/BotFather) in Telegram.
2. Send `/newbot` and answer the questions.
3. Copy the token that BotFather gives.

A person who has the token controls the bot. Do not put it in a repository or an issue. The bridge takes the token from the `--token` option only, so other local users can see it in the process list.

The bridge gets messages from Telegram by long polling. It needs no open port, but it needs outbound HTTPS to `api.telegram.org`.

## 1. Register the bridge on hivemind-core

On the machine of hivemind-core:

```bash
hivemind-core add-client --name telegram
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

`add-client` prints `Node ID`, `Access Key` and `Password`. A client that you add has no allowed message type:

```text
Allowed Message Types: (none — the client is DENIED on every message)
```

The bridge sends one message type, `recognizer_loop:utterance`. `allow-msg` answers:

```text
Allowed 'recognizer_loop:utterance' for telegram
```

The replies go to the bridge without an `allow-msg`. That command controls only what a client sends.

## 2. Store the identity

On the machine of the bridge:

```bash
hivemind-client --app telegram-bridge set-identity --key <access-key> --password <password> --host ws://<hivemind-host>
```

The command stores the credentials in `~/.config/hivemind/telegram-bridge/_identity.json`. If `XDG_CONFIG_HOME` is set, it replaces `~/.config` in each path on this page.

You can skip this step and give `--access-key`, `--password` and `--host` to the bridge. Other local users can then see the password in the process list.

The bridge keeps its own files in `~/.config/hivemind/telegram-bridge/`: its encryption key and the pinned key of hivemind-core. Keep this directory.

If that directory has no `_identity.json` and the shared `~/.config/hivemind/_identity.json` exists, the bridge uses the shared file. It then logs a warning.

## 3. Run the bridge

```bash
hivemind-telegram-bridge --token <bot-token>
```

The log shows `== connected to HiveMind` and then `== listening to Telegram`. Send a message to the bot. The reply of the assistant arrives on the same Telegram chat.

`--access-key`, `--password` and `--host` replace the stored values. The bridge does not read the stored port. It uses port 5678, or the value of `--port`.

At each start, the bridge logs a warning about `allow-msg`. The warning also names `speak`. The bridge does not send `speak`, so it needs no grant for it.

## Limit the chats

Give `--allowed-chat` one time for each chat that can use the bot:

```bash
hivemind-telegram-bridge --token <bot-token> \
  --allowed-chat <chat-id> \
  --allowed-chat <other-chat-id>
```

To find the ID of a chat, start the bridge with debug logs and an ID that matches no chat:

```bash
OVOS_DEFAULT_LOG_LEVEL=DEBUG hivemind-telegram-bridge --token <bot-token> --allowed-chat 0
```

Send a message from the chat. The log shows `ignoring message from non-allowed chat <chat-id>`. Stop the bridge and start it with that ID.

## Two bridges on one machine

Two bridges of one user share the directory `~/.config/hivemind/telegram-bridge/` and its key. Give each one its own `XDG_CONFIG_HOME`, for `set-identity` and for the bridge. `--site-id` does not separate identities.

## Run with Docker

The image comes from the `Dockerfile` of the repository. Build it and start the bridge:

```bash
git clone https://github.com/JarbasHiveMind/hivemind-telegram-bridge
cd hivemind-telegram-bridge
docker build -t hivemind-telegram-bridge .
docker run --rm -v hivemind-telegram-bridge:/root/.config/hivemind \
  -e TELEGRAM_BOT_TOKEN=<bot-token> \
  -e HIVEMIND_ACCESS_KEY=<access-key> \
  -e HIVEMIND_PASSWORD=<password> \
  -e HIVEMIND_HOST=ws://<hivemind-host> \
  hivemind-telegram-bridge
```

The volume keeps the key of the bridge. Without it, a replacement container makes a different key, and hivemind-core refuses it.

Set `HIVEMIND_HOST`, because the image default is `ws://127.0.0.1`. The image also reads these variables: `HIVEMIND_PORT` (default 5678), `HIVEMIND_SITE_ID`, `HIVEMIND_LANG` and `EXTRA_ARGS` (more options, for example `--allowed-chat <chat-id>`).

`docker-compose.yml` sets the token, the credentials, the host, the port, the site ID and the language. Its default host is `ws://hivemind-core`. It sets no `EXTRA_ARGS` and no volume. Add the volume to the service before you use it:

```yaml
    volumes:
      - hivemind-telegram-bridge:/root/.config/hivemind
```

Declare `hivemind-telegram-bridge` under the top-level `volumes:` key, with `name: hivemind-telegram-bridge`. Compose then uses the volume of the `docker run` command.

## Troubleshooting

**No reply to any message.** Make sure that `allow-msg recognizer_loop:utterance` was run for this node ID. Without it, hivemind-core answers `hive.policy.denied`, and the bridge sends nothing to the Telegram chat. Also make sure that the agent of hivemind-core is running.

**No reply to one message.** When no skill speaks an answer, the sender gets nothing ([issue 18](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/issues/18)).

**`NodeIdentity not set, please pass key and password or call 'hivemind-client set-identity'`.** The bridge has no access key or no password. Do step 2.

**`host not set, please pass host and port or call 'hivemind-client set-identity'`.** The bridge has no host. Do step 2, or give `--host`.

**`HiveMind refused this identity: invalid api key`.** The access key is wrong, or hivemind-core has no client with it. Run `hivemind-core list-clients` on the server.

**`the password is wrong: the server rejected the Noise PSK derived from it`.** The password does not match the access key. Do step 2 again with the correct password.

**`RuntimeError: timed out waiting for handshake`.** The server does not answer. Examine the host and the port. The bridge stops after 10 retries.

**`the server Noise static key for <host>:<port> does not match the pinned key`.** The bridge stores the key of hivemind-core at the first connection. A server that was installed again has a different key, and the bridge refuses it. If you installed the server again, remove the stored key:

```bash
hivemind-client --app telegram-bridge forget-server --host <hivemind-host> --port 5678
```

If you did not change the server, find out which machine answers at that address.

**The server log shows `client Noise static key contradicts the pinned key`.** hivemind-core has an older key of the bridge. This occurs when the directory of the bridge is deleted or replaced. It also occurs when the bridge moves from the shared identity file to its own. Run this command on the server:

```bash
hivemind-core reset-noise-pin <node-id>
```

---

[Home](index.md) · [Next →](reference.md)
