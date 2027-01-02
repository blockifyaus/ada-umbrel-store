# Fan Control (ada-fan-control)

Temperature-controlled fan curves for x86 umbrelOS machines, using the kernel's
hardware-monitor (hwmon) sysfs interface. Built for nodes that moved off
Raspberry Pi (e.g. a Lenovo ThinkCentre) where `ada-argon-fan`'s I2C case fan
no longer applies.

## What it does

- Scans `/sys/class/hwmon` (+ thermal zones) for temperature sensors, fan RPM
  inputs and PWM fan outputs — all auto-detected, pickable in the GUI.
- Auto mode applies an editable fan curve (°C → duty %, linear interpolation,
  presets) to the chosen PWM output.
- Manual mode: fixed duty slider + instant "test fan".
- Safety: min duty floor, 30 s damping on reductions, 2% deadband, failsafe
  100% duty when the sensor stops reporting, PWM restored to automatic on a
  clean stop.
- Live chart of temperature / duty / RPM (~30 min history); settings persist
  in the app data dir.

## Hardware notes

- GPU fans on `amdgpu` (and some Super I/O chips, e.g. `nct6775`/`it87` when
  their drivers are loaded) expose writable `pwmN` files — those are
  controllable.
- CPU/chassis fans on many desktops are BIOS-managed and expose no PWM; the
  app's help panel explains this and how to load a sensor driver on the host.

## Dev notes

- Single-file pure-stdlib Python app, shipped as `fan_control.py.template`
  (umbreld renders top-level templates into the app data dir on every
  install/start/update). Keep it free of `$` followed by a letter or `{` —
  envsubst replaces those.
- The container bind-mounts the host `/sys` at `/host/sys` (rw) so hwmon's
  internal symlinks resolve inside the bind; the app falls back to `/sys` when
  that mount is absent (local testing).
- Test locally: render the template, `python3 -m py_compile` it, then run with
  `FAN_SIMULATE=1` (demo mode) or against real sysfs reads.