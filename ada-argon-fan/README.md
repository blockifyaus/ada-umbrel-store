# ada-argon-fan

Fan control for the [Argon ONE V2 case](https://argon40.com/en-au/products/argon-one-v2-case-for-raspberry-pi-4)
(Raspberry Pi 4) as an umbrelOS app, with a web GUI.

## How it works

The Argon ONE V2 fan is **not** a plain GPIO fan. The case's power board has a
small MCU on the GPIO-header I2C bus at address `0x1A`:

- writing byte `0` turns the fan off
- writing bytes `1..100` set the duty cycle in percent (the fan starts spinning
  at roughly 10%)
- newer case firmware exposes the duty as I2C register `0x80`; the app probes
  for it at startup and falls back to plain byte writes on older firmware

The control loop mirrors the official Argon `argononed.py` daemon:

| CPU temp | Fan (official default) |
|---------:|:----------------------|
| < 55 °C  | off |
| ≥ 55 °C  | 30% |
| ≥ 60 °C  | 55% |
| ≥ 65 °C  | 100% |

plus the official habits: spin up to 100% before applying a new speed, raise
speeds below 25% to 25% (minimum reliable spin), and delay speed reductions by
30 s to avoid flutter (toggleable in the GUI).

The whole app is one pure-stdlib Python file (`argon_fan.py`, rendered from
`argon_fan.py.template` on every install/start/update): `http.server` for the
GUI, `fcntl`/`ctypes` ioctls for I2C. No pip packages, no host modifications.

## GUI

- Live CPU temperature + fan duty, with a ~24-minute history chart
- **Auto** mode: editable temperature→speed curve, presets (Official / Silent /
  Cool), damping toggle
- **Manual** mode: duty slider, Apply (saves) and "Test fan now" (instant)
- Settings persist in the app's data folder

## Requirements & I2C setup

Raspberry Pi 4 in an Argon ONE V2 case. umbrelOS enables the I2C bus by
default on Raspberry Pi (`dtparam=i2c_arm=on` ships in the umbrelOS build
config since 1.7). If the app reports that `/dev/i2c-1` is missing, enable it
once on the umbrelOS host (terminal on the host, or SSH):

```sh
sudo mount -o remount,rw /boot
echo "dtparam=i2c_arm=on" | sudo tee -a /boot/config.txt
echo i2c-dev | sudo tee /etc/modules-load.d/i2c-dev.conf
sudo modprobe i2c-dev
sudo reboot
```

Then restart the app from the umbrelOS home screen.

## Demo mode

Set `ARGON_SIMULATE=1` in the compose `environment:` to run the GUI without
hardware (fan writes are faked; temperature is still real).

## Credits

Fan control logic modelled on the official Argon scripts
(`argon1.sh` / `argononed.py`, archived at
`bikerlfh/Argon40-ArgonOne-Fan-Script`) and the I2C protocol documented in
`Argon40Tech/Argon-ONE-i2c-Codes`.