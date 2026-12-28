# Contributing to the Arizona Tauri shell

How to report a bug, request a feature and submit your changes is in the
[contributing guide of arizona-framework](https://github.com/arizona-framework/.github/blob/main/CONTRIBUTING.md).
This page has what is special here.

## Setup

See `.tool-versions` for the required Rust and Node.js versions
(install via [mise](https://mise.jdx.dev/) or
[asdf](https://asdf-vm.com/)).

You also need your platform's webview libraries: see the
[Tauri prerequisites](https://v2.tauri.app/start/prerequisites/).

```bash
git clone https://github.com/arizona-framework/arizona_tauri.git
cd arizona_tauri
make test
```

## Workflow

- **`make test`** -- compiles the shell and runs its unit tests, with no
  display. CI runs the same command.
- **`make dev`** -- runs the shell against Arizona's test server, which
  `make server` starts in another terminal. The [README](README.md#run-it)
  says what to look for; this part is tested by hand.

The test server comes from the Arizona version pinned in `.arizona-version`
and needs the Erlang/OTP, rebar3 and Node.js versions in Arizona's
`.tool-versions`. `make arizona` clones it into `_arizona`; delete that
folder first when the pin has changed.
