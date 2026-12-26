# Using the radio

Cooee SDR has its own screen layout. The six buttons for the screens are on the left,
what the two knobs do is on the right, and the frequency, S-meter, spectrum and
waterfall are in the middle.

*The screenshots on this page are rendered by the firmware's own screen code in the PC
test (`host/test_ui`), with test data.*

## The main screen

![Main screen](images/main.png)

- **Left rail:** BAND, MODE, FILTER, DSP, DECODE and MENU. A tap opens that screen; a
  second tap, or a press of either knob, goes back to the main screen. The open
  screen's button is highlighted.
- **Frequency** (orange MHz and kHz, white Hz). The digit of the tuning step is
  underlined. Tap the frequency for the keypad.
- **S-meter** with the level in dBm, a scale to S9+60, and the SNR. It is calibrated
  against a signal generator (see [S-meter](#s-meter)). Tap it for MENU > Radio.
- **Chips** under the frequency: the mode, the filter, the AGC, then only what is on
  (NB, SQL, NOTCH, PRE, HI-Z, ATT). Noise reduction is on the right rail. Tap the mode
  for MODE, the filter for FILTER, the AGC to step it (off, fast, medium, slow, long).
  Tap any other chip to switch it off.
- **Info line:** the zoom and span, the decoder (green with `*` while it is busy),
  STEREO and the RDS station name on WFM. At the right, **AUDIO** or **RF** switches the
  spectrum and waterfall between the radio frequencies and the receiver's audio (0–3 kHz);
  the button names the view a tap shows. FT8, FT4 and WSPR start on the audio, the rest on
  RF, and choosing a decoder goes back to its own. With FT8, FT4 or WSPR, the switches for
  the spot map are also at the right (see [[Decoders]]).
- **Spectrum**, drawn as a green line, with the frequency scale and a marker at the dial
  frequency, then the **waterfall**. MENU > Spectrum > Panorama share sets how the
  height is divided between them.
- **Decoder lines:** decoded text, when a decoder is on. Tap them to enlarge the text:
  the waterfall keeps the top fifth of the area (no spectrum line or scale) and the text
  shows the last 12 lines. Tap the text again for the normal layout. Hold the text 0.8 s
  to clear it.

  ![Decoder text enlarged](images/main_dec_big.png)

- **Right rail:** the UTC clock, the battery, what each knob does now (TUNE with the
  step, VOL with the volume) and what its push does, and the **noise-reduction box**:
  **NR OFF**, **NR** (spectral) or **NR N** (neural). Tap it to step through the three.

Some decoders use the spectrum and waterfall area for a picture: SSTV, WEFAX, the
QR code of a balloon's position, and the spot map of FT8, FT4 and WSPR. See
[[Decoders]].

### S-meter

The S-meter uses the IARU scale for HF:

- **S9** is −73 dBm (50 µV into 50 Ω). Each S unit is 6 dB, so S1 is −121 dBm.
- The scale goes from S0 (−127 dBm) to S9+60 (−13 dBm). Above S9 the reading shows the
  dB over S9 in amber, for example **S9+20**.
- The S reading is the nearest S unit to the dBm reading beside it. For example, S9 is
  from −76 to −70 dBm.

The meter measures the power in the receive filter, so on a weak signal it includes the
noise in the filter. The panorama's dBm scale and the squelch threshold use the same
calibration as the S-meter.

**Calibration.** On 25 December 2026, the S-meter was calibrated with a tinySA as a
signal generator. The tinySA was in low output mode (sine wave), and it was connected
through 20, 40 or 50 dB of fixed attenuators to the antenna socket. The radio was in USB,
with the carrier as a 1 kHz tone. Before the calibration, the meter read 13 dB low.

| Signal at the antenna socket | On 20 m the radio now reads |
|---|---|
| −121 dBm (S1) | −122 dBm (after the noise in the filter is subtracted) |
| −109 dBm (S3) | −110 dBm |
| −97 dBm (S5) | −98 dBm |
| −85 dBm (S7) | −85 dBm |
| −73 dBm (S9) | −73 dBm |
| −53 dBm (S9+20) | −53 to −54 dBm |
| −33 dBm (S9+40) | −33 dBm |

- From S1 to S9+40, the reading is correct to within about 1 dB.
- The reading stays correct when the RF gain changes. At S9+20 the radio reduced the gain
  from 30 to 18 dB, and at S9+40 to 0 dB, and the reading did not change.
- S9 reads −73 dBm on 80, 40 and 20 m. On 10 m it reads about 2 dB low (−75 dBm).
- At S9+40, the RF gain is at its minimum. A signal much stronger than −33 dBm overloads
  the receiver.

**To check the calibration yourself,** use a signal generator with an accurate level and
fixed attenuators that bring it down to the S-meter's range. Do not use the generator at
the bottom of its range: at low levels, signal leaks out of its case and cables. For
example, with an original tinySA in low output mode (−76 to −6 dBm), use 40 dB of
attenuators and set it to −33 dBm for S9. Disconnect the antenna. To check for leakage, set
a low level and disconnect the coax at the attenuator: the reading must drop to the noise.

### Wide spectrum

The receiver takes in 160 kHz at a time. The two **wide** zooms show 480 kHz and
960 kHz. Hold the right half of the spectrum for 0.8 s to make the view one step
wider: from 160 kHz, once for "wide 480 kHz, muted" and again for "wide 960 kHz,
muted". Hold the left half to go back one step, or put two fingers on the spectrum,
one on each half, to go straight back to 160 kHz.

![Wide spectrum, 480 kHz](images/wide480.png)

![Wide spectrum, 960 kHz](images/wide960.png)

- **How it works:** the radio retunes to four (480 kHz) or eight (960 kHz) points around
  the tuned frequency, one after the other, and joins the pieces. Each piece is 120 kHz
  wide. The view refreshes about 9 times a second at 480 kHz and about 7 times at
  960 kHz.
- **The audio is muted** while a wide view is shown, because the receiver is away from
  your frequency for most of each sweep.
- **Decoders pause** in the wide views, and the info line shows, for example,
  "FT8 paused". The decoder starts again when you go back to 1×, 2× or 4×.
- **The S-meter and SNR** keep their last values in the wide views.
- **Tap to tune** works as at the other zooms. The radio retunes, and the view moves with
  it.
- **The RF gain control** also sees the outer pieces. A strong signal up to 240 kHz away
  (480 kHz away at 960 kHz) can turn the gain down, for example a broadcast band at the
  edge of the view.
- **Resolution:** at 960 kHz each column of the display is 2.5 kHz wide, so signals
  close together merge. Use 480 kHz to separate them.

The tuner settles in under 1 ms after a retune, so each piece is clean. Only the middle
±60 kHz of each 160 kHz piece is used: near the edges, signals from outside fold back in.

### Narrow spectrum

The three **narrow** zooms show 20 kHz, 10 kHz and 5 kHz around the tuned frequency. Hold
the left half of the spectrum for 0.8 s at 40 kHz to go to 20 kHz, and again for 10 kHz
and 5 kHz. Hold the right half to go back one step, or put two fingers on the spectrum to
go straight back to 160 kHz.

![Narrow spectrum, 5 kHz: the WWVH carrier on 15 MHz and its tones](images/narrow5k.png)

- **More detail:** each column of the display is 53 Hz (20 kHz), 26 Hz (10 kHz) or 13 Hz
  (5 kHz) wide, against 105 Hz at 40 kHz. You can see a CW signal's keying, the shape of an
  SSB voice, and two carriers a few hertz apart.
- **How it works:** the radio takes the signal 10 kHz either side of the tuned frequency,
  at a lower sample rate, and makes the spectrum from that. The views do not show anything
  beyond ±10 kHz.
- **Decoders and audio keep running**, as at the other zooms.
- **The waterfall is slower:** about 15 rows a second at 20 and 10 kHz, and 8 at 5 kHz.
  Finer detail needs a longer piece of the signal.
- **Levels:** a carrier reads the same dBm as at the other zooms. The noise floor reads
  7 dB (20 and 10 kHz) or 10 dB (5 kHz) lower, because each column holds less noise. The
  scale moves down by as much, so the floor stays in the same place on the screen.
- **Tap to tune** works as at the other zooms. It looks for a signal within about 630 Hz
  of your finger, then tunes to the exact peak or voice edge.
- **Frequency accuracy:** the views show where the radio thinks a signal is. If a station
  you know is exact (for example WWV on 15 MHz) sits off the marker, the radio's reference
  is off; correct it with MENU > Radio > Freq correction (see
  [Frequency correction](#frequency-correction)).

## Knobs and touch

| Control | Action |
|---|---|
| Tuning knob | Tune by the step; fast turns tune ×10. On a screen, see the right rail: for example the row in MENU, or the page in BAND. |
| Volume knob | Volume. On a screen, see the right rail: for example the value of the selected row in MENU. |
| Tuning-knob button, short / long | Next tuning step / AM → USB → LSB. |
| Volume-knob button, short / long | Output speaker → headphones → both / save the settings now. |
| Both knob buttons held | Reset all settings to defaults (stock manual §6.1). |
| Any knob button on a screen | Back to the main screen. |
| Tap the spectrum or waterfall | Tune onto the signal under your finger: AM and SAM to the carrier (nearest kHz), NFM to its centre, CW so the tone is at the filter's pitch, USB and LSB to the edge of the voice (nearest 50 Hz). With no signal there: the nearest kHz to your finger. WFM tunes where you tap. |
| Hold the left half of the spectrum or waterfall 0.8 s | One width narrower: 960 → 480 → 160 → 80 → 40 → 20 → 10 → 5 kHz. At 5 kHz it stays. See [Narrow spectrum](#narrow-spectrum). |
| Hold the right half of the spectrum or waterfall 0.8 s | One width wider: 5 → 10 → 20 → 40 → 80 → 160 → 480 → 960 kHz. At 960 kHz it stays. See [Wide spectrum](#wide-spectrum). |
| Two fingers on the spectrum or waterfall, one on each half | 160 kHz |
| Tap the decoder lines | Enlarge the decoder text (12 lines); tap again for the normal layout. |
| Hold the decoder lines 0.8 s | Clear them. |
| Hold DSP 0.8 s | Noise reduction on / off. |
| Hold MENU 0.8 s | Inverted colours on / off. Kept when the radio is off. The PC screen mirror still shows normal colours. |
| Tap the battery | Its voltage for 2 s. |
| Tap the NR box (right rail, bottom) | NR OFF → NR (spectral) → NR N (neural) → NR OFF. |
| Power button, short / hold 1.5 s | Display off and on / save the settings and power off. With the display off the radio keeps receiving and the knobs still tune and set the volume. The display and the touch panel are switched off completely, so they add no noise to the receiver; a touch does not wake the display, a short press does. Before it goes off, the speaker sends AR (·−·−·, "end of message") in Morse at 20 wpm. It plays at your volume, but never quieter than volume 40, so you hear it at volume 0 too. |
| Volume-knob button held at power-on | USB DFU bootloader, for installing firmware (as stock). |

Settings are saved to the FRAM 4 s after the last change, and at power-off. An orange
dot under the output means unsaved changes; it flashes green when they are saved.

## BAND

![BAND, amateur bands](images/band.png)

Three tabs: **AMATEUR**, **BROADCAST** and **MEMORIES**. The tuning knob moves through
the tabs and then the memory pages.

- A tap on a band tunes to it and returns to the main screen. With a decoder on, an
  amateur band button goes to that decoder's usual frequency in the band.
- **MEMORIES:** 64 memories on 4 pages of 16. **Tap** a cell to recall it and return to
  the main screen. **Hold** it to store the current frequency and mode. Pages 3 and 4
  come set with the NAVTEX and radiofax frequencies (see [[Decoders]]). The console
  command `mem` also sets memories.

![BAND, memories](images/band_mem.png)

## MODE

![MODE](images/mode.png)

The demodulator (USB, LSB, AM, SAM, CW, NFM, WFM) and the tuning step. A tap on a mode
chooses it and returns to the main screen. In AM, tap AM again to switch between AM and
AM BC (broadcast filter).

In SAM (synchronous AM: the radio locks to the station's carrier), tap SAM again to step
SAM → SAM-U → SAM-L → SAM. SAM-U keeps only the upper sideband, SAM-L only the lower;
both keep the carrier lock. When a station next door splatters into one side, or the two
sidebands fade at different times, choose the clean side. The radio keeps the choice. The
filter edges are SAM's, used as one sideband (the low edge at least 100 Hz).

The tuning steps are 10 Hz, 100 Hz, 1k, 5k, 9k, 10k, 12.5k, 25k and 100k. A tap on a
step chooses it. A short press of the tuning-knob button also moves to the next step.
Some steps are useful for particular bands:

- **9k:** medium-wave broadcast channels in Europe, Africa, Asia and Australia.
- **12.5k and 25k:** VHF and UHF channels.

Tuning snaps to a multiple of the step. The underlined digit of the frequency is the
largest one that the step changes: the 1 kHz digit for 5k and 9k, the 10 kHz digit for
12.5k and 25k.

## FILTER

![FILTER](images/filter.png)

The current mode's audio passband, drawn on a frequency axis: the low edge in teal,
the high edge in amber. The tuning knob moves the low edge and the volume knob the
high edge, 50 Hz a step (500 Hz in WFM). A tap on the axis moves the nearer edge
there. The presets under it set a common width for the mode.

## DSP

![DSP](images/dsp.png)

Categories on the left, their settings on the right:

- **AGC:** AGC mode (off, fast, medium, slow, long), AGC limit, AGC max gain, and
  **Manual gain**: the audio gain when AGC is off, −60 to +60 dB (default +20 dB).
- **Noise:** noise reduction, its type (Spectral or Neural) and its level, noise
  blanker, its threshold and its configuration (1–6):
  - 1 and 2 silence the samples hit by a pulse: 1 for short, sharp clicks; 2 for
    pulses that ring longer.
  - 3 and 4 fill the gap with a straight line, 5 and 6 ("cubic") with a curve. 3 and 5
    are for short pulses, 4 and 6 for ringing ones.
  - The filling settings (3 to 6) leave the smallest dent in a strong signal. The
    curve (5, 6) follows SSB speech a few kHz from the dial best; the line (3, 4) is
    best for a carrier on the dial.

![DSP, Noise with cubic fill](images/dsp-noise-cubic.png)
- **Squelch:** squelch, its threshold, adaptive squelch.
- **Tone:** manual notch and its frequency, EQ presets, WFM stereo, and the auto notch.
  **Auto notch** (Off, Light, Strong) finds steady tones, such as heterodynes and
  carriers, and removes them before the noise reduction. Speech and noise go through:
  Light takes away a whistle with no change to a voice; Strong removes it faster and
  more deeply, and can soften long held vowels a little. It is off in CW (where the
  tone is the signal) and on WFM.

![DSP, Tone](images/dsp-tone.png)

Tap a category, then a row. A tap on a switch or a choice changes it. A tap on a
number selects it for the volume knob. The tuning knob moves the selection.

### Neural noise reduction

![Noise reduction set to Neural](images/dsp-noise-neural.png)

Set **NR type** to **Neural** to use a neural network for noise reduction. The box at
the bottom of the right rail then shows **NR N**. A tap on that box also steps
NR OFF → NR → NR N. The radio picks the network from the filter width:

- **More than 1 kHz:** Cooee NR, the radio's own voice network. It was trained on
  speech received through simulated SSB and AM channels, mixed with real HF noise:
  69 hours recorded on the Malahit and on KiwiSDR receivers around the world, at all
  times of day. It removes noise between words almost completely and keeps the voice
  clear, in SSB and in AM.
- **1 kHz or less:** Cooee NR for CW, the same kind of network with its bands
  made for CW tones. It was trained on simulated Morse (10 to 45 WPM, hand-sent and
  machine-sent, with fading, drift and chirp) over the same real HF noise.

**NR level** sets how deep the noise reduction can go. The rest is the original audio.

| NR level | The most it takes off |
|---|---|
| 1 | 3 dB |
| 5 (default) | 16.5 dB |
| 9 | 30 dB |
| 10 | No limit: the network alone |

Use a low level if the voice sounds processed. Use 9 or 10 for the quietest background.

![Neural NR at level 10 on a 40 m LSB signal](images/nr-neural-7138.png)

The graph shows 30 seconds of a weak 40 m LSB signal received on the Malahit (7.138 MHz,
S6, mostly noise), with NR off and with neural NR at level 10. Both use the radio's own
receive chain and audio processing. Between words, the noise drops by 28 dB. During speech,
the level drops by only 3.6 dB, and below 1 kHz the voice is almost unchanged. On a signal
this weak, level 10 also takes 5–12 dB off the voice between 1 and 2.5 kHz (the dark
blocks in the lower waterfall): if the voice sounds thin, use a lower level. On strong
signals, the voice comes through unchanged. (This graph was made with the previous version
of the network. On SSB the current version gives almost the same result.)

![Neural NR at level 10 on 80 m CW](images/nr-neural-cw-3698.png)

The second graph shows CW on 80 m (3.698.3 MHz, 400–900 Hz filter): 30 seconds with NR
off, then the next 30 seconds with neural NR at level 10, recorded from the radio's USB
audio. While the key is down, the noise beside the tone drops by 12 dB and the tone stays
at the same level. Between elements, the noise drops by 61 dB, so the gaps are silent. At
lower levels, some of the noise stays in the gaps.

On 112 CW recordings from KiwiSDR receivers, with real noise added at known levels, the
CW network at level 5 makes the radio's CW decoder more accurate at every signal level. At
0 dB SNR (in 500 Hz), 60 % of characters are wrong instead of 93 %; at +8 dB, 27 % instead
of 35 %.

**In AM,** the current network removes about as much noise as in SSB. The previous version
removed almost no noise in AM. On simulated signals through the radio's own receive chain,
it improves the speech-to-noise ratio (SI-SDR) by about 6.7 dB in AM and 7.2 dB in SSB.

Neural NR removes all audio above 4.2 kHz and makes WFM stereo mono. Use it for voice in
SSB, AM, CW and NFM. The network was trained on speech only, so it can damage music: for
music on AM, and for FM broadcasts, use Spectral.

Neural NR and the FT8 or FT4 decoder cannot run at the same time: together they need
more memory than the radio has. If you select NR N while FT8 or FT4 is decoding, or start
FT8 or FT4 with NR N on, NR goes off and the decode panel shows
"NR N: no room next to this decoder (NR off)". FT8 does not need noise reduction.

Neural NR delays the audio:

- **Voice:** 45 ms. The voice network adds about 27 % DSP load (MENU > System > HW
  status).
- **CW:** 45 ms. The CW network also adds about 27 % DSP load.

## DECODE

![DECODE](images/decoders.png)

One button per decoder. A tap chooses it and returns to the main screen. **SONDE >**
opens the radiosonde types and HORUS. See [[Decoders]].

## MENU

![MENU, Radio](images/menu.png)

Works as DSP does. A category with more settings than fit on the screen (Spectrum) has
two pages: tap **More** at the bottom for the rest, **Back** at the top to return. The
tuning knob also moves through every setting, turning the page as it goes.

- **Radio:** antenna (50 Ohm or Hi-Z), preamp, attenuator, RF gain, LNA gain
  reduction, mixer gain reduction, frequency correction (ppm; see
  [Frequency correction](#frequency-correction)).
- **Display:** brightness minimum and maximum, dim and sleep times, LCD sleep, font,
  inverted colours. Brightness 100 is the quietest for the receiver: the backlight is then
  on steadily, with no dimming pulses at all.
- **Spectrum:** averaging, range, colours, panorama share, waterfall delay, gain and
  gamma, DC reject, Stations and Station knob (see below). Waterfall gamma (0.5–2.0, 1.0
  by default) shapes the waterfall's colours: below 1.0 weak signals stand out more,
  above 1.0 the noise goes darker.
- **Decoders:** Min SNR (hides weaker FT8, FT4 and WSPR decodes), RTTY baud, shift
  and reverse (see [Decoders: RTTY](Decoders#rtty)), ISM channel (see
  [Decoders: ISM](Decoders#ism)), My locator.
- **System:** Set clock, knob 1 and knob 2 reverse, battery type, audio output
  (Headphones, Speaker or Both; the volume-knob button also steps it), USB audio (see
  [[USB connections|USB-connections]]), haptic feedback, HW status.
- **Credits:** who made what. The tuning knob scrolls it.

Notes on some settings:

- **RF gain:** the tuner's IF gain, 0 to 59 dB. One step past 59 is **AGC**: the radio
  sets the gain itself. On a quiet band it rises 3 dB a second up to 59; when a strong
  signal anywhere in the receiver's 160 kHz window would overload it, the gain drops at
  once. After bursts (data, pagers) it waits before rising again, so the next burst does
  not overload it. The S-meter and the scope allow for the gain, so their readings do
  not jump. HW status shows the gain in use (Tuner line).
- **LNA gain red.:** Off, On or **Auto**. Auto turns the tuner's LNA gain reduction on
  between 1.8 and 4.5 MHz (160 and 80 m) only. Without the optional HF board's band
  filters, strong medium-wave broadcast stations reach the tuner and, at night, mix
  into false AM "stations" on 80 m. The gain reduction removes them. At night on 80 m
  the band's own noise is usually far stronger than the radio's, so little sensitivity
  is lost. A medium-wave reject filter in the antenna lead is the alternative that
  keeps full gain.
- **Attenuator, antenna:** these need the optional HF board ("SDR Front End", antenna
  socket on the board). The firmware powers the board and drives its relay like stock:
  Hi-Z applies only at or below 50 MHz; above that the relay is always on 50 Ohm.
  Reception with the board is confirmed by a tester; the attenuator, preselector and
  Hi-Z path are not checked yet.
- **Font:** **Default** (DejaVu Sans Mono) or **Cooee** (Cooee Mono Regular and Bold,
  and Cooee Display Black on the splash screen). Each Cooee character fills the same
  space as the Default one, so every screen keeps its layout.
- **Panorama share:** how much of the height the spectrum takes, from 10 % to 90 %. The
  waterfall takes the rest. The default is 50 %. It works with or without a decoder.
  At a low share with no decoder, the waterfall is tall, and it fills from the top in
  a few seconds.
- **Colours:** the waterfall palette: Inferno, Turbo, Rainbow, Magma or Okabe-Ito (for
  colour-blind users).
- **DC reject** (on by default) removes the spike at the centre of the scope at 1×
  zoom. The spike is the tuner's own low-frequency noise around its LO, which sits
  12 kHz below the tuned frequency (at 2× and 4× it is 12 kHz left of centre). The
  scope learns its shape over a couple of seconds and flattens it; a real signal there
  still shows. Only the scope and waterfall change: what you hear is unaffected.
- **Haptic:** feedback for each tap: Off, Audio (a click), Flash (the screen inverts
  for about 60 ms) or Both.
- **Battery:** the setting is stored but has no effect yet.
- **Touch:** touch filter and touch calibration (see [Touch calibration](#touch-calibration)).
  The **touch filter** ignores a touch shorter than 40 ms (Low, the default), 60 ms
  (Mid) or 80 ms (High). A worn or noisy panel can report a short touch that nobody
  made, which taps a control or wakes a dark screen. Off takes a touch as soon as the
  panel reports it. Use Mid or High if the radio still reacts to touches you did not
  make.

![MENU, Touch](images/menu-touch.png)

### Frequency correction

MENU > Radio > Freq correction corrects the error of the radio's reference oscillator,
in ppm (parts per million). It moves the tuner itself, so every frequency is
corrected: the dial, the spectrum, the decoders and CAT. The error grows with frequency:
1 ppm is 1 Hz at 1 MHz, 15 Hz at 15 MHz, and 500 Hz at 500 MHz. Tap the row, then turn the
volume knob: each click is 0.01 ppm. The range is ±200 ppm. On medium wave and low HF
a small change moves a signal by only a hertz or two, which is hard to see.

To calibrate:
1. Tune to a carrier whose frequency is exact: the time signals WWV, WWVH or BPM on 5,
   10 or 15 MHz, or a signal generator. A higher frequency gives a more accurate result.
   Set the correction to 0.00 ppm first.
2. Measure how far off the carrier reads, in Hz. Positive means the radio reads high.
   The 5 kHz spectrum view shows it to about 10 Hz. For better: in USB, tune exactly
   1 kHz below the carrier and measure the tone with a tuner app on a phone; its
   difference from 1000 Hz is the error.
3. Set the correction to that error divided by the frequency in MHz, in ppm. Example: a
   carrier at 15 MHz reads 132 Hz high: 132 ÷ 15 = 8.80 ppm.
4. Check the carrier again. It should now sit on the marker.

The value is stored as Hz of error at 100 MHz (8.80 ppm = 880). Builds before 2026-12-26
showed that number in Hz.

### Station names

MENU > Spectrum > **Stations** shows the names of shortwave broadcast stations over
the spectrum. The names come from the EiBi schedule (www.eibispace.de), built into the
firmware. Each name has a small tick at its frequency.

- **Heard** (default): only the stations that are scheduled now *and* have a signal at
  their frequency. These names are amber.
- **All**: also the stations scheduled now with no signal at their frequency, in grey.
- **Off**: no names.

![Station names on the 19 m broadcast band](images/stations-19m.png)

19 m (15.28 to 15.44 MHz) at 04:53 UTC with Stations: Heard. Each name sits over a
signal, with its tick at the frequency. The radio is tuned to 15.360 MHz, so the strip
above the spectrum shows that station's name: Sound of Hope.

A name goes amber when the signal is 8 dB above the noise beside it. It stays amber
until the signal is under 5 dB for 3 s, so names do not flicker. Names keep their place
while the signal levels change.

A name is a hint, not an identification: amber means *something* is on that frequency
where the schedule has that station. It can be another station, or a schedule change.

The name of the station you are tuned to shows in the strip above the spectrum.

MENU > Spectrum > **Station knob**: each click of the tuning knob goes to the next
station, up or down. With Heard, it goes to the next heard station on the screen first,
then to the next one on the schedule. The knob's label on the right reads JUMP.

Names show only below 30 MHz, not in WFM, and only when the clock is set (the schedule
is in UTC). The list is for one season (B26, to 28 March 2027). After that, the strip
shows "(old list)".

### Touch calibration

![Touch calibration](images/touch-cal.png)

MENU > Touch > Touch calibration corrects a touch panel that does not line up with
the screen: for example, the tiles on the left respond only at their left edge, or a
button only at its top edge. Most panels do not need it.

1. Tap the centre of the bright cross with the pad of a fingertip, as you would press a
   button. Do this for each of the four crosses.
2. The radio calculates a scale and a shift for each axis. If one cross is far from the
   line of the others (a cross missed), an orange line asks for the four crosses again.
3. The check screen shows the correction (for example `x 1.012 -9  y 0.987 +14`). Tap
   anywhere: an orange cross shows where the radio places the touch. It must be under
   your fingertip.

![Touch check](images/touch-check.png)

**Done** saves the correction. **Retry** goes back to the crosses. **Reset** removes
the correction (1.000 +0 on both axes). Turn or press a knob to cancel: the earlier
correction stays.

### Set clock

![Set clock](images/clock.png)

MENU > System > Set clock sets the UTC time by hand. Tap the arrows above and below
the hours, minutes and seconds, or tap a field and turn the volume knob (the tuning
knob moves between fields). **Set** sets the clock; **Back** leaves it unchanged. The
real-time clock keeps the time across power-off.

FT8, FT4 and WSPR need the time within about 1 s. After you set it, FT8 decodes keep
it correct, even on a quiet band with only one or two decodes a slot. (A slot with one
decode corrects the clock only when it is more than 0.3 s out: one station's timing
also carries the error of that station's clock.)

**Clock from an FM station.** Some FM stations send the date and the time in RDS
(in Melbourne, Triple M on 105.1 MHz does; triple j, Nova and ABC Classic do not).
Tune one on WFM:
- If the clock was never set, the radio sets the date and the time from it, to about
  0.1 s, and shows "Clock set from the FM station's RDS time".
- If the clock has the time but not the date (Set clock sets only the time of day;
  `make settime` sets both), the radio takes the date from the station and keeps its own time
  of day. It shows "Date set from the FM station's RDS time".
- Otherwise the radio keeps its own time, which FT8 or the PC set more accurately. The real-time
clock can drift over weeks. If FT8 signals show on the waterfall but nothing decodes,
set the clock again.

**Clock from WWV.** The WWV decoder sets the clock from the WWV and WWVH time signals
(see [Decoders: WWV](Decoders#wwv-time-signals)).

**The clock learns its own drift.** While the radio is on, it compares the real-time
clock with its main oscillator (the TCXO) for 2 hours. If the clock is more than 0.7 ppm
fast or slow, the radio trims it. The trim stays in the settings, and the radio
measures again. A clock crystal can be 30 ppm out, which is 2.6 s a day. The console
command `status` shows the trim.

### My locator

![My locator](images/grid.png)

MENU > Decoders > My locator sets your home Maidenhead locator, six characters: two
letters A–R, two digits, and two letters a–x. Tap the arrows above and below each
character (they wrap), or tap a character and turn the volume knob. The centre of the
locator square shows below. **Set** saves it; **Back** leaves it unchanged.

The spot map, and the balloon, APRS, AIS and Meshtastic decoders, use it to show the
distance and bearing to each station. The console command `qth` does the same.

### HW status

![HW status](images/hw_status.png)

The radio's main hardware on the left, and how it is being used on the right, updated
every second:

| Left | Right |
|---|---|
| Firmware version, processor and its revision, CPU clock | DSP load: the share of the CPU the receiver's signal processing takes |
| Flash and SRAM size | Heap and stack in use (decoders take heap only while selected) |
| Tuner (MSI001) and audio codec (NAU88C22) | Firmware size, against the 1 MB the USB update can write |
| Display and touch controller | I/Q sample rate and blocks per second (78 when all is well) |
| Reference oscillator: the 22 MHz TCXO, or the internal fallback if it failed | Audio underruns, battery, USB audio state, time since power-on |

Tap anywhere on it to go back to MENU.

## Keypad

![Keypad](images/keypad.png)

Tap the frequency to open it. Type the frequency with the digits and `.`, then press
**MHz** or **kHz**. **CLR** clears, **<** deletes one digit, **X** closes the keypad.
The keypad tunes exactly to what you type.

## Power, battery and reliability

- The battery percentage shows at the top right; tap it to see the voltage.
- **If the radio crashes or hangs**, it restarts by itself (a watchdog acts after about
  8 s). The next start has the decoder off, and the console's `status` command shows
  why it restarted. Please report that line.
- If the crystal oscillator fails to start, the radio still starts (with no
  reception), so the screen, console and firmware update still work.

## Known limitations

- The S-meter reads about 2 dB low on 10 m (see [S-meter](#s-meter)). It was checked on
  80, 40, 20 and 10 m only.
- WFM stereo on headphones is not yet checked by ear (left and right could be swapped).
- Stock's USB audio output (PC to radio) and USB network functions are not provided.
