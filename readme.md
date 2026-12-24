# HiveMind Telegram Bridge

<!-- agent-hint
covers: what the bridge does, install, quickstart
source: hivemind_telegram_bridge/__init__.py, hivemind_telegram_bridge/__main__.py, pyproject.toml
generated: none
verify: ! grep -ohE -e "hivemind-telegram-bridge( +-{2}[a-z-]+( +<[a-z-]+>)?)+" -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" readme.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_telegram_bridge/__main__.py | tr -d "\"") | grep .
see: docs/index.md, docs/setup.md, docs/reference.md
-->

Connects a Telegram bot to a HiveMind mesh. A text message to the bot goes to [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) as an utterance. The spoken reply comes back to the same chat.

> **Warning:** by default, each person who can write to the bot can give commands to your assistant. Use `--allowed-chat` to limit the chats.

## Install

Python 3.10 or later is necessary.

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow hivemind-telegram-bridge
```

The package and the HiveMind libraries that it needs are prereleases, so keep `--prerelease=allow`. With pip, use `pip install --pre -U hivemind-telegram-bridge`.

## Quickstart

You need two things:

- A running hivemind-core with an agent behind it. The default agent is OpenVoiceOS. With no agent, a message gets no reply.
- A bot token from [@BotFather](https://t.me/BotFather).

On the machine of hivemind-core, register the bridge. `add-client` prints the node ID, the access key and the password. The second command permits the one message type that the bridge sends:

```bash
hivemind-core add-client --name telegram
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

On the machine of the bridge, store the credentials and start the bridge:

```bash
hivemind-client --app telegram-bridge set-identity --key <access-key> --password <password> --host ws://<hivemind-host>
hivemind-telegram-bridge --token <bot-token>
```

The log shows `== connected to HiveMind` and then `== listening to Telegram`. Send a message to the bot.

## Documentation

| Page | Contents |
| :--- | :--- |
| [Setup](docs/setup.md) | Bot token, registration, identity, chat limits, Docker, troubleshooting |
| [Reference](docs/reference.md) | Options, message flow, limits, Python use |
| [HiveMind community docs: Telegram bridge](https://jarbashivemind.github.io/HiveMind-community-docs/integrations/telegram/) | The bridge in the HiveMind documentation |

Apache-2.0, see [LICENSE](LICENSE).
