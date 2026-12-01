# Lamp app template: build an app for the lamp, with OpenClaw as its brain

A lampOS lamp is a small robot desk lamp: a head that turns, a ring of 32 lights, a voice. You write programs for it with the lampOS SDK
(Python or JavaScript). For now you build against the **virtual lamp**: the real lamp's software, running on your computer. Four steps, top to bottom.

## 1. Set up a virtual lamp

Needs Linux or macOS, Python 3.10+, Node 20+, git and Rust ([rustup.rs](https://rustup.rs)).

```sh
git clone https://github.com/danieltran-hub/lampos-sdk-app-template.git lamp-app-template && cd lamp-app-template
git clone --depth 1 --branch "$(cat SDK_TAG)" https://github.com/autonomous-ai/lampOS.git .vendor/lampOS    # lampOS at the pinned tag
cd .vendor/lampOS/lampOS
tools/virtual-lamp.sh              # builds the lamp's parts once (about 25 min the first time), starts the lamp and its 3D page, prints one address
```

`tools/virtual-lamp.sh` is **not in the pinned tag yet** (it is in review); on a Mac its container twin, `tools/virtual-lamp-docker.sh`, is the plan.
Until they land, start the lamp by hand (works today on Linux, and on macOS with one limit: the head does not turn): see "Start the virtual lamp by hand" under More.

## 2. Set up a relay key

The relay key lets the virtual lamp use a real voice (it listens and answers through the company relay). It stays on your machine, in a file only you can read.

```sh
lamp-sim keys set relay            # a hidden prompt: type or paste the key, nothing shows; never put it in a command line, a file in this folder or git
```

**Needs lampOS #9116, which is in review: until it merges, `lamp-sim keys set relay` does not exist.** The lamp then runs with `--real-voice=second`
(see `crates/sim/README.md` in lampOS).

**Without a key** the lamp still works: it moves, lights, and hears typed lines (`lamp-sim hear "good night lamp" LAMP_DIR`); it just has no voice of its own.
Everything in steps 3 and 4 works without a key.

## 3. Install the SDK

From the template's folder (the SDKs are not on PyPI or npm yet, so they install from the lampOS checkout of step 1):

```sh
./scripts/setup.sh      # Python SDK + lamp-mcp into .venv/, JavaScript SDK into examples/lamp-only/js/node_modules
```

Or by hand, the same thing:

```sh
python3 -m venv .venv && .venv/bin/pip install -e .vendor/lampOS/lampOS/sdk/python -e .vendor/lampOS/lampOS/sdk/mcp     # Python
(cd examples/lamp-only/js && npm install --install-links ../../../.vendor/lampOS/lampOS/sdk/js)                              # JavaScript
.venv/bin/lamp --help                                                                                                     # it installed
```

## 4. Pair and build your first app

```sh
./scripts/pair-virtual.sh LAMP_DIR PORT    # LAMP_DIR and PORT: the folder and --listen port the lamp was started with; pairs as "openclaw", the code is never printed
export LAMPOS_HOME=$HOME/.lampos-template
.venv/bin/lamp hello                        # lists what this computer may do
.venv/bin/python examples/lamp-only/python/app.py --once    # your first app: it speaks, nods, lights up, looks, and handles refusals
```

Open `examples/lamp-only/python/app.py` (about 50 lines) and change it: that is your first app. A JavaScript twin is in `examples/lamp-only/js/`.
A lamp may refuse any call (`no_grant`, `rate`, `busy`, `private`...): that is normal, the example catches it.

**Where OpenClaw fits:** OpenClaw is the lamp's brain. It drives the lamp through lamp-mcp (35 tools) while your app reacts to the room
(`app/watcher.py`). Setup: [openclaw/README.md](openclaw/README.md); first prompts: [openclaw/prompts.md](openclaw/prompts.md).

---

# More

## What runs today and what waits

| piece | what | works today? |
|---|---|---|
| `openclaw/` | OpenClaw drives the lamp through **lamp-mcp** (35 tools: light, say, gesture, look, move, notes...) | **yes** (wiring checked with a stand-in model; a real model needs your key) |
| `app/watcher.py` | an app that reacts to what happens in the room (a person arrives) with a quick move of its own, and hands thinking to OpenClaw | the reaction **yes** (run on a virtual lamp: `lamp-sim people 1` made the lamp nod its greeting and the app printed "[coming]"); handing a task to OpenClaw is **coming** (needs the lamp's `agent.task` op, not in the pinned SDK; the app says "[coming]") |
| `examples/lamp-only/` | the smallest lamp program, Python and JavaScript, no brain: connect, say, gesture, light, look, `person.facing`, refusals | **yes**, checked on the virtual lamp |
| `tests/`, `examples/lamp-only/js/test/` | smoke tests against the fake lamp (fast, no hardware) | **yes** |

**Pinned to** the lamp-voice tag `lampos-lamp-voice-17097` (`SDK_TAG`). The SDKs are not on PyPI or npm yet, so `scripts/setup.sh` clones that tag
into `.vendor/` and installs from it. Needs Python 3.10+, Node 20+ (OpenClaw itself: Node 24.16+), git.

## Start the virtual lamp by hand (Linux, macOS)

**By hand (works today, Linux and macOS):** from the lampOS folder of a lamp-voice checkout (`.vendor/lampOS/lampOS` after setup):

```sh
cargo build -p lamp-sim -p lamp-body -p lamp-control -p lamp-skills      # lamp-skills matters: without it a skill push is refused
mkdir -m 700 -p ~/.lampsim       # not /tmp: the lamp refuses a lock folder under a world-writable parent
target/debug/lamp-sim run ~/.lampsim/demo --bin-dir target/debug --listen 127.0.0.1:7741 &
```

Camera, microphone and NPU are off unless you start it with them. Stop it with `kill` and delete `~/.lampsim/demo`.
(Checked with lamp-sim, lamp-body, lamp-control and lamp-skills built from a newer lamp-voice than the pinned tag; on Linux a build from the tag itself is not checked; on macOS it is, below.)

**On macOS** (checked on macOS 26, Apple silicon, built from the pinned tag): it builds and runs, pairs, speaks, gestures, lights and sends
`person.arrived`, but every `look` (a head turn) is refused with `no_lease`. lamp-body lets only lamp-control hold the body, and knows its
caller only on Linux (`crates/ipc/src/caller.rs`, `SO_PEERCRED`), so on a Mac it refuses. The apps catch the refusal and carry on.
macOS has no `timeout`; use `perl -e 'alarm 20; exec @ARGV' CMD` in scripts.

**Camera and microphone on macOS.** Name the Mac's own devices: device `0` may be an iPhone through Continuity
(`ffmpeg -f avfoundation -list_devices true -i ""` lists them). The microphone works at the pinned tag. The camera does not open there
on a MacBook Pro: lamp-sim asks it for exactly 15 fps, which it refuses through ffmpeg; lampOS #9238 asks a Mac's camera for 30 and adds
`LAMP_SIM_CAMERA_FPS` (1 to 30, default 6, the frames a second a program's `camera.stream` gets). With a lamp-sim that has it:

```sh
cargo build --release -p lamp-sim    # a debug lamp-sim tops out at about 15 frames a second: its picture warp takes a whole core
LAMP_SIM_CAMERA="MacBook Pro Camera" LAMP_SIM_MIC=":MacBook Pro Microphone" LAMP_SIM_CAMERA_FPS=24 \
  target/release/lamp-sim run ~/.lampsim/demo --bin-dir target/debug --listen 127.0.0.1:7741 --camera --microphone &
```

The lamp in 3D, in a browser: `(cd sdk/js && npm install && git lfs pull --include=robots/lamp/hardware/cad/glb/lamp.glb && LAMPOS_HOME=$LAMPOS_HOME node examples/twin/server.js)`
prints a `http://localhost:8737/?t=...` link (this computer only). Its "what the lamp sees" panel shows about one picture a second.

## OpenClaw drives the lamp

Follow `openclaw/README.md` (install OpenClaw, put `openclaw.json.example` in its config, `openclaw mcp probe`, give it a model), then the prompts in
`openclaw/prompts.md`: the lamp's light, body and voice answer on the virtual lamp.

## Run the other apps

```sh
.venv/bin/python -u app/watcher.py                      # greets a person who arrives, once a minute at most
lamp-sim people 0 LAMP_DIR; sleep 6; lamp-sim people 1 LAMP_DIR    # make someone arrive: an arrival needs 5 s of nobody first
(cd examples/lamp-only/js && node app.mjs --once)       # the JavaScript twin
LAMPOS_HOME=$LAMPOS_HOME ./scripts/check-virtual.sh     # both lamp-only apps, once, on the virtual lamp
.venv/bin/pytest -q                                     # smoke tests on the fake lamp
```

## Footnote: the fake lamp, for unit tests

`lamp fake --everything` (give it its own `LAMPOS_HOME`) and `lampos.testing.FakeLamp` / `lampos/testing` in JavaScript are a lamp that
answers the protocol and records what it was asked. The smoke tests use them. It is not the lamp's software: no body, no light, no voice.

## A real lamp (short)

The owner turns developer access on in the lamp's app and gives you a code: `lamp pair CODE --pin PIN --host HOST --name openclaw`. The owner
chooses the grants; the person at the lamp always wins (a hand on the head, "stop", privacy or sleep takes the body back).

## What to fill in

`REQUIREMENTS.md`, `RULES.md` and `EXPECTATIONS.md` are stubs for the project's owner to fill in. Nothing in them is decided yet.

## Keeping secrets out

Pairing folders, keys, codes and model keys never go in git (`.gitignore` keeps the usual ones out). The pairing lives in `LAMPOS_HOME`, outside this folder.

## License

Apache License 2.0 (`LICENSE`, `NOTICE`). Copyright 2026 the lamp app template authors.
