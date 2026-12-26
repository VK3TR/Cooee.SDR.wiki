# USB connections

Connect the radio to a computer with a USB data cable. It appears as USB device
`1209:0001`, "Cooee SDR", with three serial ports:

| Port (Linux name) | Use |
|---|---|
| `/dev/serial/by-id/usb-Cooee_SDR_<serial>-if00` | Log and command console |
| `...-if02` | CAT control (Kenwood TS-480) |
| `...-if04` (`-if07` with USB audio on) | Screen on a PC |

On Windows they are three COM ports. The screen port is usually the highest number.

On Linux, if a program cannot open a port, add yourself to the `dialout` group and log
in again.

## Console

The console port shows a log: the boot report, each decode, and status lines every
5 s. You can also type commands. Any terminal program works, for example:

```bash
picocom /dev/serial/by-id/usb-Cooee_SDR_*-if00
```

Everything logged since power-on (up to 8 KB) is kept until a terminal opens the port,
so you see the boot lines. If text was dropped, the log says
`[log: N bytes dropped]`.

Type `help` for the full list. The main commands:

| Command | Effect |
|---|---|
| `ver` | Firmware version |
| `status` | Boot report again: FRAM, settings, clock, battery, receiver, heap, last reset cause |
| `tune N` | Tune to N kHz |
| `mode am\|usb\|lsb\|nfm\|wfm\|cw\|sam` | Demodulator |
| `dec ...` | Decoder (see [[Decoders]]) |
| `mycall CALL` | Your call sign, for FT8/FT4 |
| `qth LOCATOR` | Your Maidenhead locator |
| `mem N HZ MODE`, `mem N off` | Set or clear BAND memory N (1–50) |
| `gain N`, `att N`, `lna on\|off\|auto`, `mixer on\|off`, `preamp on\|off` | Receiver gain controls |
| `out hp\|spk\|both` | Audio output |
| `utc MS [DAY]` | Set the clock: milliseconds since midnight UTC, and optionally the date as days since 1970-01-01 (used by `make settime`) |
| `usbaudio` | Restart once with USB audio on |
| `save` | Save the settings now |
| `dfu` | Restart into the DFU bootloader for a firmware update |

From a copy of the repository, `make settime` sets the radio's clock and date from the computer,
and `make dfu` sends `dfu`.

## CAT control

The CAT port emulates a **Kenwood TS-480**, as the stock firmware does. Logging and
digital-mode programs can read and set the frequency and mode. Choose TS-480 in the
program and the radio's CAT port.

It answers `ID`, `FA` / `FB` (one VFO), `MD`, `IF`, `SM` (S-meter), `AG` (audio
level), `AI`, `PS`, `FR`, `FT`, `RX`, `FW`, `RS` and `KS`. The radio is a receiver, so
`TX` is refused (`?;`).

Example: `FA00014074000;` tunes 14.074 MHz; `MD2;` sets USB.

## USB audio

Turn on **USB audio** in MENU > System. It takes effect at the next power-on. Or type
`usbaudio` on the console for one boot only.

Two capture devices then appear on the computer:

- **"USB Audio":** the receiver audio, 16 kHz mono, as the speaker plays it (before the
  volume control).
- **"USB Audio #1":** the I/Q signal, 160 kHz stereo (left = Q, right = I), for SDR
  programs on the computer.

On Linux, for example:

```bash
arecord -D hw:N,0 -f S16_LE -r 16000 audio.wav
arecord -D hw:N,1 -f S16_LE -r 160000 -c 2 iq.wav
```

On Linux the radio's input is named after its USB ID: "pid.codes Test PID".

With USB audio on, the screen port moves from `-if04` to `-if07`.

## Screen on a PC

The radio sends a live copy of its screen to a web page,
[vk3tr.github.io/Cooee.SDR](https://vk3tr.github.io/Cooee.SDR/) (`web/index.html` in the
repository). In the page you can see the screen, touch it with the mouse, turn the knobs,
take screenshots and listen to the radio.

![The screen mirror page in Chrome](images/mirror-page.png)

*The page in Chrome, showing the radio's main screen (a frame captured from the radio,
on a quiet 2 m channel).*

The page is one self-contained file. Nothing needs to be installed and no server is
needed. It needs **Chrome or Edge** on a desktop computer (it uses Web Serial, which
Firefox and Safari do not have). The radio's own screen keeps working, and the mirror
costs nothing while no page is connected.

### Connect

1. Connect the radio with USB.
2. Open **https://vk3tr.github.io/Cooee.SDR/** in Chrome or Edge. To use it offline,
   open `web/index.html` from the repository instead: double-click it, drag it onto the
   browser, or press Ctrl+O. You can copy the file anywhere.
3. Press **Connect** and choose the radio's **screen** port: on Linux the one ending in
   `-if04` (usually `ttyACM2`; `-if07` with USB audio on); on Windows usually the
   highest of the three COM numbers. If you choose the wrong port, the page says so.

The browser remembers the port, so the page reconnects by itself next time.

### Controls

- **Click or drag** on the screen copy to touch the screen.
- **Mouse wheel:** tuning knob. Over a digit of the frequency, the wheel steps that digit
  (for example the 1 kHz digit by 1 kHz a notch). **Shift + mouse wheel:** volume knob.
- **Keys:** left and right arrows turn the tuning knob, up and down arrows the volume
  knob. Enter presses the tuning knob and Space the volume knob; hold for 1 s for a
  long press.
- The buttons under the screen do the same. **Reset settings** is the same as holding
  both knobs (it asks first).
- **Screenshot** saves the screen as a PNG. **Size** scales the screen copy.
- **Sync time** sets the radio's clock (and its RTC) to the computer's time, in UTC. Use it
  when the computer keeps its clock by the internet (NTP), which most do. Needs firmware
  from 2026-12-26 on; older firmware ignores it.

### Listen

**Listen** plays the radio's audio on the computer.

1. Turn on **USB audio** in the radio's MENU > System first, and power the radio off and
   on.
2. Press Listen, and allow the microphone when the browser asks: that is how a web page
   gets an audio input.
3. Use the page's volume slider: the audio is taken before the radio's volume control.
   Expect a short delay behind the screen.

On Linux, a page opened from a file is not told the names of the inputs, so it plays
the computer's **default** input. Make the radio ("pid.codes Test PID") the default
input in the sound settings. Opened from `localhost`, the page finds the radio by name
and lists the inputs to choose from.

**Mute radio speaker** switches the radio's own speaker off while the page is
connected. It comes back on when the page disconnects or closes.

### Band plan

The **Band plan** section, below the audio controls, holds the frequencies each decoder
tunes to when you pick it: FT8, FT4, WSPR, CW, RTTY, SSTV, APRS, AIS, MESH, HORUS, SONDE,
POCSAG, ISM, and the NAVTEX and WEFAX lists. Click its heading to open it.

1. Press **Load from radio**.
2. Change a frequency (kHz) or mode, or add or remove a row. A list holds up to 12
   entries (10 for NAVTEX and WEFAX). The single-channel services (APRS to ISM) have
   exactly one.
3. Press **Send to radio**. The radio checks the whole list first: if anything is wrong,
   it keeps its own lists and the page says so. Otherwise it uses them at once and keeps
   them when it is off.

**Reset radio to defaults** puts the built-in lists back. **Save file** and **Open file**
keep a copy on the computer. The amateur band limits, the NCDXF beacon frequencies and
the WWV frequencies cannot be changed.

### Memories

The **Memories** section holds the 64 BAND memories, in 4 pages of 16. Press **Load from
radio**, then change the frequency (kHz), mode or passband (Hz) of any cell. Clear the
frequency to empty a cell. You can also empty or sort a page. **Send to radio** replaces
all 64 at once; the radio checks them first and saves them a few seconds later.
**Save file** and **Open file** keep a copy on the computer.

Both sections need firmware from 26 December 2026 or later; with older firmware the page
says the radio did not answer. Both were contributed by DL8LDN.

### Notes

- Colours are sent at 16 bits per pixel, so the copy can differ very slightly from the
  radio's panel.
- On the radio, the screen copy, Listen and the speaker mute are checked. Touch and
  knob input from the browser are tested on the PC.
