# Cooee SDR

Cooee SDR is open replacement firmware for the **Malahit-DSP1** software-defined
receiver (STM32H743, 480 × 320 touch screen).

It has its own touch-screen layout, and adds many digital-mode decoders that run on
the radio itself. All of the code is new: the DSP chain, the user interface
and the decoders. It has no activation or licence mechanism. The licence is GPL v3.

## What it does

- **Receiver:** AM, SAM, LSB, USB, CW, NFM, and WFM mono or stereo with RDS. Variable
  filters, AGC, noise blanker, noise reduction (spectral, or neural: Cooee NR, the
  radio's own voice and CW networks), squelch, EQ and notch. 160 kHz
  span.
- **Screen and controls:** buttons for BAND, MODE, FILTER, DSP, DECODE and MENU on
  the left, what the knobs do on the right, and the frequency, S-meter, spectrum and
  waterfall between them. Tap the spectrum to tune onto a signal. Shortwave station names
  over the spectrum. 64 memories.
- **Decoders on the radio:** FT8, FT4, WSPR, CW, RTTY, weather-balloon radiosondes,
  Horus balloons, APRS, AIS, POCSAG pagers, SSTV pictures, Meshtastic, NAVTEX,
  radiofax, M17, 433 MHz weather sensors, the NCDXF beacons and WWV time signals. FT8, FT4 and WSPR stations show on a world map and an azimuth map
  around your locator.
- **USB:** a log and command console, Kenwood TS-480 CAT control, USB audio (receiver
  audio and I/Q), and a live copy of the screen in a web browser, where you can also
  operate the radio.

![The main screen with FT8 decodes](images/main.png)

*The main screen with FT8 decodes in the text lines at the bottom.*

![The azimuth map with a station selected](images/wspr_azimuth_sel.png)

*The azimuth map of WSPR stations heard, with one selected. (Both rendered by the
firmware's own screen code in the PC test, with test data.)*

## Status

The firmware runs every day on the developer's radio. On this wiki:

- **On air** means it decodes real signals on that radio.
- **Host-tested** means it is tested on a PC with synthetic signals or recordings, but
  not yet with a real signal on the radio.

| Works on air | Host-tested only |
|---|---|
| Receiver, all modes; FT8/FT4; WSPR; APRS; AIS; SSTV; POCSAG; Meshtastic; WEFAX; ISM (Nexus sensors) | CW, RTTY, radiosondes, Horus, NAVTEX, M17, ISM (other sensors), NCDXF, WWV |

The repository's `docs/ROADMAP.md` has the full status.

## Pages

- [[Installing]]: install from the browser (Chrome or Edge), or download the firmware, back up the stock firmware and flash over USB,
  and go back to stock.
- [[Using the radio|Using-the-radio]]: the screen, knobs, screens and menus, memories,
  clock and locator.
- [[Decoders]]: how to use each decoder and what to expect.
- [[USB connections|USB-connections]]: console, CAT, USB audio and the screen on a PC.
- [[Building from source|Building-from-source]]: for developers.

## Important

- **Back up your stock firmware before you install.** The backup is the only way back
  to the original firmware: it holds data that is specific to your radio. See
  [[Installing]].
- Cooee SDR is not made or supported by the makers of the Malahit receiver.
- The USB ID `1209:0001` is a test ID.
