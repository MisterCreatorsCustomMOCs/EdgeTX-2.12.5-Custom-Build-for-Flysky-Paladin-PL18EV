![FRM301 Support for the Flysky Paladin PL18EV](images/banner.png)

# EdgeTX 2.12.5 – FRM301 Support for Flysky Paladin PL18EV

**Firmware MC 2.1** · based on EdgeTX 2.12.5 · made by **MisterCreators Custom MOCs** ([mistercreator.de](https://mistercreator.de))

This package adds support for the **FlySky FRM301** RF module (the module that ships with the
Paladin PL18EV) to EdgeTX 2.12.5. The FRM301 is used as an external **AFHDS3** module, just like
the FRM303. Binding, two-way telemetry, channel output and automatic reconnect after a restart
all work, and the receiver ID is stored in the model file.

On top of that, the package fixes the 3-state stick buttons (EXT3/EXT4), brings a charging logic
modelled on FlySkyOS and comes as a ready-to-flash firmware file: **MC 2.1**.

![External RF set to AFHDS3 (screenshot from MC 1.2)](images/module_auto.png)

> **Coming to official EdgeTX:** these changes are being prepared as pull requests for the
> official EdgeTX `main` branch (upcoming version 3.0). The versions for `main` are in the folder
> `patches-main/`, one commit each for the FRM301, the stick buttons, the internal module and the
> charging logic. Once they are merged, you won't need this package any more. Until then, it is
> the way to use the FRM301 with EdgeTX 2.12.5.

## Features

- **FRM301 support:** the FRM301 works as an external AFHDS3 module: bind, telemetry, channels.
- **Own FRM301 driver:** since MC 1.3 the FRM301 has its own driver. The AFHDS3 driver detects
  the module and hands over to it. Same structure as in the pull request for EdgeTX `main`.
- **Auto detection:** the radio recognises by itself whether an FRM301 or an FRM303 is in the
  module bay. There is no setting for it any more. The FRM303 keeps working exactly as before.
- **Two-way telemetry:** choose it per model with **Telemetry type** (*Multicast* = one way,
  *Unicast/Telemetry* = two way). The setting only appears with the FRM301.
- **Automatic reconnect:** receiver ID and module options are saved in the model, so the receiver
  connects again by itself after switching the radio off and on.
- **Compatible receivers:** below the RF mode the radio shows which receivers work with it, like
  FlySkyOS: *Classic* modes only with Classic receivers (FTr10, FTr4, FTr16S, FGr4, FGr4S, FGr4P),
  *Routine* modes only with Enhanced receivers (FGr12B, FGr8B ...).
- **Receiver options:** bus type (e.g. SBUS) and PWM are set on the radio and sent to the module.
- **Stick buttons EXT3/EXT4:** the buttons on top of the sticks give clean values: rest 0 %,
  up +100 %, down −100 %. No Lua mixer script needed any more. Since MC 1.4 the three positions
  can be learned per button (*Hardware → Stick buttons*), so they also work on radios whose
  buttons give different levels.
- **Charging like FlySkyOS:** charge screen with battery voltage and percent, LED bar, USB and
  wireless charging, no low-battery warning while a charger is connected.
- **Internal module on the Bluetooth port:** CRSF (e.g. the MC Brick Bridge) or MULTI
  (4in1 multiprotocol module), selectable in the hardware settings, power switched by the
  firmware.
- **New Lua functions:** `usbConnected()` and `getChargeState()`.
- **Version page** shows *MC 2.1 (based on EdgeTX 2.12.5)*. Companion and the SD card check keep
  working.

## Contents of this folder

| File / folder | Description |
|---------------|-------------|
| `EdgeTX-2.12.5-PL18EV-MC2.1.bin` | Ready-to-flash firmware **MC 2.1** for the Paladin PL18EV, contains all patches below |
| `EdgeTX-2.12.5-PL18EV-MC1.4.bin`, `…MC1.3.bin`, `…MC1.2.bin` | Previous versions |
| `patches/01-pl18ev-mc-custom.patch` | Base of the MC build: internal Crossfire on the Bluetooth port, Lua `usbConnected()` / `getChargeState()`, charge screen, version display |
| `patches/02-pl18ev-frm301.patch` | **FRM301 support** as an external AFHDS3 module |
| `patches/03-pl18ev-stickbuttons.patch` | Stick buttons EXT3/EXT4: rest 0 %, up +100 %, down −100 %, positions can be learned |
| `patches/04-pl18ev-charging.patch` | Charging logic as in FlySkyOS (charge screen while the radio is off), "full" from the rest voltage |
| `patches/05-pl18-splash.patch` | MisterCreators splash screen built into the firmware (PL18 and PL18EV) |
| `patches-main/` | FRM301, stick buttons, internal module and charging as separate commits for EdgeTX `main` (3.0), for the pull requests |

## Requirements

- A **Flysky Paladin PL18EV**.
- An **FRM301** (or FRM303) in the module bay.
- An **AFHDS3 receiver**. Tested with the **FTr16S**.
- A PC with **Chrome or Edge** (for EdgeTX Buddy) and a USB cable.
- The battery fully charged.

## Installation – flashing MC 2.1 with EdgeTX Buddy

### Before you start

- **Charge the battery** fully.
- **Back up the SD card / internal storage**, at least the folders `MODELS`, `RADIO`, `SCRIPTS`
  and `WIDGETS`.
- **Still on FlySkyOS?** Back up the original FlySky firmware first. Follow the EdgeTX guide
  *"Flashing EdgeTX to Flysky PL18 or Paladin EV"*, section *"Backing up Flysky Bootloader"*
  (about 2 MB). **Without this backup you can't go back to FlySkyOS.**

### Flashing step by step

1. **Switch the radio off.**
2. On the left grip, pull off the rubber cover. Underneath are two buttons: **top = DFU**,
   bottom = emergency off.
3. Plug the USB cable into the radio only and lay the radio down flat.
4. **Hold the DFU button** and plug the other end of the cable into the PC, then let go. The
   radio now shows up as a DFU device (the display stays dark).
5. Open **https://buddy.edgetx.org** in **Chrome or Edge**.
6. Go to **Flash**. Instead of picking a version from the list, choose the **local firmware file**
   (file upload) and select `EdgeTX-2.12.5-PL18EV-MC2.1.bin`.
7. Click **Flash via USB**, pick the DFU device (**STM32 BOOTLOADER**) in the browser dialog and
   wait (about 2 minutes). **Don't unplug the cable while flashing.**
8. When Buddy says it's done, unplug the USB cable and briefly press the lower hidden button
   (this switches the radio off).
9. Switch the radio on as usual.

![About EdgeTX page after flashing](images/version.png)

Under *Radio Setup → About EdgeTX* (the **i** tab) you now see
**"VERS: MC 2.1 (based on EdgeTX 2.12.5)"** and **"BUILD: MisterCreators Custom MOCs"**.

### Alternative: EdgeTX bootloader (no PC driver needed)
**WARNING:** this method is known to fail sometimes, and the radio then
**[doesn't start after flashing](https://github.com/EdgeTX/edgetx/issues/7726)** (black screen).
Flashing with EdgeTX Buddy is therefore recommended!

1. Copy the `.bin` file into the folder `FIRMWARE` on the SD card / internal storage.
2. Switch the radio off.
3. Push **both horizontal trims (TR7 and TR8) towards each other** and press **both power
   buttons**.
4. In the bootloader choose **Write Firmware** and select the file.

### Updating from MC 1.0 – MC 1.9

Simply flash MC 2.1 over it. Models and settings are kept, and the FRM301 doesn't need to be
bound again.

### Going back

To return to the official EdgeTX, flash an official release with EdgeTX Buddy in the same way.
The FRM301 only works with this build (until the pull requests are merged). To return to
FlySkyOS you need the backup of the original FlySky firmware (see *Before you start*).

## How to use

### 1. Set up the external module

<p>
  <img src="images/module_auto.png" alt="External RF with RF-Modul on Auto" width="32%">
  <img src="images/module_type_selection.png" alt="RF-Modul selection: Auto, FRM303, FRM301" width="32%">
  <img src="images/screenshot_for_banner.png" alt="RF-Modul set to FRM301" width="32%">
</p>

1. Open *Model Setup → External RF* and set **Mode** to **AFHDS3**.
2. The radio detects by itself whether an FRM301 or an FRM303 is in the bay. As long as no module
   answers, it switches between the two every 2 s. Once detected, the title of the module options
   shows **AFHDS3 (FRM301)** or **AFHDS3 (FRM303)**.
3. Set **Telemetry type** to **Unicast/Telemetry** (two way) if you want telemetry. With
   **Multicast** (one way) the receiver is bound without a return channel. This setting only
   appears with the FRM301.
4. **Type** (e.g. *Classic 18ch*, *FCC*) and **RF power** work as with the FRM303. The line
   **Receiver** below shows which receivers work with the selected mode (since MC 2.0):
   *Classic 18ch / C-Fast 10ch* → Classic receivers (FTr10, FTr4, FTr16S, FGr4, FGr4S, FGr4P),
   *Routine 18ch / Fast 8ch / Lora 12ch* → Enhanced receivers (FGr12B, FGr8B ...).
   For Enhanced receivers use *Routine 18ch* with **Unicast/Telemetry** (two way), as FlySky
   recommends, and bind again after changing between Classic and Routine.
5. **Module Status** shows the current state of the module and the receiver (e.g.
   *Disconnected* before binding).

> The screenshots in this section were taken with MC 1.2. They still show the settings
> **RF-Modul** and **Two way**, which were replaced in MC 1.3 by automatic detection and
> **Telemetry type**. All labels now come from the EdgeTX translations.

### 2. Bind the receiver

1. Put the receiver into bind mode.
2. Scroll down to the receiver and tap **Bind**. The radio restarts the module briefly.
   **This is intended.**
3. The module LED blinks green quickly and the receiver connects. **Module Status** changes to
   **Connected**.

That's it: the receiver ID is saved in the model. After switching the radio off and on, the
receiver connects again by itself. Bind again only if you change the receiver.

### 3. Module options

<p>
  <img src="images/module_options_selected.png" alt="Module options button" width="49%">
  <img src="images/frm301_options.png" alt="AFHDS3 (FRM301) module options" width="49%">
</p>

Tap **Module options** in the **Type** row. The title shows **AFHDS3 (FRM301)**, so you can also
see here which module was detected. Settings:

| Setting | Example | Description |
|---------|---------|-------------|
| **PWM Freq.** | Servo 50HZ | PWM frequency of the receiver outputs |
| **PWM Sync** | off | Synchronous PWM output |
| **CH 1** | PWM | Output mode of the receiver channel |
| **Serial bus** | SBUS | Bus type of the serial output (e.g. SBUS or iBUS) |
| **Signal output** | CH 1 | Channel the signal strength is sent to |

The values are saved in the model and sent to the module. **Sensors** next to it opens the
telemetry sensors of the receiver.

### 4. Using an FRM303

Nothing changes for the FRM303. It is detected automatically, so you can swap modules without
changing the model settings.

### 5. Stick buttons (EXT3 / EXT4)

The buttons on top of the sticks are 3-position buttons. With MC 1.4 they give:

| Button | Value |
|--------|-------|
| not pressed | 0 % |
| pressed up | +100 % |
| pressed down | −100 % |

<p>
  <img src="images/fixed_stick_buttons_up.png" alt="Stick buttons pressed up: +100" width="32%">
  <img src="images/fixed_stick_buttons_neutral.png" alt="Stick buttons not pressed: 0" width="32%">
  <img src="images/fixed_stick_buttons_down.png" alt="Stick buttons pressed down: -100" width="32%">
</p>

The screenshots show *Radio Setup → Hardware → Calibrated analogs* with both stick buttons
(entries **12** and **13**) pressed up (+100), not pressed (0) and pressed down (−100).

**Learn them once (recommended, MC 1.4):** *System → Hardware → Stick buttons*. The page shows
both buttons (EXT3 and EXT4) with their live raw value. For each button:

1. Leave the button alone and tap **Rest**.
2. Hold the button up and tap **Up**.
3. Hold the button down and tap **Down**.

The learned value is shown on each field, and the field of the position that is currently
detected is highlighted, so you can check the result right away. The values are saved in the
radio settings. **Reset** deletes the learned values of that button.

Why: the levels of these buttons differ between radios (hardware revisions). On some radios the
calibration-based detection of MC 1.2/1.3 gives −100 % at rest and +100 % for every press.
With learned values the radio simply picks the nearest of the three levels, independent of the
calibration.

**Without learning** (or after **Reset**) the buttons work as in MC 1.3: calibrate them once
under *System → Hardware → Calibration* and press each button once up and once down during the
calibration. This is enough on radios where it already worked with MC 1.3.

If a model still uses the Lua mixer script `btn3p.lua`, remove it from that model, otherwise the
value is converted twice.

You can then use EXT3 and EXT4 as a source anywhere in EdgeTX, e.g. in mixes or logical switches.

### 6. Charging


<p>
  <img src="images/usb_charging_detection.png" alt="EdgeTX top bar charge detection" width="49%">
  <img src="images/charging.jpg" alt="Standby Display Charging animation" width="49%">
</p>

- **Radio switched on:** the radio charges and shows it in the top bar: the **USB symbol** and
  the **battery with a charging flash**.
- **Radio switched off:** plug in a USB charger or put the radio on a wireless charger. The
  charge screen shows the battery voltage and the charge level in percent, the LED bar
  shows the same fill.
- The screen stays on for **30 s** after plugging in and for **10 s** after touching the
  screen, moving a trim or pressing power.
- **Full** is only shown when the battery has really reached at least 4.15 V, and stays until
  you unplug the charger.
- Only one charger is active at a time. **USB has priority** over wireless.
- As long as a charger is connected, there is **no low-battery warning**.

**Status:** the charging logic is still being tested. Feedback on how it behaves on your charger
is welcome.

### 7. Internal module on the Bluetooth port (CRSF or Multi)

MC builds route the internal module to the Bluetooth port of the Paladin. This is used by the
**MC Brick Bridge** (BuWizz, SBrick, LEGO hubs), but any **CRSF** module or a **4in1
multiprotocol module (MULTI)** works.

![Internal RF type in the hardware settings](images/internal_modules_hw_selection.png)

1. Connect the module to the Bluetooth port (TX, RX, GND).
2. Open *Radio Setup → Hardware* and choose the **Internal RF → Type**: **CRSF** or **MULTI**.
3. Open *Model Setup → Internal RF* and set **Mode** to the type you chose.

<p>
  <img src="images/internal_module_CRSF.png" alt="Internal RF mode with CRSF" width="49%">
  <img src="images/internal_module_Multi.png" alt="Internal RF mode with MULTI" width="49%">
</p>

The model menu only offers the type that is selected in the hardware settings: **OFF / CRSF** or
**OFF / MULTI**.

The firmware switches the power of the internal module on and off. The external module bay with
the FRM301 is not affected and can be used at the same time.

### 8. Lua functions

Two new functions for your own scripts and widgets:

| Function | Returns |
|----------|---------|
| `usbConnected()` | `plugged` (boolean): USB power present (PC, charger, power bank) · `mode` (number): selected USB mode, 0 = not selected yet, 1 = joystick, 2 = mass storage, 3 = serial |
| `getChargeState()` | `state` (number): 0 = no charger, 1 = charging, 2 = full · `source` (number): 0 = none, 1 = USB, 2 = wireless |

```lua
local plugged, mode = usbConnected()
local state, source = getChargeState()
if state == 1 then
  lcd.drawText(10, 10, source == 1 and "Charging (USB)" or "Charging (wireless)")
end
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Module isn't detected | Check that **Mode** is **AFHDS3** and wait a few seconds: as long as no module answers, the radio switches between FRM301 and FRM303 every 2 s. The title of **Module options** shows which module was detected. |
| No telemetry | Set **Telemetry type** to **Unicast/Telemetry** and bind again. |
| Bind doesn't finish | Is the receiver really in bind mode? The short module restart after tapping **Bind** is normal. Tap **Bind** again if needed. |
| Receiver doesn't reconnect after a restart | Bind once more with MC 1.3 or newer, the receiver ID is then saved in the model. |
| Stick buttons give odd values (e.g. −100 % at rest, +100 % for every press) | Learn them under *Hardware → Stick buttons* (see above) and remove `btn3p.lua` from the model. |
| Storage warnings after a detour to FlySkyOS | Back up the SD card / internal storage and format it, then copy your files back. |
| *About EdgeTX* doesn't show MC 2.1 | The flash didn't finish. Flash again and don't unplug the cable during flashing. |

Always test range and failsafe before flying or driving.

## Building from source

The patches in `patches/` apply to **EdgeTX v2.12.5** and are applied in numeric order. 02 and 04
need 01. 03 (stick buttons) also works alone on an unchanged 2.12.5.

```
git clone --recursive -b v2.12.5 https://github.com/EdgeTX/edgetx.git
cd edgetx
git apply ../patches/01-pl18ev-mc-custom.patch
git apply ../patches/02-pl18ev-frm301.patch
git apply ../patches/03-pl18ev-stickbuttons.patch
git apply ../patches/04-pl18ev-charging.patch
git apply ../patches/05-pl18-splash.patch
mkdir build && cd build
cmake -DPCB=PL18 -DPCBREV=PL18EV -DPL18EV_INTERNAL_CRSF=ON -DMC_VERSION=2.1 -DCMAKE_BUILD_TYPE=Release ..
make firmware
```

Tested with arm-none-eabi-gcc 14.2.1 (xPack). The YAML tables need Python with `clang`
(libclang 18) and `asciitree`.

### Build options

| Option | Default | Description |
|--------|---------|-------------|
| `PL18EV_INTERNAL_CRSF` | `OFF` | Internal module (CRSF or MULTI) on the Bluetooth pads (USART3). Turns on the MC build (`MC_CUSTOM_BUILD`) |
| `PL18EV_INTMODULE_PWR_PI8` | `ON` | Switch the power of the internal module via PI.08 (BT_EN) |
| `MC_VERSION` | `1.0` | Version shown on the version page, e.g. `1.3` |
| `MC_CHARGE_DIAG` | `OFF` | Charger diagnostics on the charge screen and the version page |
| `PL18EV_FRM301` | `ON` | FRM301 as external AFHDS3 module (auto detect). Turns on the model fields for the receiver data and module options. The version for `main` has no such option. |

## Changes in detail

### 01 – MC base (`pl18ev-mc-custom.patch`)

Only active with `-DPL18EV_INTERNAL_CRSF=ON`, which defines `MC_CUSTOM_BUILD`.

| File | Change |
|------|--------|
| `targets/pl18/CMakeLists.txt` | New options `PL18EV_INTERNAL_CRSF` (internal CRSF module on the Bluetooth pads, USART3), `PL18EV_INTMODULE_PWR_PI8` (power of the internal module via PI.08/BT_EN), `MC_VERSION`, `MC_CHARGE_DIAG` (diagnostics, off by default) |
| `targets/pl18/hal.h`, `board.h` | Internal module on TX3/RX3 (USART3), on/off via PI.08. UART7 stays free. |
| `targets/pl18/battery_driver.cpp/.h` | Charge screen with battery voltage and percent, LED bar, shown for 10 s after touch/trim/power or 30 s after plugging in, charging also while the radio is running (`mcChargeTick`), queries `mcChargerConnected` / `mcGetChargeState` / `mcGetChargeSource` |
| `targets/pl18/board.cpp` | Charge screen: loads ADC and battery calibration, trims and a real touch contact (checked 3× via I2C) wake up the display |
| `targets/pl18/touch_driver.cpp/.h` | `mcTouchHasContact()`: reads directly whether a finger is on the screen (the INT pin also pulses while charging without a touch) |
| `edgetx.cpp` | Calls `mcChargeTick()` every 10 ms (charge state while the radio is running) |
| `main.cpp` | No battery warning as long as a charger is connected |
| `lua/api_general.cpp` | New Lua functions `usbConnected()` and `getChargeState()` (state 0/1/2 and source USB/wireless) |
| `gui/colorlcd/radio/radio_version.cpp` | Version page shows "FW: FlySky Paladin PL18 EV / VERS: MC x.y (based on EdgeTX …)". The internal version stamps stay unchanged, so Companion and the SD card check keep working. |

### 02 – FRM301 (`pl18ev-frm301.patch`)

The FRM301 sits on the same port as the FRM303, but speaks the FlySkyOS variant of AFHDS3 (device
address 2): the module asks the radio for its configuration by itself, uses different
MODULE_MODE values and doesn't store any bindings. Since MC 1.3 it has its own driver. The AFHDS3
driver detects the module automatically and hands over to it. This is the same structure as in
the pull request for EdgeTX `main`. The FRM303 keeps working unchanged.

| File | Change |
|------|--------|
| `pulses/afhds3_frm301.cpp/.h` (new) | Own FRM301 driver: answers the requests of the module ("host ready?", config parts 1–3, receiver block) right when they arrive or in the next cycle. Builds the configuration like FlySkyOS (PHY constants, default receiver blocks for Classic and Routine like FlySkyOS (since MC 2.1), two-way flag, end byte of part 2 with automatic switch-over for older module firmware). Bind like FlySkyOS: module without power for 300 ms, wait 1.5 s after start-up, send the config as "bind" (type 1) + `0x05`, repeat every 3 s. After connecting, the receiver command `0x7030`. Saves the receiver block (incl. receiver ID) and the module options in the model and gives them to the module at start-up. Channel data in every cycle (2.5 ms), frame numbers keep counting. Own send and receive buffers. |
| `pulses/afhds3.cpp` | Detection: the sender address of the received packets tells FRM301 from FRM303, and the matching driver is used. As long as no module has answered, it switches every 2 s. Configuration, failsafe, channel data and telemetry are shared functions for both drivers (behaviour for the FRM303 unchanged). |
| `pulses/afhds3.h`, `afhds3_config.h` | `isFRM301()` and `storeModelData()` |
| `gui/colorlcd/module/afhds3_settings.cpp/.h` | **Telemetry type** (Multicast / Unicast/Telemetry), only visible with the FRM301. Since MC 2.0 the line **Receiver** shows the receivers that work with the selected RF mode, as FlySkyOS does when the mode is selected: Classic modes → Classic receivers (FTr10/FTr4/FTr16S/FGr4/FGr4S/FGr4P), Routine modes → Enhanced receivers (FGr12B/FGr8B ...). |
| `gui/colorlcd/module/afhds3_options.cpp` | Title shows FRM301 or FRM303 |
| `main.cpp` | `afhds3::storeModelData()` in the UI task: saving to the model |
| `targets/common/arm/CMakeLists.txt` | New file `afhds3_frm301.cpp` |
| `datastructs_private.h`, `datastructs.h` | Model fields `frm301Rx` (receiver block as hex, 337 characters) and `frm301Cfg` (options, 235 characters) plus a 2-bit padding field, CHKSIZE adjusted. The version for `main` uses the built-in `userData` storage instead. |
| `storage/yaml/yaml_datastructs_pl18.cpp` | YAML entries for the new fields |
| `storage/yaml/yaml_tree_walker.cpp` | `copy_string`: length parameter from `uint8_t` to `uint16_t`, otherwise strings longer than 255 characters are cut off |
| `targets/pl18/CMakeLists.txt` | Option `PL18EV_FRM301` (turns on the model fields; the version for `main` has no option) |

### 03 – Stick buttons (`pl18ev-stickbuttons.patch`)

| File | Change |
|------|--------|
| `mixer.cpp` | The buttons on top of the sticks (EXT3/EXT4) are 3-position resistor buttons, converted to rest 0 %, up +100 %, down −100 %. If the three positions of a button are learned, the raw ADC value is compared with the learned levels and the nearest one wins (independent of the calibration). Otherwise the calibrated value is used as in MC 1.3. With 50 ms debouncing, because on its way to a position the signal can briefly pass another level. Replaces the Lua mixer script `btn3p.lua`. |
| `mc_stickbuttons.h` (new) | Small interface between mixer and settings page (raw value, learned levels, detected position) |
| `gui/colorlcd/radio/radio_stickbuttons.cpp/.h` (new) | Page *Hardware → Stick buttons*: live raw value and detected position per button, fields **Rest / Up / Down** to store the current raw value, **Reset** |
| `gui/colorlcd/radio/radio_hardware.cpp`, `gui/colorlcd/CMakeLists.txt` | Button **Stick buttons** in the *Inputs* group of the hardware page |
| `datastructs_private.h`, `datastructs.h`, `storage/yaml/yaml_datastructs_pl18.cpp` | Radio settings `mcBtn3Rest/Up/Down` and `mcBtn4Rest/Up/Down` (raw value + "learned" bit, 0 = not learned), CHKSIZE adjusted. Existing `radio.yml` files keep working. |
| `util/hw_defs/pot_config.py` | Default type of EXT3/EXT4 changed from `MULTIPOS` to `POT_CENTER` |

Important: learn the buttons once (*System → Hardware → Stick buttons*) or calibrate them
(*System → Hardware → Calibration*, press each button once up and once down). Remove an existing
`btn3p.lua` from the model afterwards, otherwise the value is converted twice.

### 04 – Charging logic (`pl18ev-charging.patch`)

Modelled on FlySkyOS (Paladin EV firmware 1.0.9, charger task every 100 ms). Checked again in MC 1.9 against a newer FlySkyOS (PL18): the charger task is identical.

| File | Change |
|---|---|
| `targets/pl18/battery_driver.cpp` | The charger chip is switched on for 97 s and off for 3 s (restarts the charge cycle). Only one charger is active at a time, USB has priority. The wireless charge current is raised after 240 s and lowered again 60 s after taking the radio off the charger. In every 3 s pause the battery voltage is measured without charge current (1 s settling, then 5 samples averaged without min/max, raw ADC value with the voltage calibration of the radio). **"Full" since MC 1.9:** the voltage with the charger on (*charge voltage*) is compared with the rest voltage in the pause. Full when (a) the rest voltage reaches the maximum battery voltage (*Radio setup → Battery range*) minus 20 mV in 2 pauses in a row, or (b) the rest voltage is at least 4.20 V and the charge voltage is less than 15 mV above it in 3 pauses in a row (no charge current any more, about 5 min), or (c) the rest voltage is at least 4.20 V and has not risen by more than 10 mV over 12 pauses (about 20 min). Below 4.20 V it is never "full": a USB port that is too weak (e.g. a PC port) shows "Charging…" instead of a wrong "full". Once "full", it stays full until the charger is unplugged; the charger keeps working in the 97/3 s cycle. On the charge screen the battery voltage is read directly from ADC1 (PC.05, polled), because the EdgeTX ADC driver delivers no values there; afterwards all ADCs are reset and EdgeTX initialises them normally. The charge pin (USB PB13, wireless PI10) is not used for "full": on the PL18EV it reports "end" even while charging. |

**Status:** still being tested. Feedback on how it behaves on the charging cable is welcome. For tests there is the build option `MC_CHARGE_DIAG` (pins, rest voltage and counters on the charge screen).

### 05 – Splash screen (`pl18-splash.patch`)

| File | Change |
|---|---|
| `bitmaps/480x272/mc_splash.png` (new), `bitmaps/480x272/CMakeLists.txt` | MisterCreators splash (480 × 268), stored as RGB565 + LZ4 (about 34 KB of flash) |
| `gui/colorlcd/startup_shutdown.cpp` | Shows the built-in splash full screen and centred on black instead of the EdgeTX logo. An own `IMAGES/splash.png` on the SD card still takes priority. |
| `targets/pl18/CMakeLists.txt` | Option `MC_SPLASH` (default ON), works for PL18 and PL18EV |

## Tested with

| | |
|---|---|
| Radio | Flysky Paladin PL18EV |
| RF modules | FRM301, FRM303 |
| Receiver | FTr16S |
| Toolchain | arm-none-eabi-gcc 14.2.1 (xPack) |

## Screenshots

The screenshots were taken on a Paladin PL18EV running MC 1.2 with the default EdgeTX theme.
With another theme, colours may look different. The screenshots of the external module still
show the settings **RF-Modul** and **Two way** from MC 1.2 (see *How to use → 1*).

## Changelog

- **MC 2.1**: Routine modes work with Enhanced receivers (FGr12B, FGr8B), tested by a user. Like
  FlySkyOS, the FRM301 driver now uses its own default receiver block for the Routine modes
  (before, the Classic block was always sent), sends the correct flag in config part 1 and sets
  the Routine-only fields of the receiver block. The model remembers whether the receiver was bound
  in a Classic or a Routine mode (Classic binds of older versions stay valid). Everything else as
  in MC 2.0.
- **MC 2.0**: AFHDS3 settings show which receivers work with the selected RF mode (like FlySkyOS): Classic modes → Classic receivers (FTr10/FTr4/FTr16S/FGr4/FGr4S/FGr4P), Routine modes → Enhanced receivers (FGr12B/FGr8B ...). Everything else as in MC 1.9.
- **MC 1.9**: charging finally detects "full" reliably. The battery voltage on the charge screen was always 0 (EdgeTX ADC driver gives no values with the radio off) and is now read directly from the ADC. "Full" = no more charge current (charge voltage ≈ rest voltage) or the rest voltage stops rising, both only from 4.20 V. Tip: with a weak USB port (PC) the radio hardly charges – use a USB charger. The charger chip of the Paladin regulates to about 4.25 V. Check the battery calibration: with a wrong value the voltage and percent are shown too high.


- **MC 1.9**: charging: "full" is now detected from the battery voltage in the 3 s charge pause (the charge pin of the PL18EV doesn't report the end of charge reliably). Compared again with a newer FlySkyOS (PL18): same charger logic. New: MisterCreators splash screen built into the firmware (also for the PL18).

- **MC 1.9**: charging checked again against FlySkyOS. Charge screen (radio off): the battery
  voltage is read correctly now, so voltage and percent are shown and **"Battery full"** is
  reached. The voltage for the "full" check is measured like FlySkyOS only while the charger IC is
  off (3 s pause every 97 s), corrected like FlySkyOS. Charger control (pins, polarity, 97 s / 3 s
  cycle, wireless current) was checked and is identical to FlySkyOS. Stick buttons, FRM301 and
  everything else unchanged.
- **MC 1.4**: stick buttons EXT3/EXT4 can be learned per button and position
  (*Hardware → Stick buttons*). Fixes radios on which the buttons gave −100 % at rest and +100 %
  for every press with MC 1.2/1.3. Without learning nothing changes. FRM301, charging, internal
  module and Lua functions are unchanged. Can be flashed directly over MC 1.0 – 1.3; models and
  settings are kept.
- **MC 1.3**: the FRM301 now has its own driver (`afhds3_frm301.cpp`), same structure as in the
  pull request for EdgeTX `main`. Module detection is fully automatic (the **RF-Modul** setting
  is gone). **Telemetry type** (Multicast / Unicast/Telemetry) replaces **Two way**.
  `patches-main/` now also contains the internal module and the charging logic as separate
  commits. Can be flashed directly over MC 1.0, 1.1 and 1.2; models are kept and the FRM301
  doesn't need to be bound again.
- **MC 1.2**: FRM301 support with auto detection FRM301/FRM303, two-way telemetry and automatic
  reconnect. Stick buttons EXT3/EXT4 with 0 / +100 / −100 %. Charging logic modelled on FlySkyOS.
  Can be flashed directly over MC 1.0 and MC 1.1.
- **MC 1.0**: first MC build: internal CRSF module on the Bluetooth port, Lua `usbConnected()` and
  `getChargeState()`, charge screen with voltage and percent, version display.

## Legal

EdgeTX is licensed under the GPLv2. The patches are released under the same licence. The FRM301
support was worked out by capturing the serial connection between radio and module under
FlySkyOS and by reading the original firmware. No FlySky code is included. Use at your own risk. Always test range and failsafe before flying or driving.

## Credits

Made by **MisterCreators Custom MOCs** ([mistercreator.de](https://mistercreator.de)).
Based on [EdgeTX](https://github.com/EdgeTX/edgetx).
