# HiveMind Telegram Bridge

<!-- agent-hint
covers: reading order
source: hivemind_telegram_bridge/__init__.py, hivemind_telegram_bridge/__main__.py, pyproject.toml
generated: none
verify: ! grep -ohE -e "hivemind-telegram-bridge( +-{2}[a-z-]+( +<[a-z-]+>)?)+" -e "^ +-{2}[a-z-]+" -e "^[|] \`-{2}[a-z-]+" docs/index.md | grep -oE -e "-{2}[a-z-]+" | grep -vxE -e "-{2}help" | grep -vxF -f <(grep -oE -e "\"-{2}[a-z-]+" hivemind_telegram_bridge/__main__.py | tr -d "\"") | grep .
see: setup.md, reference.md, ../readme.md
-->

Talk to your HiveMind assistant by Telegram message.

```mermaid
flowchart LR
    T[Telegram chat] <--> B[hivemind-telegram-bridge]
    B <--> C[hivemind-core]
    C <--> A[agent, by default OpenVoiceOS]
```

## Quickstart

On the machine of hivemind-core, register the bridge:

```bash
hivemind-core add-client --name telegram
hivemind-core allow-msg recognizer_loop:utterance <node-id>
```

On the machine of the bridge, install it, store the credentials and start it:

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow hivemind-telegram-bridge
hivemind-client --app telegram-bridge set-identity --key <access-key> --password <password> --host ws://<hivemind-host>
hivemind-telegram-bridge --token <bot-token>
```

[Setup](setup.md) gives each step.

## Pages

| Page | What you get |
| :--- | :--- |
| [Setup](setup.md) | A running bridge, and the fix for each usual error |
| [Reference](reference.md) | Each option, what the bridge sends, what it ignores |
