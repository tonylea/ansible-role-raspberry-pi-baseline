# raspberry_pi_baseline

Raspberry Pi OS settings for wired, swap-free nodes:

- Wi-Fi and Bluetooth turned off in the firmware (`dtoverlay=disable-wifi` and `disable-bt`).
- No swap, through Pi OS's own swap manager (`rpi-swap`).
- The journal kept on disk across reboots.
  Pi OS keeps it in RAM only.
- The EEPROM updater installed, with its boot service enabled to apply an update once something has staged it.
  The role does not check for or stage updates.

The role never reboots.
When a change needs one, it creates `/run/reboot-required`.

Tested on Raspberry Pi OS trixie (Debian 13).

## Usage

```yaml
- hosts: raspberry_pi
  become: true
  roles:
    - raspberry_pi_baseline
```

## Development

Tests run with Molecule in a Debian trixie container running systemd, set up with Pi OS's default `config.txt`.
They check the real `config.txt`, the swap setting, and that journald keeps the journal on disk despite Pi OS's RAM-only default.
Before the real run, CI dry-runs the role (`--check`) on the fresh container, so a dry run that fails breaks the build.
On a Pi, every run, dry or real, refreshes apt's package lists before installing the EEPROM updater, since a fresh host has none; in a dry run, that refresh is the one change the role makes.
A container has no Pi firmware, so the EEPROM tasks are only checked to be skipped there.
The Pi-only tasks are covered by reading the code, and their effect is checked on real Pis.

```sh
pip install -r requirements-test.txt
molecule test
```

Commits follow Conventional Commits.
Releases are versioned and tagged automatically from `main`.
