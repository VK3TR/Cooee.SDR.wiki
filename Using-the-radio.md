# Using the radio

Cooee SDR follows the stock Malahit manual for the screen, knobs and menus. This page
gives a summary, and the places where Cooee SDR is different or adds something.

*Most screenshots on this page are rendered by the firmware's own screen code in the
PC test (`host/test_ui`), with test data.*

## The main screen

![Main screen](images/main.png)

From the top:

1. **Indicator row:** SQL, NB, NR, AGC, ANT, PRE, the mode, AGC gain, volume, the
   filter (FLT) and the battery. Tap a box to switch it or step it. The mode box opens
   SELECT MODE.
2. **S-meter** with the SNR, and the **frequency**. Tap the S-meter for the HARD menu.
   Tap the frequency for the keypad.
3. **Info strip:** zoom, tuning step, the decoder (green with `*` while it is busy),
   STEREO and the RDS station name on WFM, and the UTC clock (white).
4. **Spectrum** with the frequency scale and a red marker at the dial frequency.
5. **Waterfall.**
6. **Decoder lines:** three lines of decoded text when a decoder is on. Tap them to
   clear them.
7. **Buttons:** HARD, AUDIO, VISUAL, NR (switches noise reduction), MODE and BAND.

Some decoders use the spectrum and waterfall area for a picture: SSTV, WEFAX, the
QR code of a balloon's position, and the spot map of FT8, FT4 and WSPR (see
[[Decoders]]). With FT8, FT4 or WSPR, the spectrum and waterfall show the audio from
0 to 3 kHz instead of the radio band; hold them for 0.8 s for the spot map.

## Knobs and touch

| Control | Action |
|---|---|
| Tuning knob | Tune by the step; fast turns tune ×10. In BAND: next or previous page. |
| Volume knob | Volume. In a menu, with a tile selected: change that tile's value. |
| Tuning-knob button, short / long | Next tuning step / AM → USB → LSB. |
| Volume-knob button, short / long | Output speaker → headphones → both / save the settings now. |
| Both knob buttons held | Reset all settings to defaults (stock manual §6.1). |
| Any knob button in a menu | Close the menu. |
| Tap the FLT box (it turns yellow) | The knobs set the filter: tuning knob = low edge, volume knob = high edge. |
| Tap the frequency | Keypad (below). |
| Tap the output icon | Speaker → headphones → both. |
| Tap the spectrum or waterfall | Tune there, rounded to the nearest kHz. *(Cooee SDR)* |
| Hold the spectrum or waterfall 2 s | Zoom 1× / 2× / 4× (160 / 80 / 40 kHz span). *(Cooee SDR)* |
| Tap the battery icon | The FLT box shows the battery voltage for 2 s. |
| Hold the VISUAL button 0.8 s | Inverted colours on / off (black ↔ white). Kept when the radio is off. The PC screen mirror still shows normal colours. *(Cooee SDR)* |
| Power button, short / hold 1.5 s | Display off and on / save the settings and power off. |
| Volume-knob button held at power-on | USB DFU bootloader, for installing firmware (as stock). |

Settings are saved to the FRAM 4 s after the last change, and at power-off. An orange
dot under the output icon means unsaved changes; it flashes green when they are saved.

## Keypad

![Keypad](images/keypad.png)

Type the frequency with the digits and `.`, then press **MHz** or **kHz**. **CLR**
clears, **<** deletes one digit, **X** closes the keypad. The keypad tunes exactly to
what you type.

## Menus

A tap on a tile selects it (green border). Then the volume knob changes its value.
On-off tiles switch with a tap. Some list tiles also step with a tap (noted below).

### HARD

![HARD menu](images/hard.png)

EN1 / EN2 reverse (knob direction), Vbat control, SW antenna, PREAMP, ATT, RF GAIN,
LNA/MIX1 and MIX/MIX2 gain reduction, F correct (frequency correction in Hz), USB
audio (see [[USB connections|USB-connections]]), Haptic, Set Clock, Set Grid and HW Status.

- **RF GAIN**: the tuner's IF gain, 0 to 59 dB. From 30 MHz up (VHF and higher), where
  signals are weaker, the radio adds 20 dB to it, up to 59 dB. One step past 59 is **AGC**: the radio
  sets the gain itself. On a quiet band it rises 3 dB a second up to 59; when a strong
  signal anywhere in the receiver's 160 kHz window would overload it, the gain drops at
  once. After bursts (data, pagers) it waits before rising again, so the next burst does
  not overload it. The S-meter and the scope allow for the gain, so their readings do
  not jump. HW Status shows the gain in use (Tuner line).
- **LNA/MIX1 GR** (a tap steps it): Disable, Enable or **Auto**. Auto turns the tuner's
  LNA gain reduction on between 1.8 and 4.5 MHz (160 and 80 m) only. Without the
  optional HF board's band filters, strong medium-wave broadcast stations reach the
  tuner and, at night, mix into false AM "stations" on 80 m. The gain reduction removes
  them. At night on 80 m the band's own noise is usually far stronger than the radio's,
  so little sensitivity is lost. A medium-wave reject filter in the antenna lead is the
  alternative that keeps full gain.
- **Haptic** (a tap steps it): feedback for each button tap: Off, Audio (a click),
  Flash (the screen inverts for about 60 ms) or Both.
- The attenuator, LF preselector and SW antenna select need the optional HF board
  ("SDR Front End", antenna socket on the board). The firmware powers the board and
  drives its relay like stock: SW antenna Hi-Z applies only at or below 50 MHz, above
  that the relay is always on 50 Ohm. Reception with the board is confirmed by a tester;
  the attenuator, preselector and Hi-Z path are not checked yet.

### Set Clock

![Set Clock](images/clock.png)

Sets the UTC time by hand. Tap the arrows above and below the hours, minutes and
seconds, or tap a field (green) and turn the volume knob. **Set** sets the clock;
**Back** leaves it unchanged. The real-time clock keeps the time across power-off.

FT8, FT4 and WSPR need the time within about 1 s. After you set it, FT8 decodes keep
it correct (the clock turns green).

### Set Grid

![Set Grid](images/grid.png)

Sets your home Maidenhead locator, six characters: two letters A–R, two digits, and
two letters a–x. Tap the arrows above and below each character (they wrap), or tap a
character and turn the volume knob. The centre of the locator square shows below.
**Set** saves it; **Back** leaves it unchanged. The tile in HARD shows the locator.

The balloon, APRS, AIS and Meshtastic decoders use it to show the distance and bearing
to each station. The console command `qth` does the same.

### HW Status

![HW Status](images/hw-status.png)

The radio's main hardware on the left, and how it is being used on the right, updated
every second:

| Left | Right |
|---|---|
| Firmware version, processor and its revision, CPU clock | DSP load: the share of the CPU the receiver's signal processing takes |
| Flash and SRAM size | Heap and stack in use (decoders take heap only while selected) |
| Tuner (MSI001) and audio codec (NAU88C22) | Firmware size, against the 1 MB the USB update can write |
| Display and touch controller | I/Q sample rate and blocks per second (78 when all is well) |
| Reference oscillator: the 22 MHz TCXO, or the internal fallback if it failed | Audio underruns, battery, USB audio state, time since power-on |

Tap anywhere on it to go back to HARD.

### AUDIO

![AUDIO menu](images/audio.png)

Noise blanker (on, threshold, configuration 1–4), AGC mode (off, fast, medium, slow,
long), AGC limit and gain, EQ presets, WFM stereo, the noise reduction threshold (NR
itself is the **NR** button), squelch and its threshold, adaptive squelch, and a manual
notch with its frequency.

**Filter BW** shows the current mode's audio filter and opens FILTER BANDWIDTH: the low
and high edges, with an arrow above and below each to move it 50 Hz. The knobs work as
they do after a tap on the FLT box: the tuning knob moves the low edge, the volume knob
the high edge. **Back** returns to AUDIO.

![FILTER BANDWIDTH](images/filter.png)

### VISUAL

![VISUAL menu](images/visual.png)

Backlight brightness (minimum and maximum), dimming and sleep times, LCD sleep, FFT
averaging and scale, **FFT color** (a tap steps through Rainbow, Turbo, Inferno, Magma
and Okabe-Ito, a palette for colour-blind users), the split between spectrum and
waterfall, and the waterfall speed and gain.

**Font** (a tap toggles) chooses the lettering for the whole screen: **Default** (DejaVu
Sans Mono) or **Cooee** (Cooee Mono Regular and Bold, and Cooee Display Black on the
splash screen). Each Cooee character fills the same space as the Default one, so every
screen keeps its layout.

![The Cooee font](images/font_cooee.png)

**DC reject** (on by default) removes the spike at the centre of the scope at 1× zoom.
The spike is the tuner's own low-frequency noise around its LO, which sits 12 kHz
below the tuned frequency (at 2× and 4× it is 12 kHz left of centre). The scope
learns its shape over a couple of seconds and flattens it; a real signal there still
shows. Only the scope and waterfall change: what you hear is unaffected. Set it to
Disable to see the raw spectrum.

### MODE

![SELECT MODE](images/mode.png)

The demodulator (USB, LSB, AM, NFM, WFM, CW, SAM), the **Decoder** tile, **Min SNR**
(hides weaker FT8, FT4 and WSPR decodes), and the RTTY settings. A tap on a demodulator
chooses it and returns to the main screen. In AM, tap AM again to switch between AM and
AM BC (broadcast filter).

- The **Decoder** tile opens the decoder choice. See [[Decoders]].
- **RTTY baud, RTTY shift, RTTY reverse** (a tap steps each one): fixed values or
  **Auto**. See [Decoders: RTTY](Decoders#rtty-and-rtty-deep).

### BAND

![BAND memories](images/band.png)

50 memory channels on 5 pages; the tuning knob changes the page. **Tap** a cell to
recall it and return to the main screen, **hold** it to store the current frequency and mode. Pages 4 and 5 come set
with the NAVTEX and radiofax frequencies (see [[Decoders]]). The console command `mem`
also sets memories.

## Power, battery and reliability

- The battery percentage shows at the top right; tap it to see the voltage. The HARD
  menu's Vbat control setting is stored but has no effect yet.
- **If the radio crashes or hangs**, it restarts by itself (a watchdog acts after about
  8 s). The next start has the decoder off, and the console's `status` command shows
  why it restarted. Please report that line.
- If the crystal oscillator fails to start, the radio still starts (with no
  reception), so the screen, console and firmware update still work.

## Known limitations

- The S-meter is not calibrated against a signal generator.
- WFM stereo on headphones is not yet checked by ear (left and right could be swapped).
- Stock's USB audio output (PC to radio) and USB network functions are not provided.
