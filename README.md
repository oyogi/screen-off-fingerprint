<div align="center">

# Screen-Off Fingerprint

**Unlock GNOME with your finger, even with the screen off.**

<a href="https://github.com/oyogi/screen-off-fingerprint/actions/workflows/ci.yml"><img src="https://github.com/oyogi/screen-off-fingerprint/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" align="middle"></a>
`GNOME 51`
[`Latest release`](https://github.com/oyogi/screen-off-fingerprint/releases/latest)
[`MIT`](LICENSE)

[Requirements](#before-you-install) · [Install](#install) · [Remove](#remove) · [Português](README.pt-BR.md)

</div>

When the screen is locked, GNOME, the desktop of Ubuntu and Fedora Workstation, only turns
the fingerprint reader on after you press a key or click. This small program turns it on
right away, so you just touch the reader, even if the screen is off.

It runs as a [systemd user service](screen-off-fingerprint.service) without a GNOME extension or administrator rights.

## Before you install

Add your finger in **Settings → System → Users → Fingerprint Authentication**, if you have
not yet.

If this option is missing, check that your system has `fprintd` and PyGObject
(`python3-gobject-base` on Fedora, `python3-gi` on Ubuntu or `python-gobject` on Arch).
To see whether the service detects your reader and which fingers are enrolled,
run this as your regular user.

```sh
fprintd-list "$(id -un)"
```

If the service cannot find your reader, check the [supported devices](https://fprint.freedesktop.org/supported-devices.html).
For a Galaxy Book2 360 or Book3 360 with reader `2df0:0003`, see the
[Fedora driver guide](https://github.com/oyogi/galaxy-book-fingerprint-fedora).

## Install

Open the **Terminal** app, paste this and press Enter:

```sh
curl -fsSL https://github.com/oyogi/screen-off-fingerprint/releases/latest/download/install.sh | bash
```

## Use

Lock the screen, with <kbd>Windows</kbd>+<kbd>L</kbd> for example, and touch the reader
when you want to come back.

- If the reader is in the power button, touch it **without pressing**.
- A wrong finger turns the screen on and shows a message. After 5 of them, press a key and
  unlock the usual way.
- If the laptop went to sleep, wake it up first. If your finger is already on the reader,
  lift it and touch again.
- **No fingerprint icon?** After locking the screen or waking the laptop, touch the
  reader anyway. While this program uses the reader, GNOME may hide the icon on the
  password screen.
- **Just turned the laptop on?** On GNOME 51, type your password to log in. The program
  starts once you log in. You can still use your password to unlock the screen too.

## Check the service

If the reader does not respond, sign in with your password and run this in your session.

```sh
systemctl --user status screen-off-fingerprint
```

If the service is `active (running)`, check that you can unlock with the screen on.
The service shares GNOME’s reader. If another app is using it, close the app and
lock the screen again.

## Update

Run the install command again.

## Remove

```sh
curl -fsSL https://github.com/oyogi/screen-off-fingerprint/releases/latest/download/install.sh | bash -s remove
```

After removal, `systemctl --user is-active screen-off-fingerprint` should
no longer print `active`. If the service is still running, log out and back in.

## Good to know

- It is made for convenience. Many readers see only a small part of your finger, and a fake
  one can fool them.
- The reader stays on while the screen is locked. On the laptop where it was tested, that
  takes less than 1% of one processor core.
- It was tested with GNOME 51 and Fedora 45 on a Samsung Galaxy Book3 360 (NP730QFG).
  Sleep, the power button and reader failures were tested in a virtual machine with a
  simulated reader. On Ubuntu and Arch Linux, only the automated tests ran. Do you have
  another laptop?
  [Tell me how it went](https://github.com/oyogi/screen-off-fingerprint/issues/new?template=laptop.yml).

## How it works

[`screen-off-fingerprint`](screen-off-fingerprint) is a short Python script that starts
with your desktop. When the screen locks, it asks fprintd, the fingerprint service of
Linux, to wait for a finger. When fprintd recognizes it, the script asks systemd to unlock
your session, like `loginctl unlock-session` does. It never sees your fingerprint.
[More about security](SECURITY.md).

People have asked GNOME to
[do this by itself](https://gitlab.gnome.org/GNOME/gnome-shell/-/issues/4777) since 2021.
Once it does, you will not need this project anymore.

[Contributing](CONTRIBUTING.md) · [Accessibility](ACCESSIBILITY.md) · [Changelog](CHANGELOG.md) · [MIT](LICENSE)

Not affiliated with the GNOME Project.
