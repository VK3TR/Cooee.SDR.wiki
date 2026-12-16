# Cooee SDR

Cooee SDR is open replacement firmware for the **Malahit-DSP1** software-defined
receiver (STM32H743, 480 × 320 touch screen).

It keeps the stock firmware's look and controls, and adds many digital-mode decoders
that run on the radio itself. All of the code is new: the DSP chain, the user interface
and the decoders. It has no activation or licence mechanism. The licence is GPL v3.

![The main screen on the radio: 20 m, FT8 decoder on](images/radio-main.png)

*The main screen, captured from the radio over USB: 20 m with the FT8 decoder on.*

## What it does

- **Receiver:** AM, SAM, LSB, USB, CW, NFM, and WFM mono or stereo with RDS. Variable
  filters, AGC, noise blanker, noise reduction, squelch, EQ and notch. 160 kHz span.
- **Screen and controls:** as stock: indicator row, S-meter, frequency, spectrum,
  waterfall, and the HARD, AUDIO, VISUAL, NR, MODE and BAND menus. Tap the spectrum to
  tune.
- **Decoders on the radio:** FT8, FT4, WSPR, CW, RTTY, two neural-network decoders
  (CW-DEEP and RTTY-DEEP), weather-balloon radiosondes, Horus balloons, APRS, AIS,
  POCSAG pagers, SSTV pictures, Meshtastic, NAVTEX, radiofax and M17.
- **USB:** a log and command console, Kenwood TS-480 CAT control, USB audio (receiver
  audio and I/Q), and a live copy of the screen in a web browser, where you can also
  operate the radio.

![The main screen with FT8 decodes](images/main.png)

*The main screen with FT8 decodes in the three text lines at the bottom. (Rendered by
the firmware's own screen code in the PC test, with test data.)*

## Status

The firmware runs every day on the developer's radio. On this wiki:

- **On air** means it decodes real signals on that radio.
- **Host-tested** means it is tested on a PC with synthetic signals or recordings, but
  not yet with a real signal on the radio.

| Works on air | Host-tested only |
|---|---|
| Receiver, all modes; FT8/FT4; WSPR; APRS; AIS; SSTV | CW, CW-DEEP, RTTY, RTTY-DEEP, radiosondes, Horus, POCSAG, Meshtastic, NAVTEX, WEFAX, M17 |

The repository's `docs/ROADMAP.md` has the full status.

## Pages

- [[Installing]]: download the firmware, back up the stock firmware, flash over USB,
  and go back to stock.
- [[Using the radio|Using-the-radio]]: the screen, knobs, menus, memories, clock and
  locator.
- [[Decoders]]: how to use each decoder and what to expect.
- [[USB connections|USB-connections]]: console, CAT, USB audio and the screen on a PC.
- [[Building from source|Building-from-source]]: for developers.

## Important

- **Back up your stock firmware before you install.** The backup is the only way back
  to the original firmware: it holds data that is specific to your radio. See
  [[Installing]].
- Cooee SDR is not made or supported by the makers of the Malahit receiver.
- The USB ID `1209:0001` is a test ID.
