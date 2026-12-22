# Reference

<!-- agent-hint
covers: command options, message flow, limits, use from Python
source: hivemind_telegram_bridge/__init__.py, hivemind_telegram_bridge/__main__.py
generated: none
verify: ! grep -oE -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/reference.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_telegram_bridge/__main__.py | tr -d "\"") | grep .
see: setup.md, index.md
-->

This page lists the options of `hivemind-telegram-bridge` and what the bridge does with each message.

## Options

The output of `hivemind-telegram-bridge --help`:

```text
usage: hivemind-telegram-bridge [-h] --token TOKEN
                                [--allowed-chat ALLOWED_CHATS]
                                [--access-key KEY] [--password PASSWORD]
                                [--host HOST] [--port PORT]
                                [--site-id SITE_ID] [--self-signed]
                                [--lang LANG]

Bridge a Telegram bot to a HiveMind node

options:
  -h, --help            show this help message and exit
  --token TOKEN         Telegram bot token from @BotFather
  --allowed-chat ALLOWED_CHATS
                        Telegram chat id allowed to talk to the bridge
                        (repeatable); default: any chat the bot is in
  --access-key KEY      HiveMind access key (default: from identity file)
  --password PASSWORD   HiveMind password (default: from identity file)
  --host HOST           HiveMind host, e.g. ws://127.0.0.1 (default: from
                        identity file)
  --port PORT           HiveMind port (default: 5678)
  --site-id SITE_ID     this bridge's HiveMind site id (default: telegram)
  --self-signed         accept self-signed SSL certificates
  --lang LANG           utterance language
```

`--site-id` defaults to `telegram` and `--lang` to `en-us`. A `--host` without `ws://` or `wss://` gets `ws://`. `--self-signed` accepts a self-signed certificate on a `wss://` server.

## Message flow

For each message, the bridge sends one `recognizer_loop:utterance` message:

| Field | Value |
| :--- | :--- |
| `data.utterances` | the text |
| `data.lang` | the value of `--lang` |
| `context.session.session_id` | `telegram-<chat id>` |
| `context.platform`, `context.source` | the name of the bridge |
| more context | `chat_id`, `user.telegram_username`, `user.telegram_user_id` |

It sends the `utterance` of each `speak` reply, without changes, to the Telegram chat in the context of the reply.

The code also has a fixed reply, `I don't know how to answer that`, for the topic `hive.complete_intent_failure`. Nothing sends that topic ([issue 18](https://github.com/JarbasHiveMind/hivemind-telegram-bridge/issues/18)).

## Limits

- It forwards text messages only. A message that starts with a Telegram command, such as `/start`, is not forwarded.
- It ignores its own messages.
- With `--allowed-chat`, it ignores all other chats.
- A reply that Telegram does not accept in 10 seconds is logged as an error.
- A message that arrives before the connection to hivemind-core is complete is dropped.

## Use from Python

`HiveMindTelegramBridge` in `hivemind_telegram_bridge` takes the same settings as the command. `handshake_max_retries` (default 10) is only a parameter of the class. You can pass your own `client`, a `HiveMessageBusClient`.

## Tests

```bash
uv pip install --prerelease=allow -e ".[test]"
pytest tests/
```

The tests replace the Telegram application and `HiveMessageBusClient` with mocks. They do not exercise Telegram or a running hivemind-core.

---

[← Prev](setup.md) · [Home](index.md)
