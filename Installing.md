# Installing

You do not need a compiler to install Cooee SDR. You write a ready-built image to the
radio over USB.

## 1. Get the image

- **Recommended:** download the files from the latest release on the repository's
  **Releases** page. Each release is built by CI from a version tag, after all the
  tests pass.
- **Alternative:** the repository's `firmware/` folder has an image of a recent commit.
  It can be newer or older than the latest release.

| File | Use |
|---|---|
| `cooee-sdr-<version>.bin` | Raw image for address `0x08000000`. Use it with `dfu-util`. |
| `cooee-sdr-<version>.hex` | The same image as Intel HEX. Use it with STM32CubeProgrammer or an ST-Link. |
| `cooee-sdr-<version>.elf` | Releases only: with debug symbols, for a debugger. Not needed to install. |
| `SHA256SUMS` | Checksums of the `.bin` and `.hex` files. |

Check the files before you start:

```bash
sha256sum -c SHA256SUMS
```

On Windows: `certutil -hashfile cooee-sdr-<version>.bin SHA256`, then compare the
result with `SHA256SUMS`.

The image is about 830 KB. It must stay under 1 MB: the radio's ROM bootloader cannot
write the second flash bank.

## What you need

- A USB **data** cable (some cables can only charge).
- **Linux or macOS:** `dfu-util` 0.9 or newer (`apt install dfu-util`,
  `brew install dfu-util`). On Linux, if `dfu-util` says "Cannot open DFU device", use
  `sudo` or add a udev rule for `0483:df11`.
- **Windows:** STM32CubeProgrammer from ST (it includes the DFU driver), or `dfu-util`
  with the WinUSB driver installed with Zadig.
- Optional: an ST-Link on connector **J2 (SWD)** and OpenOCD 0.12 or newer.

## 2. Put the radio in DFU mode

1. Switch the radio off.
2. Hold down the **volume-knob button**.
3. Connect the USB cable to the computer.
4. Push the power button.
5. Release the volume knob.

The screen stays dark. This is correct. Check that the computer sees the radio:

```bash
dfu-util -l
```

The result must include `0483:df11` and `@Internal Flash  /0x08000000/16*128Kg`. If
it does not, do the steps again. The power button does not end DFU mode (see
[Leave DFU mode](#leave-dfu-mode)).

## 3. Back up the stock firmware (do not skip)

Do this before you write anything to the radio. The vendor's recovery file does **not**
have the data that is specific to your radio (at `0x080E0000`); your own copy has it.

Read all 2 MB of flash two times, and compare the two files:

```bash
dfu-util -a 0 -s 0x08000000:2097152 -U stock_full_2MB.bin
dfu-util -a 0 -s 0x08000000:2097152 -U check.bin
cmp stock_full_2MB.bin check.bin && echo "backup OK"
```

Each read takes about one minute. Both files must be exactly 2 097 152 bytes and
`cmp` must show no differences.

**Windows (STM32CubeProgrammer):** select **USB**, click **Connect**, then **Read**
address `0x08000000`, size `0x200000`, and save it as a `.bin` file. Read a second time
and compare (`fc /b stock_full_2MB.bin check.bin`).

**With an ST-Link:**

```bash
openocd -f interface/stlink.cfg -f target/stm32h7x.cfg \
  -c "init; reset halt; flash read_bank 0 stock_bank0.bin; flash read_bank 1 stock_bank1.bin; exit"
```

If this read fails with a protection error, stop. Do not remove the protection: that
erases the chip.

Keep the backup safe:

- Keep two copies, on different disks.
- Do not share it or put it in a repository. It is vendor firmware with data specific
  to your radio.
- Write down its checksum: `sha256sum stock_full_2MB.bin`.

**Your stock settings are safe.** The stock firmware keeps its settings and memories in
the FRAM chip, not in flash. Cooee SDR keeps its own settings at FRAM address `0x4000`,
which stock does not use, and never writes over data that is not its own. If you go
back to stock, your stock settings are still there.

## 4. Install

With the radio in DFU mode:

```bash
dfu-util -a 0 -s 0x08000000:leave -D cooee-sdr-<version>.bin
```

Look for `File downloaded successfully`. A `get_status` error after that line is
normal: the radio restarts at once and starts the new firmware.

**Windows (STM32CubeProgrammer):** select **USB**, **Connect**, open
**Erasing & programming**, choose `cooee-sdr-<version>.hex`, tick
**Verify programming**, and click **Start Programming**. Then disconnect and switch the
radio off and on.

**With an ST-Link:**

```bash
openocd -f interface/stlink.cfg -f target/stm32h7x.cfg \
  -c "program cooee-sdr-<version>.hex verify reset exit"
```

## 5. Check that it works

After about 1.3 s the screen shows `14.074.000`, `USB`, a spectrum and a waterfall.

The radio also appears on the computer as USB device `1209:0001`, "Cooee SDR", with a
serial console. On Linux:

```bash
picocom /dev/serial/by-id/usb-Cooee_SDR_*-if00
```

Type `ver`: it shows the version you installed. Type `help` for all commands.

Then set the clock once (needed for FT8, FT4 and WSPR). From a copy of the repository:
`make settime`. Or set it on the radio with **MENU > System > Set clock** (see
[[Using the radio|Using-the-radio]]).

**If the screen stays dark** or the radio does not start, put it in DFU mode again
(step 2). The DFU bootloader is in the chip's ROM, so a bad flash cannot remove it. If
the knob method does not work, switch the radio off, fit jumpers **JP1 and JP3**
(BOOT0), and switch it on: it starts in DFU mode. Remove the jumpers afterwards.

## Install a later version

While Cooee SDR runs, you do not need the knob. Type `dfu` on the serial console and
the radio restarts in DFU mode (from the repository, `make dfu` does this). Then do
step 4 with the new image.

## Go back to the stock firmware

Put the radio in DFU mode (step 2), then write your full backup:

```bash
dfu-util -a 0 -s 0x08000000:leave -D stock_full_2MB.bin
```

This writes all 2 MB, so it takes longer than an install. With an ST-Link backup:

```bash
openocd -f interface/stlink.cfg -f target/stm32h7x.cfg \
  -c "program stock_bank0.bin 0x08000000 verify; program stock_bank1.bin 0x08100000 verify; reset; exit"
```

## Leave DFU mode

To leave DFU mode without writing anything:

```bash
dfu-util -a 0 -s 0x08000000:1024:leave -U leave.bin
```

A `get_status` error at the end is normal. The radio restarts after about 15 s. Delete
`leave.bin` afterwards.
