# torii

<img src="img/torii.svg" align="left" width="150" height="150">

![Rust](https://img.shields.io/badge/language-Rust-f74c00) ![License](https://img.shields.io/badge/license-Unlicense-green) ![Platform](https://img.shields.io/badge/platform-Linux-blue) [![Energy class A](https://raw.githubusercontent.com/isene/grade/HEAD/badges/A.svg "Energy class A")](https://github.com/isene/grade#grades-measured)

Captive-portal listener for NetworkManager. Replaces Firefox's removed
"Open network login page" banner with a single small daemon that
opens the portal's login page in gaze (or Firefox) when a portal is detected.

Member of the [Fe₂O₃](https://github.com/isene/fe2o3) Rust terminal
suite ([landing page](https://isene.org/fe2o3/)).

<br clear="left"/>

## What it does

Subscribes to `NetworkManager.PropertiesChanged` on the system D-Bus
and watches the `Connectivity` property:

| Transition | Action |
|---|---|
| `* → portal` (value 2) | Critical notification, then the login page opens in gaze, or Firefox where there is no gaze |
| `portal → full` | Low-urgency "Connected" notification |
| anything else | ignored |

The login page is where the portal sends NetworkManager's connectivity
check. torii sends that plain-HTTP request once and opens the address
the portal redirects it to (a UniFi guest portal on another subnet, say).
With no redirect it opens the check address itself, and the portal takes
the browser from there.

The portal's answer is kept in
`~/.torii/last-portal.txt`, for when a login page still fails to show.

Signal-driven. The process parks in `epoll_wait` on the D-Bus socket
and resumes only when NM reports a change. NM checks for a portal every
five minutes; when a connection comes up, torii asks for a check after
3 s, and once more after 15 s if the network was still settling. Idle
CPU = 0.

## Why this exists

Mozilla removed Firefox's "Open network login page" banner. Without
it, joining hotel / airport / coffee-shop wifi means manually noticing
that nothing loads, then finding the login page. torii
restores the banner's behavior in a window-manager-independent way.

## Footprint

- **1.9 MB** stripped binary
- **~4 MB** resident memory idle
- **0** wakeups per second when the network is steady
- One subprocess spawn (`gaze`) per actual portal event

## Install

```sh
PATH="/usr/bin:$PATH" cargo build --release
ln -sf "$(pwd)/target/release/torii" ~/bin/torii
```

Autostart from your WM config (`~/.tilerc`, `~/.xprofile`, systemd
`--user` unit, etc.):

```
exec /home/you/bin/torii
```

## Usage

```sh
torii            # in a terminal: what torii knows; without one: the listener
torii --daemon   # the listener, even from a terminal
torii --once     # read current connectivity once and exit
```

The listener logs to stderr, prefixed `[torii]`. Every transition is logged.

In a terminal, as the fe2o3 launcher starts it, torii shows whether the listener runs, the network you are on, its way out (the internet or a login page), and the last login page it opened. `o` opens the login page, `c` has NetworkManager check again, and `q` or `Esc` goes back.

## Testing without travelling

Hijack `detectportal.firefox.com` to a local server returning a non-
canonical response (iptables redirect or `/etc/hosts` + a tiny HTTP
server returning anything other than `success\n`). NM's connectivity
check will fall to `portal`; torii fires.

## Why "torii"

A torii (鳥居) is the Japanese sacred gate marking the threshold
between mundane and sacred space. This daemon watches the threshold
between your machine and the network, then acts on the transition.

## Why Rust, not asm

The other half of [the author's stack](https://github.com/isene/chasm)
is x86_64 assembly when speed matters in a hot loop. D-Bus protocol
parsing (SASL, typed message marshaling, variant signatures, match
rules) is thousands of lines of fiddly code, and the daemon is
asleep 99.999% of the time — asm wins (microsecond startup, tiny
binary) don't apply when the process is started once and lives
forever. Rust + zbus is the right tool here.

## Part of Fe₂O₃

| Tool | Repo | Role |
|---|---|---|
| **fe2o3** (umbrella) | <https://github.com/isene/fe2o3> | Suite landing page |
| rush | <https://github.com/isene/rush> | Interactive shell |
| pointer | <https://github.com/isene/pointer> | File manager |
| kastrup | <https://github.com/isene/kastrup> | Messaging hub |
| scribe | <https://github.com/isene/scribe> | Modal editor |
| scroll | <https://github.com/isene/scroll> | Web browser |
| tock | <https://github.com/isene/tock> | Calendar |
| astro | <https://github.com/isene/astro> | Astronomy |
| watchit | <https://github.com/isene/watchit> | Movies |
| **torii** | <https://github.com/isene/torii> | Captive-portal listener |

## Energy

The energy badge at the top works like the label on a fridge.
[grade](https://github.com/isene/grade#grades-measured) measured torii while nobody used the laptop. It used under 0.1 mW, which is class A.
The classes run from A, under 1 mW, to G, over 300 mW.

## License

Unlicense (public domain).
