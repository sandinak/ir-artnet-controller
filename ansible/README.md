# Ansible — tower IR blaster deploy (standalone)

> **For the show fleet, use `sandinak/ansible-raspi-dmx` instead.** This repo is
> vendored there as the submodule `external/ir-artnet-controller`, and the
> `ir_artnet_tower` role deploys it alongside the steps, sceptres and routers:
>
> ```bash
> ansible-playbook playbooks/build/ir_towers.yml -e ir_artnet_allow_reboot=true
> ```
>
> That path is the canonical one. It carries the fleet's inventory (universes,
> addressing, WiFi), validates the whole cue map before touching a host, and
> installs into a venv — required on Raspberry Pi OS Bookworm/Trixie, which are
> PEP 668 externally-managed.
>
> What follows is the **standalone** deploy, kept for developing against a
> single Pi without the fleet inventory. Like the fleet role it installs into a
> venv, but it hardcodes the candle cue map in its template rather than driving it
> from inventory, so the two will drift there; treat the fleet role as the source
> of truth for anything show-facing.

Provisions the tower Pis end-to-end. In order, the role:

1. **Installs system packages** — `v4l-utils` (provides `ir-ctl`), `python3-venv`,
   `python3-pip`, `python3-gpiozero`; plus `pigpio`/`python3-pigpio` only when
   `transmit_backend: pigpio`.
2. **Builds the virtualenv** — ships `../requirements.txt` to the tower, then builds
   `{{ ir_artnet_venv }}` (default `/opt/ir-artnet/venv`) from it. Raspberry Pi OS Bookworm and
   Trixie are PEP 668 externally-managed, so pip cannot write to the system
   interpreter at all. The venv is created with `--system-site-packages` so the
   apt-provided C-extension packages (`python3-gpiozero`, `python3-pigpio`) stay
   visible, while anything pip installs shadows the system copy. The systemd unit
   runs `{{ ir_artnet_python }}` directly — no activation involved.
3. **Deploys the code** — `../ir_artnet/*.py` → `{{ ir_artnet_dir }}/ir_artnet/`.
   Sources only: a bare directory copy would also push the dev machine's
   `__pycache__/`, whose `.pyc` files are built for the wrong Python ABI. Any stale
   cache already on the tower is removed.
4. **Deploys the codes** — `../remotes/*.ir` → `{{ ir_artnet_dir }}/remotes/`.
5. **Templates the config** — `config.candles.yaml.j2` → `config.yaml`, with the
   universe, identity and held-look tuning filled in from inventory.
6. **Enables IR output** — writes `dtoverlay=gpio-ir-tx,gpio_pin={{ ir_gpio_pin }}`
   into `config.txt`. **This needs a reboot** to create `/dev/lirc0`.
7. **Grants device access** — adds `ir_artnet_user` to the `video` group and installs
   `/etc/udev/rules.d/99-ir-artnet-lirc.rules` pinning LIRC devices to
   `root:video 0660`. The service runs unprivileged, so without this `ir-ctl` cannot
   open the device — the daemon starts fine and then fails on every shot.
8. **Validates the deploy** — runs `--list` through the venv against the templated
   config. A cue map referencing a signal that isn't in the `.ir` files fails the
   play here, rather than failing silently at showtime.
9. **Installs and starts** the `ir-artnet` systemd unit.
10. **Optionally joins the show WiFi** (`community.general.nmcli`) with a reserved IP
   for unicast Art-Net — only when `wifi_ssid` is defined.

Everything is idempotent; re-running pushes new code/config and restarts the service
without touching the overlay or rebooting.

## Layout

```
ansible/
  playbook-tower-ir.yml         run this
  inventory.ini.example         → copy to inventory.ini
  requirements.yml              collections (community.general)
  group_vars/tower_ir.yml       shared vars (WiFi, tuning)
  host_vars/tower1.yml.example  → per-tower universe + IP
  roles/ir_artnet_tower/        the role
```

Paths assume this `ansible/` dir sits next to the `ir_artnet/` package and `remotes/`
(as in this repo). The role copies `../ir_artnet` and `../remotes` to the Pi.

## Use

```bash
ansible-galaxy collection install -r requirements.yml
cp inventory.ini.example inventory.ini            # set tower IPs
cp host_vars/tower1.yml.example host_vars/tower1.yml
# edit group_vars/tower_ir.yml for WiFi (put the PSK in a vault)

# First run enables the IR overlay, which needs a reboot:
ansible-playbook -i inventory.ini playbook-tower-ir.yml -e allow_reboot=true

# Subsequent config/code pushes (no reboot):
ansible-playbook -i inventory.ini playbook-tower-ir.yml
```

## What each var controls

| Var | Where | Purpose |
|-----|-------|---------|
| `artnet_universe` | host_vars | must match the QLC+ output universe for that tower |
| `tower_static_ip` / `tower_gateway` | host_vars | reserved IP so QLC+ unicasts reliably |
| `wifi_ssid` / `wifi_psk` | group_vars (vault the PSK) | join the show AP |
| `ir_gpio_pin` | group_vars | gpio-ir-tx pin → MOSFET gate (default 18) |
| `ir_active_low` | host_vars | `true` if the LED driver inverts the signal (2N3904 level shifter); adds `invert=1` to the overlay |
| `transmit_backend` | group_vars | `ir-ctl` (default) or `pigpio` |
| `candle_on_max_hz`, `candle_jitter_ms` | group_vars | held-look tuning (see `../DMX-CHART.md`) |
| `allow_reboot` | group_vars / `-e` | let Ansible reboot after enabling the overlay |
| `ir_artnet_venv` | defaults | virtualenv path (default `{{ ir_artnet_dir }}/venv`) |
| `ir_artnet_python` | defaults | interpreter the systemd unit runs |

## Updating the candle codes

After capturing the real remote on the Flipper, replace `../remotes/candles.ir` in the
repo and re-run the playbook — it redeploys the `.ir` file and restarts the service.

## Notes

- The WiFi task uses `community.general.nmcli` (Raspberry Pi OS Bookworm uses
  NetworkManager). For an older wpa_supplicant image, swap in a `wpa_supplicant.conf`
  template instead.
- `boot_config_path` defaults to `/boot/firmware/config.txt` (Bookworm). Override to
  `/boot/config.txt` for older images.
- Bluetooth is **not** disabled here — towers use `gpio-ir-tx`, not the PL011 UART
  (that constraint is only for the Pixelblaze step units).
- **First run must reboot.** Until `/dev/lirc0` exists, the service starts and logs
  `ir-ctl backend unavailable` on every shot. Either pass `-e allow_reboot=true` or
  reboot by hand; the role prints a reminder when it wrote the overlay and could not
  reboot.
- **`ir_artnet_user` must already exist** (`pi` by default). The role sets file
  ownership and group membership but does not create the account.
- **Verify the deployed cue map** without a Pi — the template renders to plain YAML that
  the daemon can load:

  ```bash
  # on the tower -- the role runs exactly this before starting the service
  /opt/ir-artnet/venv/bin/python -m ir_artnet --config /opt/ir-artnet/config.yaml --list
  ```

- **Upgrading dependencies** is a repo edit: change `../requirements.txt` and re-run.
  The `pip` task reinstalls into the existing venv and notifies a service restart.
  To rebuild the venv from scratch, `rm -rf /opt/ir-artnet/venv` on the tower first.
