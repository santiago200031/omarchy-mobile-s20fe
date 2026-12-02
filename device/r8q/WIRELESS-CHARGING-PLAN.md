<!-- SPDX-License-Identifier: MIT -->
# Wireless Charging (hl6111r / MFC) — Samsung Galaxy S20 FE (r8q, SM8250)

Status: research / bring-up plan. No mainline driver exists yet. Opt-in DT overlay
deliberately **not** created — see "Why no overlay" below.

## Hardware wiring (from stock `live.dts` + `dmesg.txt`)

- IC actually populated on r8q: **Halo `hl6111r`** (MFC wireless power receiver),
  NOT `p9320`/`cps4035`. Stock `lineage-kernel.config`: `CONFIG_HL6111R is not set`
  (disabled), `CONFIG_WIRELESS_CHARGER_MFC=y`, `CONFIG_WIRELESS_CHARGER_HAL_MFC=y`,
  `CONFIG_DISABLE_MFC_IC=y`, `CONFIG_MFC_CHARGER=y`.
- Bus: **QUPv3 SE15 I2C** — `qupv3_se15_i2c: i2c@884000` (`&i2c15`), 400 kHz.
  `halo,hl6111r@25 { compatible = "halo,hl6111r"; reg = <0x25>; status = "ok"; }`
- It shares `&i2c15` with **sec-nfc@27** (`samsung,s3fwrn5-i2c`) — the same bus
  our `nfc.dtso` uses. Do NOT collide: `nfc.dtso` enables `&i2c15` at 0x27; the
  wireless node would add 0x25. A separate opt-in overlay is the right approach.
- No IRQ/DET/MST GPIOs or regulators are declared for the hl6111r in live.dts —
  the node is bare (`compatible`, `reg`, `status`). Stock relies on the IC's
  autonomous Qi/WPC path, driven through the battery/charger PMIC.
- Separate GPIO/thermal wiring for WPC (not the IC itself): TLMM **GPIO 1**
  (`wpc_det`, input, bias-disable, active-low), **GPIO 5** (`wpc_thm`, bias
  high-impedance), plus `wpc_thm`/`wpc_therm` ADC channel 0x52 (`wpc_thm`) and the
  `wpc-therm` thermal zone (sensor `0x5c8 0x52`). Distinct from the I2C IC.
- `sec-nfc` at 0x27 on the same bus has its own GPIOs (31 IRQ, 8 V/EN, 9 FIRM,
  7 CLK_REQ). Do not reuse those pins for the wireless IC.
- `dmesg.txt` shows no hl6111r probe output (stock config disables HL6111R);
  battery info lines report `Twpc(329)` — a thermal reading, not a charge event.
  No Qi charging is observable in the capture.

## Mainline driver status

- No mainline `hl6111` / `mfc` / `p9320` power_supply driver in
  `wt-r8q-combined/drivers/power/supply/` (checked). Only `max77705_charger`
  handles the WCIN rail: it sets `MAX77705_WCIN` to 4.5 V (`MAX77705_WCIN_4_5`)
  and has a `MAX77705_WCIN_I` IRQ line — i.e. the MAX77705 PMIC/USBC IC treats
  the wireless-charger input as a 4.5 V input rail, same as wired charging.
- Autonomous 5 W Qi charging may already work through `max77705` WCIN without any
  AP driver, because the hl6111r powers the coil and feeds the WCIN rail on its
  own (the `wpc_det` GPIO + WCIN rail are the only things needed). What is NOT
  available is a mainline `power_supply`/battery-status driver for the hl6111r
  itself (register map / public citable source / GPL driver).
- Stock Android disables HL6111R in config; the stock kernel relies on the
  autonomous path + MAX77705 WCIN.

## Why no overlay

No mainline driver exists for `halo,hl6111r`. Adding a `halo,hl6111r@25` node
with no matching driver would be a dead node. The `nfc.dtso` overlay already
drives `&i2c15`; a wireless node would have to be a second overlay and still
probe nothing. Skip the overlay. The `wpc_det`/`wpc_thm` GPIOs are also not
declared for the IC (it has no declared GPIOs in live.dts).

If a future mainline driver lands (register map + GPL-compatible citation),
draft `wireless-charger.dtso` with:

```dts
&i2c15 {
    halo,hl6111r@25 {
        compatible = "halo,hl6111r";
        reg = <0x25>;
        status = "okay";
    };
};
```

(no GPIOs/regulators until a driver documents them — do not copy stock live.dts;
it declares none). Keep it opt-in, never in device.conf, never merged into
`nfc.dtso`.

## Gated read-only-first runbook

1. **Pre-check (laptop):** confirm `max77705-charger` present:
   `cat /sys/class/power_supply/max77705-charger/{status,online,input_current_limit}`.
2. **Qi pad test (attended):** place phone on a Qi pad. Read-only:
   - `i2cdetect -y 15` (`884000.i2c` maps to `i2c-15` on `r8q`, same bus as `15-0027` NFC) — expect `0x25` to respond while powered by the Qi pad.
   - `cat /sys/class/power_supply/max77705-charger/{status,online,input_current_limit}` before/after; expect status change / current rising.
   - `cat /sys/class/power_supply/max170xx_battery/{status,current_now,voltage_now}`.
3. **Stop condition:** if `i2cdetect` shows 0x25 responding but charger status
   never changes, do NOT write registers. If charger status flips, record it and
   stop.
4. **Rollback:** none needed (read-only). Do not add the hl6111r node to any
   device.conf; the nfc overlay is untouched.

## Next step

Confirm `i2c@884000`'s runtime bus number on the phone, then run step 2 on a Qi
pad. If WCIN engages, no driver work is needed for autonomous charging; a
userspace/UI status indicator would be a separate, opt-in follow-up. A real
hl6111r driver needs a public register map (Halo datasheet) and a GPL-compatible
binding first.
