# rcq — the RCQ console client

A terminal client for [RCQ](https://rcq.app): the same end-to-end
encryption stack as the web and desktop clients (libsignal v=2 with
sealed sender, multi-device fan-out), driven from a shell. No app
store, no browser, one file. Runs anywhere Node 22+ runs — a laptop,
a VPS, a Raspberry Pi.

```
rcq register [--nick NAME] [--island URL]   create an account, print UIN + recovery phrase
rcq restore "<24 words>" [--island URL]     restore an account from its phrase
rcq whoami                                  uin, island, device id
rcq contacts                                list contacts
rcq add <uin>                               send a contact request
rcq send <uin> "text"                       drain, send one message, drain, exit
rcq watch                                   stay connected, print incoming messages
rcq export                                  history file path and line count
```

stdout carries data only; status goes to stderr — pipes and scripts
welcome. State lives in `$RCQ_CLI_HOME` (default `~/.config/rcq`),
mode 0600. The client always registers as a SECONDARY device of the
account: your phone keeps the primary slot.

## Get it

Download `rcq.tar.gz` from the [latest release](../../releases/latest),
unpack, run with Node 22+:

```
tar xzf rcq.tar.gz
node rcq/rcq.mjs --help
```

## Build from source

The CLI lives in the web/desktop client repo (one protocol core, three
clients) — this repo is the distribution point:

```
git clone https://github.com/rcq-messenger/rcq-desktop
cd rcq-desktop && npm install
npm run cli:build          # -> cli/dist/rcq.mjs
npm run cli:test           # offline v=2 round-trip under Node
```

Source: <https://github.com/rcq-messenger/rcq-desktop/tree/main/cli>

AGPL-3.0, like the rest of RCQ.
