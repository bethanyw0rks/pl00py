# Ploopy A+ firmware update reference

**Edit → build → flash → test.** Docker builds the firmware file on your Mac. To apply a build, copy its `.uf2` file to the Ploopy’s **RPI-RP2** drive. You can compile as often as you like and flash only the builds you want to try.

## What changed from Ploopy's stock firmware

- **Right-handed base layer.** Swapped middle click and drag scroll. The inner top-right button is now middle click, and the bottom-right button is drag scroll.
- **Drag-scroll button.** Hold it and roll the ball to scroll, then release to stop. Double-tap to latch scrolling on, then tap once to turn it off. The control layer still offers single-tap toggle mode.
- **Ball drag-scroll sensitivity.** Set both drag-scroll divisors to `12.0`. Ploopy's stock settings were `1.0` horizontal and `0.3` vertical.
- **Physical scroll knobs on macOS.** Lowered `TMAG5273_LOWRES_TICK_SIZE` from `480` to `320` so both knobs send more ticks per turn in the base layer.
- **Mission Control gesture on macOS.** The upward flick opens or closes Mission Control.
- **Build setup.** Added the missing `modules/drashna` submodule entry so the A+ acceleration and gesture modules can be checked out. The Docker command below builds Ploopy's `rev2_001` target.

## Right-handed navigation layer

![Top-down map of the Ploopy A+ showing the six button assignments and the turn and press actions for both knobs](docs/base-layer-navigation.svg)

### macOS window management

In the right-handed base layer, hold the **left scroll knob**, flick the ball in the direction shown below, then release the knob to send the shortcut.

| Flick | Action | macOS shortcut |
| --- | --- | --- |
| Left | Previous Space | Control + Left Arrow |
| Right | Next Space | Control + Right Arrow |
| Up | Open or close Mission Control | Control + Up Arrow |

The firmware sends these shortcuts directly to macOS, so they work without LinearMouse.

## 1. Edit the QMK source

Your checkout is at `~/Documents/Junk Drawer/ploopy/work/qmk_firmware`. Open it in VS Code, then find these files inside the checkout:

| What to change | File |
| --- | --- |
| Drag-scroll sensitivity and other device settings | `keyboards/ploopyco/aplus/config.h` |
| Buttons and layers | `keyboards/ploopyco/aplus/keymaps/default/keymap.c` |
| Physical scroll knob sensitivity | `keyboards/ploopyco/common/tmag5273wheel.h` |

In `config.h`, `PLOOPY_DRAGSCROLL_DIVISOR_H` controls horizontal drag scroll and `PLOOPY_DRAGSCROLL_DIVISOR_V` controls vertical drag scroll. Larger values produce fewer scroll ticks for the same ball movement. Keep the `#define` at the start of each line when changing a value.

In `keymap.c`, edit `LAYER_NAV_RIGHT_HANDED` for the normal base layer. The left-handed layout has its own `LAYER_NAV_LEFT_HANDED` block. `MS_BTN3` is middle click and `PKC_DRAG_SCROLL` is drag scroll.

## 2. Compile with Docker

Make sure Docker is running, then paste this into Terminal:

```
cd "$HOME/Documents/Junk Drawer/ploopy/work/qmk_firmware" &&
docker run --rm --network none --user "$(id -u):$(id -g)" \
  -e SKIP_GIT=yes -v "$PWD:/qmk_firmware" -w /qmk_firmware \
  ghcr.io/qmk/qmk_cli make -j6 ploopyco/aplus/rev2_001:default &&
open -R "$PWD/ploopyco_aplus_rev2_001_default.uf2"
```

On success, QMK prints **Creating UF2 file for deployment** and Finder selects the new `ploopyco_aplus_rev2_001_default.uf2` in the checkout. If the build fails, fix the first compiler error before flashing. An older `.uf2` may still be in the folder.

## 3. Flash the firmware onto the Ploopy

1. Unplug the A+.
2. Hold the **bottom-left physical button** above the left knob while plugging it back in.
3. When **RPI-RP2** appears in Finder, copy the freshly built `.uf2` onto it.
4. The drive disappears as the A+ restarts. Test the change on the trackball.

The bottom-left bootloader shortcut clears stored button mappings and onboard settings so the new QMK defaults load. VIA and QMK Toolbox are optional for this workflow. Hold and double-tap are available by default after the reset. To switch to single-tap toggle mode, press the **right knob** to enter the control layer, press the **bottom-right button** once, then press the right knob again to exit.
