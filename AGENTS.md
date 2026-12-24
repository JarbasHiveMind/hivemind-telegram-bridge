# AGENTS.md: hivemind-telegram-bridge

Connects a Telegram bot to a HiveMind mesh. A text message to the bot goes to [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) as an utterance. The spoken reply comes back to the same chat.

## Map

- `hivemind_telegram_bridge/__init__.py`: the `HiveMindTelegramBridge` class.
- `hivemind_telegram_bridge/__main__.py`: the command line.
- `hivemind_telegram_bridge/version.py`: the version. The release workflow writes it.
- `tests/test_bridge.py`: the message paths. Telegram and the HiveMind client are mocks.
- `tests/test_identity.py`: the identity, against hivemind-core on a loopback port.
- `tests/test_version_file.py`: the release block of `version.py`.
- `docs/`: [index](docs/index.md), setup, reference.
- `Dockerfile`, `docker-compose.yml`: the container.

## Setup and test

```bash
uv venv
uv pip install -p .venv/bin/python --prerelease=allow -e ".[test]"
.venv/bin/python -m pytest tests/ -q
```

No test connects to Telegram, so the tests do not prove delivery to a chat.

## Rules

- `HiveMindTelegramBridge.__init__` builds the client and does not connect. `connect_hivemind()` calls `connect()` one time. Do not call `run_forever()`: `connect()` starts the reconnect thread.
- `connect()` gets a finite `handshake_max_retries`. The client default retries without end.
- The default identity is `NodeIdentity(app_name="telegram-bridge")`.
- `handle_telegram_message` drops input until the connection is complete. `start()` polls Telegram only after that, so the pending messages of Telegram are forwarded, not dropped.
- Send the text of a `speak` reply without changes.
- hivemind-core owns the permissions of the client. Do not work around a denial.
- `speak()` runs on the thread of the HiveMind client. Send to Telegram with `asyncio.run_coroutine_threadsafe`.

## Contributions

- Open a draft pull request into `dev`. Do not push to `dev` or `master`. Do not merge release pull requests.
- Use conventional commits. `feat:` is only for a change that a user sees.
- Do not edit `version.py` or `CHANGELOG.md`.
- A regression test fails without the fix.
- Use floor pins and no lockfile. Do not add a GPL or AGPL dependency.
