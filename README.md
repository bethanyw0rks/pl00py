# Ploopy A+ firmware update reference

**Edit → build → flash → test.** Docker builds the firmware file on your Mac. To apply a build, copy its `.uf2` file to the Ploopy’s **RPI-RP2** drive. You can compile as often as you like and flash only the builds you want to try.

## 1. Edit the QMK source

Your checkout is at `~/Documents/Junk Drawer/ploopy/work/qmk_firmware`. Open it in VS Code, then find these files inside the checkout:

| What to change | File |
| --- | --- |
| Drag-scroll sensitivity and other device settings | `keyboards/ploopyco/aplus/config.h` |
| Buttons and layers | `keyboards/ploopyco/aplus/keymaps/default/keymap.c` |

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

The bottom-left bootloader shortcut clears stored button mappings and onboard settings so the new QMK defaults load. VIA and QMK Toolbox are optional for this workflow. If drag scroll returns to hold mode, press the **right knob** to enter the control layer, press the **bottom-right button** once to switch to toggle mode, then press the right knob again to exit.