# touchpad-edges

Slide along the edges of a laptop touchpad to control volume, brightness and music on Linux.

| Edge | Gesture | Action |
|---|---|---|
| Left | slide up/down | volume |
| Left | quick tap | mute/unmute |
| Right | slide up/down | brightness |
| Top | slide right/left | next/previous song |

It reads the touchpad directly with evdev. The cursor stays put because libinput already ignores touches
that start at the edges (palm detection).

## Setup

Made for my niri + quickshell desktop on Fedora. The commands it runs are in `ACTIONS` at the top of the
script and call [quickshell](https://quickshell.org) and a brightness script from my dotfiles, so change
them to your own (for example `wpctl`, `brightnessctl` and `playerctl`).

```sh
sudo dnf install python3-evdev
sudo cp 70-touchpad-edges.rules /etc/udev/rules.d/
sudo udevadm control --reload
sudo udevadm trigger --action=change --property-match=ID_INPUT_TOUCHPAD=1
./touchpad-edges
```

The udev rule gives the logged-in user access to the touchpad only. Don't join the `input` group for this:
it lets every program you run read your keyboard too, passwords included.

To start it with niri, add this to `config.kdl` with the path to the script:

```kdl
spawn-at-startup "/path/to/touchpad-edges"
```

## Settings

At the top of the script: strip sizes (`EDGE_MM`, `TOP_MM`), slide distance for a song (`SONG_MM`),
steps per full slide (`STEPS`) and what counts as a tap (`TAP_S`, `TAP_MM`).
