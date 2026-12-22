# Building from source

This page is for developers. To install a ready-built image, see [[Installing]].

## Tools

- `arm-none-eabi-gcc` 13 or newer. CI and the committed images use 14.2 (Arm GNU
  Toolchain 14.2.Rel1).
- GNU make.
- A host C compiler (gcc or clang) for the tests.
- `dfu-util` 0.9 or newer, to flash over USB.
- Optional: Python 3 with `unicorn` for the smoke test; OpenOCD 0.12 or newer and an
  ST-Link for debugging.

The third-party code (ft8_lib, TinyUSB, CMSIS) is in `third_party/`, pinned to the
versions in `third_party/VERSIONS.txt`. Nothing else is downloaded during the build.

## Build, test and flash

```bash
make              # firmware: build/malahit.elf, .bin and .hex
make NN=1         # the same, with the neural decoders CW-DEEP and RTTY-DEEP
make test         # host tests: drivers against stock vectors, DSP, UI, every decoder
make smoke        # boot the firmware in the Unicorn emulator, compare its set-up with stock
make dfu          # ask the running firmware to restart in DFU mode
make flash-dfu    # write build/malahit.bin over USB DFU
make settime      # set the radio's clock from the computer
make flash-swd    # write over an ST-Link
make rtt          # log over the ST-Link (RTT)
```

`make dfu` and `make settime` find the radio's console port
(`/dev/serial/by-id/*Cooee_SDR*-if00`) by themselves.

The image must stay under **1 MB**: the radio's ROM DFU bootloader hangs when it erases
the second flash bank, so the linker script refuses a larger image.

## Continuous integration

GitHub Actions runs `make test`, `make` and `make smoke` on every push and pull
request. A pushed tag `v*` publishes a GitHub Release with the images
(`.bin`, `.hex`, `.elf`, `SHA256SUMS` and the install guide).

## Repository layout

```
app/        main loop, radio control, settings (FRAM), CAT, USB descriptors
hal/        STM32 clocks, GPIO, SAI/DMA, MPU, USB (TinyUSB CDC + UAC1), DFU, FRAM, RTC,
            fault capture and watchdog
drivers/    portable chip drivers: MSI001 tuner, NAU88C22 codec, front end, ILI9488
            display, FT6x36 touch, encoders
dsp/        portable DSP: receive chain (all modes), RDS, AGC/NR/EQ/squelch, noise
            blanker, spectrum FFT, I/Q taps for the decoders
ui/         graphics, fonts, spectrum/waterfall, screens and menus, console, screen
            mirror, QR codes
decoders/   all decoders, time sync, geometry
host/       PC tests (make test)
web/        the screen-mirror page (index.html) and its protocol test
tools/      filter design, font generation, Unicorn smoke test, rtty_nn (RTTY-DEEP training)
models/     our own neural model weights (rttynn.bin: RTTY-DEEP)
third_party/  pinned copies of ft8_lib, TinyUSB, CMSIS
docs/       roadmap, bench bring-up guide, verified stock findings, decoder notes
firmware/   a recent ready-built image and the install guide
```

## Design notes

- **Portable code is tested on the PC.** Drivers, DSP, the UI and every decoder are
  plain C with no hardware access, so `make test` runs them on the host: the UI test
  renders the real screens (the screenshots on this wiki), and the decoder tests feed
  synthetic signals or recordings and check the output.
- **Hardware facts** come from the stock firmware and are recorded in
  `docs/stock-1.10d-verified-findings.md`. Where older documents disagree with it, that
  document is correct.
- **Memory:** decoders that need large buffers allocate them from the heap only while
  they are selected (for example FT8 328 KB, RTTY-DEEP 277 KB, CW-DEEP 286 KB). The
  console command `status` shows heap use.
- **Neural decoders:** CW-DEEP runs DeepCW's model with int8 weights; RTTY-DEEP is our
  own model, trained with `tools/rtty_nn`. They are left out of the default build and
  the released images (which are then 535 KB instead of 957 KB); `make NN=1` builds
  them in. The host tests always test them. In an `NN=1` firmware, the console command
  `nnbench` times one run of each network on the radio.

## Documentation in the repository

- `README.md`: features, limitations, build.
- `firmware/Install.md`: the install guide.
- `docs/BENCH-BRINGUP.md`: bench procedure, controls, console commands, decoder notes
  and bench results.
- `docs/ROADMAP.md`: feature status.
- `docs/decoders-cw-rtty.md`, `docs/rx-modes-dsp.md`, `docs/audio-proc.md`: design
  notes.

## Licence

GPL v3. Third-party code: ft8_lib (MIT), TinyUSB (MIT), CMSIS (Apache-2.0). The Horus
decoder is ported from horusdemodlib (LGPL-2.1), the WSPR decoder from wsprd (GPL), and
CW-DEEP uses DeepCW's model (MIT).
