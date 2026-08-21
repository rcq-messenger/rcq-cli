# rcq — the RCQ console client

A terminal client for [RCQ](https://rcq.app): the same end-to-end
encryption as the phone, web and desktop clients (libsignal v=2 with
sealed sender, per-device fan-out), driven from a shell. No app store,
no browser, no GUI. Runs anywhere Node 22+ runs — a laptop, a VPS,
a Raspberry Pi.

The client registers as a **secondary device** of your account: your
phone keeps the primary slot, and every device receives its own copy
of every message.

## Install

Download and unpack the [latest release](../../releases/latest):

```
curl -sL https://github.com/rcq-messenger/rcq-cli/releases/latest/download/rcq.tar.gz | tar xz
./rcq/rcq --help
```

Optional, to make it a real command:

```
sudo ln -sf "$PWD/rcq/rcq" /usr/local/bin/rcq
```

## First five minutes

```
rcq register --nick alice     # prints your UIN and the 24-word phrase — WRITE IT DOWN
rcq add 911                   # send a contact request (accept it on the other side)
rcq                           # and you are chatting
```

Bare `rcq` is the interactive mode: incoming messages print as they
arrive, and whatever you type goes to the active contact — `/to <uin>`
picks one, or whoever writes first is picked for you. Your sends show
a `✓ delivered` note when the receipt lands. `/contacts` lists,
`/help` helps, `/quit` (or Ctrl+C) leaves.

`rcq help` brings the command list back any time.

## Commands

Start here — the bare command IS the client:

```
rcq                                         the conversation: live incoming + a prompt that sends
rcq register [--nick NAME] [--island URL]   create an account
rcq restore "<24 words>" [--island URL]     restore an account from its phrase
```

For scripts and one-shots:

```
rcq whoami                                  uin, island, device id
rcq contacts                                list contacts
rcq add <uin>                               send a contact request
rcq send <uin> "text"                       one-shot: drain, send, wait for the receipt, exit
rcq watch                                   read-only stream of incoming messages
rcq export                                  history file path and line count
rcq lang [en|ru]                            show or set the language
```

The client speaks English and Russian: unset, it follows `LC_ALL`/`LANG`
(a `ru*` locale answers Russian), and `rcq lang ru` persists the choice in
the state dir. Data output for scripts (uin numbers, history lines, whoami
values) stays byte-identical in either language.

For the subcommands, stdout carries data only; status goes to stderr —
pipes and scripts welcome. Bare `rcq` on a pipe prints usage instead
of hanging: the prompt is for people, `send`/`watch` are for scripts.
Protocol internals are quiet by default; `RCQ_VERBOSE=1` shows them,
and `NO_COLOR` strips colour.

## Where things live

State (identity, keys, history) sits in `$RCQ_CLI_HOME` (default
`~/.config/rcq`), file mode 0600. The 24-word phrase IS the account:
anyone holding it holds the account, and nobody can recover it for
you. One `rcq` process per state dir — a second one refuses to start
rather than corrupt the encryption state. A second account is one
`RCQ_CLI_HOME=/path` away.

## Build from source

The CLI lives in the web/desktop client repo (one protocol core,
three clients); this repo is the distribution point:

```
git clone https://github.com/rcq-messenger/rcq-desktop
cd rcq-desktop && npm install
npm run cli:build          # -> cli/dist/rcq.mjs
npm run cli:test           # offline v=2 round-trip under Node
```

Source: <https://github.com/rcq-messenger/rcq-desktop/tree/main/cli>

AGPL-3.0, like the rest of RCQ.
