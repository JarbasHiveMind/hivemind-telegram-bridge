# HiveMind Telegram Bridge

<!-- agent-hint
covers: what the bridge does, install, quickstart
source: hivemind_telegram_bridge/__init__.py, hivemind_telegram_bridge/__main__.py
generated: none
verify: ! grep -oE -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" readme.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_telegram_bridge/__main__.py | tr -d "\"") | grep .
see: docs/index.md, docs/setup.md, docs/reference.md
-->

Connects a Telegram bot to a HiveMind mesh. A text message to the bot goes to [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) as an utterance. The spoken reply comes back to the same chat.

> **Warning:** by default, each person who can write to the bot can give commands to your assistant. Use `--allowed-chat` to limit the chats.

## Install

The package is not on PyPI. Install it from a checkout. Python 3.10 or later is necessary.

```bash
git clone https://github.com/JarbasHiveMind/hivemind-telegram-bridge
cd hivemind-telegram-bridge
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow .
```

## Quickstart

You need a running hivemind-core and a bot token from [@BotFather](https://t.me/BotFather).

On the machine of hivemind-core, register the bridge. `add-client` prints the node ID, the access key and the password:

```bash
hivemind-core add-client --name telegram
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

On the machine of the bridge, store the credentials and start the bridge:

```bash
hivemind-client --shared set-identity --key <access-key> --password <password> --host ws://127.0.0.1
hivemind-telegram-bridge \
  --token <bot-token> \
  --host ws://127.0.0.1 \
  --port 5678
```

Use `--shared` as shown: the bridge reads only the shared identity file and does not start without it ([issue 17](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/issues/17)).

## Documentation

| Page | Contents |
| :--- | :--- |
| [Setup](docs/setup.md) | Telegram chat side, registration, identity, Docker, troubleshooting |
| [Reference](docs/reference.md) | Options, message flow, limits |

Apache-2.0, see [LICENSE](LICENSE).
