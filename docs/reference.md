# Reference

<!-- agent-hint
covers: command options, message flow, limits, use from Python
source: hivemind_telegram_bridge/__init__.py, hivemind_telegram_bridge/__main__.py
generated: none
verify: ! grep -ohE -e "hivemind-telegram-bridge( +-{2}[a-z-]+( +<[a-z-]+>)?)+" -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/reference.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_telegram_bridge/__main__.py | tr -d "\"") | grep .
see: setup.md, index.md
-->

This page lists the options of `hivemind-telegram-bridge` and what the bridge does with each message.

## Options

| Option | Default | Effect |
| :--- | :--- | :--- |
| `--token` | required | Telegram bot token from @BotFather |
| `--allowed-chat` | all chats | Chat ID that can use the bot. Give it one time for each chat |
| `--access-key` | identity file | HiveMind access key |
| `--password` | identity file | HiveMind password |
| `--host` | identity file | HiveMind host. A value without `ws://` or `wss://` gets `ws://` |
| `--port` | `5678` | HiveMind port. The port in the identity file is not used |
| `--site-id` | `telegram` | Site ID of the bridge in HiveMind |
| `--self-signed` | off | Accept a self-signed certificate on a `wss://` server |
| `--lang` | `en-us` | Language of the messages |

`hivemind-telegram-bridge --help` prints the options.

The identity file is `~/.config/hivemind/telegram-bridge/_identity.json`. [Setup](setup.md) tells how to make it.

## Message flow

For each text message, the bridge sends one `recognizer_loop:utterance` message:

| Field | Value |
| :--- | :--- |
| `data.utterances` | a list with the text |
| `data.lang` | the value of `--lang` |
| `context.session.session_id` | `telegram-<chat id>` |
| `context.source`, `context.platform` | `HiveMindTelegramBridgeV0.1` |
| `context.destination` | `HiveMind` |
| `context.chat_id` | the Telegram chat ID |
| `context.user.telegram_username` | the username, or the user ID if there is no username |
| `context.user.telegram_user_id` | the user ID |

It sends the `utterance` of each `speak` reply, without changes, to the chat that `context.chat_id` of the reply names. It ignores a reply without `chat_id`.

The code also has a fixed reply, `I don't know how to answer that`, for the message type `hive.complete_intent_failure`. hivemind-core and its OVOS agent plugin do not send that type ([issue 18](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/issues/18)).

## Limits

- It forwards text messages only. A message that starts with a Telegram command, such as `/start`, is not forwarded.
- It ignores its own messages.
- With `--allowed-chat`, it ignores all other chats.
- It gets messages from Telegram only after the connection to hivemind-core is complete. While the bridge is stopped or connects, Telegram keeps new messages for [up to 24 hours](https://core.telegram.org/bots/api#getting-updates). The bridge forwards them after it starts. Thus an old command can run at that time.
- It keeps no queue. A message that it cannot send to hivemind-core is lost.
- It logs an error when a reply does not reach Telegram in 10 seconds.

## Use from Python

`HiveMindTelegramBridge` in `hivemind_telegram_bridge` takes the settings of the command as parameters. `--allowed-chat` is the `allowed_chats` parameter, and `--access-key` is `key`. `start()` connects and blocks. `stop()` ends it.

The class has more parameters than the command:

| Parameter | Use |
| :--- | :--- |
| `handshake_max_retries` | Retries of the HiveMind handshake, default 10. `None` retries without end |
| `identity` | A `NodeIdentity`, instead of the identity of `telegram-bridge` |
| `client` | A `HiveMessageBusClient` that you make. The bridge then ignores the connection parameters |
| `app` | A `python-telegram-bot` `Application` that you make. `token` is then not necessary |

## Tests

From a checkout:

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow -e ".[test]"
pytest tests/
```

The tests replace the Telegram application with a mock. Some tests also replace `HiveMessageBusClient` with a mock. `tests/test_identity.py` starts hivemind-core on a loopback port and connects the bridge to it.

---

[← Prev](setup.md) · [Home](index.md)
