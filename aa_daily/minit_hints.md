---
title: Mint Hints
description: Some useful notes about my Mint Desktops
published: true
date: 2026-12-19T10:29:20.000Z
tags: mint
editor: markdown
dateCreated: 2026-12-09T05:24:29.394Z
---

# UI
## Mint Screensaver
UI In screensaver does only allow 1h, but for my fixed thin client, i like to only lock when I am out of home, so:
```bash
joe@thin:~$ gsettings get org.cinnamon.desktop.screensaver lock-delay
uint32 0
joe@thin:~$ gsettings get org.cinnamon.desktop.session idle-delay
uint32 3600
joe@thin:~$ gsettings set org.cinnamon.desktop.session idle-delay 14400
joe@thin:~$ gsettings get org.cinnamon.desktop.session idle-delay
uint32 14400
```

### Restore sleeping monitors after screen unlock

On Cinnamon with X11, a fingerprint unlock can finish while some monitors are still asleep. On my setup the first `autorandr` run wakes the missing displays. Waiting **between** runs gives them time to appear before the second profile detection:

```bash
/usr/bin/autorandr --change --force ; sleep 3 ; /usr/bin/autorandr --change --force
```

Test this in the desktop session first. Check `autorandr --detected` with all displays awake. `--change` selects a matching saved profile; `--force` reapplies it even if it already looks current.

#### Listen on the Cinnamon session bus

Use the desktop user, not root or a PAM hook. Cinnamon's `ActiveChanged` reports screensaver activity, not successful authentication. With immediate locking, a transition from active to inactive is a useful trigger. With a lock delay, dismissing an unlocked screensaver can also trigger it.

Save as `~/.local/bin/screensaver-hook` (Python 3 with PyGObject). The listener ignores an initial `false` and repeated `false` signals. A file lock prevents duplicate listeners. The two calls run serially, even if the first exits with an error.

```python
#!/usr/bin/python3
import fcntl
import subprocess
import syslog
import time

from gi.repository import Gio, GLib

lock = open(__file__, 'rb')
fcntl.flock(lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
syslog.openlog('screensaver-hook')
active = False


def changed(bus, sender, path, interface, signal, params):
    global active
    previous, active = active, params.unpack()[0]
    if not previous or active:
        return
    for attempt in (1, 2):
        if attempt == 2:
            time.sleep(3)
        result = subprocess.run(['/usr/bin/autorandr', '--change', '--force'])
        syslog.syslog(f'pass {attempt}: exit {result.returncode}')


name = 'org.cinnamon.ScreenSaver'
bus = Gio.bus_get_sync(Gio.BusType.SESSION, None)
bus.signal_subscribe(name, name, 'ActiveChanged', '/org/cinnamon/ScreenSaver',
                     None, Gio.DBusSignalFlags.NONE, changed)
syslog.syslog('listening')
GLib.MainLoop().run()
```

#### Start and verify

Run the listener in a terminal first. Lock the desktop, let the monitors sleep, then unlock. Check that the layout returns and that the journal shows one pair of exit codes. Stop the foreground test with `Ctrl+C` before enabling autostart.

```bash
chmod 700 ~/.local/bin/screensaver-hook
~/.local/bin/screensaver-hook
```

In a second terminal:

```bash
journalctl -t screensaver-hook --since '5 minutes ago'
xrandr --listmonitors
```

For subsequent logins, add the listener to Cinnamon autostart. The subshell refuses to overwrite an existing entry.

```bash
mkdir -p ~/.config/autostart
(
  set -C
  cat > ~/.config/autostart/screensaver-hook.desktop <<EOF
[Desktop Entry]
Type=Application
Name=Restore displays after unlock
Exec="$HOME/.local/bin/screensaver-hook"
OnlyShowIn=X-Cinnamon;
EOF
)
```

Log out and back in. Check for `listening` in the journal and repeat the unlock test. To remove the hook, delete only the autostart entry and script created above, then log out and back in to end the running listener. The saved monitor profiles stay in place.