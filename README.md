# ESB Networks P1 Reader

Read near real-time electricity data from the P1 port of an ESB Networks
(Ireland) smart meter with an ESP32 board, and send it to Home Assistant over
your own network.

The firmware is [ESPHome](https://esphome.io/). This repository provides a
configuration for it, a web page that flashes a ready-made build from your
browser, wiring notes, and what is known so far about the Irish telegram
format.

> **Status: stable on one installation.** In daily use since 14 November 2026
> on a single-phase Sagemcom Siconia with an ESP32-C6-DevKitC-1, powered from
> the meter, with no resistor on the data line, in the printed case. Over the
> first 16 days no readings were lost: the longest gap was 89 seconds, and
> because the meter's registers are cumulative a gap never loses energy. The
> other boards, other meter models and three-phase meters are still untested;
> reports are welcome (see Contributing). What is known about the telegram is
> in [docs/telegram.md](docs/telegram.md).

This is an independent community project. It is not affiliated with, endorsed
by or supported by ESB Networks.

> **Read the [disclaimer](DISCLAIMER.md) before you connect anything.** Use of
> the P1 port is subject to ESB Networks' conditions, a self-built device is
> not a certified product, and you fit one entirely at your own risk.

## Before you start

### Check your meter can do this

ESB Networks enabled customer access to the P1 port in November 2026. Not every
smart meter has the port.

1. Log in to your [ESB Networks online account](https://www.esbnetworks.ie/).
2. Go to **Access Additional Meter Data Services**, then **Manage my P1 Port**.
3. If you can enable the port, do so. It takes up to an hour and needs no
   technician visit. If the account says the functionality is unavailable, your
   meter has no P1 port and this project cannot help yet.

Do this before buying or building anything.

### Safety and ESB Networks' conditions

These come from ESB Networks'
[near real-time data page](https://www.esbnetworks.ie/about-us/company/data-and-digital/accessing-near-real-time-data).
Read that page in full: it is the authority, and it can change. The fuller list
is in the [disclaimer](DISCLAIMER.md). In summary:

- **Do not fit a device where there are multiple meters**, such as the shared
  meter cabinet of an apartment block. ESB Networks does not permit it and will
  remove the device without notice.
- **Look before you touch.** If you see water in the meter box, exposed wires,
  broken parts, removed seals or signs of heating or charring, stop and phone
  ESB Networks on 1800 372 999.
- **Use no tools** in or near the meter box. The P1 socket takes a plug by hand.
- **The device must be detachable.** If ESB Networks exchanges your meter they
  will unplug it and leave it in the meter box.
- **You carry the risk.** ESB Networks accepts no liability for damage arising
  from a device connected to the P1 port, and offers no support for it.

Two further points specific to a self-built device:

- ESB Networks advises buying devices that carry a CE mark. A board you wire
  and flash yourself is not a certified product. If that matters to you, buy a
  CE-marked P1 reader that runs ESPHome and use this configuration on it.
- This project only ever connects to the low-voltage customer socket. Never
  open the meter, break a seal or touch the mains wiring.

### Privacy

One reading per second shows when your home is occupied and which appliances
are running. The configuration keeps the data on your own network, over an
encrypted connection to Home Assistant. ESB Networks is not the data controller
for P1 data: what happens to it is up to you. Do not post raw telegrams, your
MPRN or your `secrets.yaml` publicly.

## What you need

- An ESB Networks smart meter with the P1 port enabled.
- An ESP32 board, or a ready-made P1 reader that runs ESPHome. Ready-made
  firmware is provided for the ESP32-C6, classic ESP32, ESP32-S3 and ESP32-C3.
- An RJ12 (6P6C) cable.
- Optional: a resistor of 1 kΩ to 4.7 kΩ. The firmware turns on the chip's
  built-in pull-up on the data line, and that was enough on its own on this
  project's ESP32-C6: no resistor, no CRC errors. Keep a resistor to hand in
  case your board or cable shows CRC errors (see Troubleshooting).
- Home Assistant with the ESPHome integration.

Wiring is in [docs/hardware.md](docs/hardware.md).

## Flashing

There are two ways to get the firmware onto a board.

### Option 1: web flasher

Nothing to install: open the flasher page in Chrome or Edge on a desktop
computer, choose your board and follow the steps.

**<https://rossjmccarthy.github.io/ESB-Ireland-Networks-P1-Device/>**

| Chip | P1 data pin | Status |
| --- | --- | --- |
| ESP32-C6 | GPIO6 | Working on a meter since 14 November 2026 |
| ESP32 (classic) | GPIO16 | Compiles. Not yet tried on a board |
| ESP32-S3 | GPIO18 | Compiles. Not yet tried on a board |
| ESP32-C3 | GPIO6 | Compiles. Not yet tried on a board |

The page shows the wiring for the board you choose and installs the matching
build. If you pick the wrong chip the installer refuses, so a wrong choice
cannot flash the wrong firmware. Board details are in
[docs/hardware.md](docs/hardware.md#supported-boards).

Unplug the RJ12 cable from the meter before connecting USB. The ready-made
firmware contains no Wi-Fi details or keys, so the flasher asks for your Wi-Fi
afterwards. Then follow "After flashing" below.

### Option 2: build it yourself

For any other board or pin, or if you would rather the device was secured from
its first boot.

1. Install ESPHome: either the ESPHome add-on in Home Assistant or the
   [command-line tool](https://esphome.io/install/).
2. Copy `esphome/secrets.yaml.example` to `esphome/secrets.yaml` and fill in
   your own values. Generate your own API key; do not reuse one from a guide.
3. Copy `esphome/esb-p1-reader.secure.example.yaml` to a file of your own, for
   example `esphome/my-meter.yaml`, and set `board`, `variant` and `rx_pin` in
   it if your hardware differs from the defaults.
4. With the RJ12 cable unplugged, connect the board by USB and run:

   ```bash
   esphome run esphome/my-meter.yaml
   ```

5. Unplug USB, connect the board to the meter, and add the device in Home
   Assistant when it is discovered.

Later changes can be flashed over Wi-Fi.

## After flashing: secure the device

This applies to the web flasher only. Option 2 already does all of it.

The ready-made firmware is the same file for everyone, so it cannot contain a
secret. Until you add your own:

- anyone on your network can read the sensors and push new firmware to it, and
- the setup hotspot it opens when it loses Wi-Fi has no password, so someone
  within range of your meter box could reconfigure it.

To fix that, adopt the device in the ESPHome dashboard (it appears under
"Discovered" once it is on your Wi-Fi). Adopting creates a configuration of
your own with an API encryption key. Then add these two blocks to that
configuration and install it over Wi-Fi:

```yaml
ota:
  - id: !extend ota_esphome
    encryption:

wifi:
  ap:
    password: !secret ap_password
```

`esphome/esb-p1-reader.secure.example.yaml` shows the complete result.

Adopting needs the dashboard to fetch this repository's configuration from
GitHub, so it only works while the repository is public.

## Versions and updates

The project is released in numbered versions, for example `v2026.11.0`. Each
one is listed on the [Releases page](https://github.com/rossjmccarthy/ESB-Ireland-Networks-P1-Device/releases) with what changed.

- **The web flasher** always installs the latest release.
- **An adopted device stays on the release it was flashed with.** Its
  configuration loads the core file from GitHub at that release's tag, so
  later changes to this repository never reach it by surprise.
- **To move a device to a newer release,** open its configuration in the
  ESPHome dashboard, change the `ref:` (or the `@v...` at the end of the
  package line) to the new tag, and install it wirelessly. Read the release
  notes first.
- **`main` is work in progress.** Don't point a device at `main` unless you
  want untested changes.

Devices adopted before releases started load from `main`. Change their `ref:`
to the latest tag to pin them.

## Files

| File | Purpose |
| --- | --- |
| `esphome/esb-p1-reader.yaml` | Core configuration: serial port and sensors. No secrets |
| `esphome/boards/*.yaml` | One file per ready-made build: the board and its P1 data pin |
| `esphome/esb-p1-reader.factory.yaml` | Builds the ready-made firmware for the web flasher, once per board file |
| `esphome/esb-p1-reader.secure.example.yaml` | Example of your own configuration, with Wi-Fi details and encryption |
| `esphome/secrets.yaml.example` | Template for your `secrets.yaml` |
| `web/index.html` | The web flasher page |
| `enclosure/esp32-c6-devkitc-1/` | Printable case for the ESP32-C6-DevKitC-1 only (STL files and the script that makes them) |
| `.github/workflows/` | `ci.yml` checks every board still builds; `release.yml` builds and publishes a release when a version tag is pushed; `pages.yml` puts the latest release on the web flasher. See [docs/releasing.md](docs/releasing.md) |
| `.github/ISSUE_TEMPLATE/` | Forms for meter and board reports |

## Printable case

If you built the reader on an **ESP32-C6-DevKitC-1**, there is a printable
two-part case with a clip-on lid in
[`enclosure/esp32-c6-devkitc-1/`](enclosure/esp32-c6-devkitc-1/). It is made
for that one board and will not fit the other boards the web flasher supports.

![The case, with the board fitted](enclosure/esp32-c6-devkitc-1/preview.png)

## Home Assistant Energy dashboard

- **Grid consumption:** `Import Total (sum of tariffs)`
- **Return to grid:** `Export Total as sent (2.8.0)`

The meter's own import total (`1.8.0`) is truncated, which is why the
configuration provides a rebuilt one. Details are in
[docs/telegram.md](docs/telegram.md).

The meter's three tariff registers split your import into the standard
smart-meter time bands. On this project's meter:

| Sensor | Rate | Counts during (Irish time) |
| --- | --- | --- |
| `Import Tariff 1 (1.8.1)` | Night | 23:00 to 08:00 |
| `Import Tariff 2 (1.8.2)` | Day | 08:00 to 17:00 and 19:00 to 23:00 |
| `Import Tariff 3 (1.8.3)` | Peak | 17:00 to 19:00 |

**Check your supplier's bands before costing from the registers.** If your
plan uses exactly these three bands, you can add each register as a separate
grid consumption source in the Energy dashboard, each with its own price.
Many plans don't: some have an extra band, such as a cheaper EV rate from 02:00
to 06:00 inside the meter's night band, and the registers can't see it. In
that case keep the import total as the grid source, and split it into your
supplier's bands with Home Assistant's utility meter helper (tariffs switched
by time), or price it with a template sensor that follows your supplier's
rates by time of day.

For the Energy dashboard's live power reading, use `Import Power (1.7.0)`
together with `Export Power (2.7.0)`. Home Assistant combines the pair into one
grid power figure, so it still reads correctly while you're exporting.

If you also run a CT-clamp monitor such as an Emporia Vue, expect it to read
slightly low against the meter. On this project's installation, over 16 days,
the Vue read between 1.0% and 2.5% below the P1 import every day: its scale
was within 1% of the meter, plus a steady 20 to 23 W of load its clamps don't
see.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| No data at all | P1 port not enabled yet, data request pin not tied to 5 V, or RJ12 not fully seated |
| CRC errors in the log | No resistor on the data line (the built-in pull-up alone is too weak for your setup), `inverted: true` removed, or cable too long |
| Board resets or will not boot on meter power | The port cannot supply the Wi-Fi current peaks. See "Power" in [docs/hardware.md](docs/hardware.md) |
| `1.8.0` does not match the meter display | Known truncation. Use `Import Total (sum of tariffs)` |
| Unexpected restarts (Uptime starts again from zero) | Check the `Reset Reason` diagnostic sensor: a brown-out points to power from the meter, a panic or watchdog reset to a firmware problem. Please report it with a [Board report](https://github.com/rossjmccarthy/ESB-Ireland-Networks-P1-Device/issues/new/choose) |

## Contributing

Reports from other meter models, three-phase meters and the untested boards
are the most useful thing you can add. Use the forms on the
[new issue page](https://github.com/rossjmccarthy/ESB-Ireland-Networks-P1-Device/issues/new/choose):

- **Meter report:** your meter model, whether it worked, and which tariff
  register counts when.
- **Board report:** how one of the ready-made builds worked on your board.

Never post your MPRN or your meter's serial number, and redact telegrams
before posting them. See "Sharing a telegram safely" in
[docs/telegram.md](docs/telegram.md).

## Credits

- The Irish register list and the telegram quirks were first documented by
  James Pelow and published by Smart Gateways at
  [haprofs.com](https://haprofs.com/esb-networks-smart-meter-p1-port-home-assistant/).
  The configuration here was written independently from those documented facts.
- [ESPHome](https://esphome.io/) and its
  [DSMR component](https://esphome.io/components/sensor/dsmr/) do the real work.

## Licence

[MIT](LICENSE). Provided as is, with no warranty. See the
[disclaimer](DISCLAIMER.md).
