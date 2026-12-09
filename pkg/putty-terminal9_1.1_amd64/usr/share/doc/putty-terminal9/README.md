Plugin created by **0hex01 (Michael McClure)**. PuTTY is written and maintained by
[Simon Tatham](https://www.chiark.greenend.org.uk/~sgtatham/).

# putty-terminal9 1.0

Embeds the real `putty` program inside
[Terminal9](https://terminal9.neocities.org) panes via XEmbed, implemented as a
native plugin (`putty-terminal9.so`) and a standalone app
(`putty-terminal9-app`) from one source.

Each PuTTY window gets its own tab: the PuTTY Configuration box plugs into the
first tab, and clicking **Open** embeds the session terminal in a new tab
labeled with the host/IP while a fresh Configuration box respawns in the
first tab. Keystrokes are forwarded to the embedded plug.

## How it works

- The plugin spawns the patched `putty` binary (`PUTTY_BIN` env or `putty` on
  `PATH`) with `PUTTY9_PLUG_SOCK` pointing at a per-plugin Unix socket.
- PuTTY calls `t9_request_plug(title)` (see `unix/t9plug.h` in the patched
  source) each time it creates a top-level window; the plugin answers with a
  fresh `GtkSocket` XID in a new notebook tab, and PuTTY wraps its window in
  a `GtkPlug` for it.
- `PUTTY_PLUG_ID` still works for the first window a process creates, which
  is how the respawned Configuration box plugs back into the vacated tab.

## Install

Install the plugin in Terminal9 by running the plugin
`path/to/putty-terminal9.bash`:

```
bash path/to/putty-terminal9.bash
```

That builds and installs `putty-terminal9.so`, `putty-terminal9-app`, and the
patched `putty` binary into `~/.config/terminal9/plugins/`. Then run
`puttyterm` inside any Terminal9 pane to open the window.

To install the standalone version, run the .deb installer:

```
sudo dpkg -i putty-terminal9_1.0_amd64.deb
putty-terminal9
```

(Rebuild the package first with `make -f Makefile.t9 deb`.)

The package installs `putty-terminal9` (the app) and `putty9` (the patched
PuTTY it embeds) to `/usr/bin`. `putty9` keeps its name distinct so it never
clashes with a stock `putty` install — the app prefers it automatically.

## Build

```
make -f Makefile.t9
```

Produces `putty-terminal9.so` (Terminal9 plugin) and `putty-terminal9-app`
(standalone test harness). The patched PuTTY tree lives in
`../putty` — rebuild it with `cmake --build ../putty/build --target putty`.

## Test

```
DISPLAY=:0 PUTTY_BIN=../putty/build/putty ./putty-terminal9-app
```

## License

MIT License — same terms as PuTTY itself.

Copyright (c) 2026 0hex01 (Michael McClure)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
