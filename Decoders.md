# Decoders

All decoders run on the radio itself. Decoded text appears in the three lines at the
bottom of the main screen and in the USB console log.

*Screenshots marked "radio" are captured from the radio over USB. The others are
rendered by the firmware's own screen code in the PC test, with test data.*

## Choosing a decoder

Open **MODE** and tap the **Decoder** tile. The SELECT DECODER screen has one button
per decoder, and **None**. Tap one: it becomes the decoder and you return to MODE. With
the Decoder tile selected, the volume knob also steps through them.

![SELECT DECODER](images/decoders.png)

- **SONDE** opens a second screen to choose the balloon type (below).
- **CW and RTTY each have a neural variant.** Tap CW while CW is already the decoder
  to switch between CW and CW-DEEP; the same for RTTY and RTTY-DEEP. The button and the
  Decoder tile show which one is on.

![CW-DEEP chosen](images/decoders_cwdeep.png)

**Choosing a decoder tunes the radio** to its usual frequency and mode (not at
power-on):

- FT8, FT4, WSPR, CW, RTTY and SSTV: their usual frequency in the band you are on,
  else in the nearest amateur band, else on 20 m.
- APRS 145.175 MHz, AIS 162.000 MHz, Meshtastic 919.875 MHz, HORUS 434.1985 MHz USB,
  POCSAG 148.3375 MHz, SONDE 401.5 MHz (it stays put if you are already in
  400–406 MHz).
- NAVTEX and WEFAX: the nearest frequency in their list.

The console logs `decoder preset: <Hz> <mode>, <band>`. The list is in
`app/band_plan.c`. Typed frequencies and tuning are never moved.

**Your location:** the balloon, APRS, AIS and Meshtastic decoders show the distance and
bearing to each station. Set your locator with **HARD > Set Grid** or the console
command `qth`.

## Summary

| Decoder | Receives | Status |
|---|---|---|
| FT8 / FT4 | Weak-signal digital modes | On air |
| WSPR | WSPR-2 beacons | On air |
| CW | Morse code | Host-tested |
| CW-DEEP | Morse code, neural model | Host-tested |
| RTTY | Baudot radioteletype | Host-tested |
| RTTY-DEEP | Amateur RTTY, neural model | Host-tested |
| SONDE | Weather-balloon radiosondes: RS41, iMet-4, SRS-C50 | Host-tested; iMet-4 and C50 also on recordings |
| HORUS | Amateur high-altitude balloons | Host-tested |
| APRS | Packet positions and messages, 145.175 MHz | On air |
| AIS | Ship positions and names | On air |
| POCSAG | Pagers | On air |
| SSTV | Slow-scan TV pictures | On air |
| MESH | Meshtastic LoRa | On air |
| NAVTEX | Marine safety messages | Host-tested |
| WEFAX | HF weather fax | On air |
| M17 | M17 digital voice/data headers and text | Host-tested |

---

## FT8 and FT4

Choose FT8 or FT4; the radio tunes the band's FT8 or FT4 frequency in USB. Each line
shows the time, SNR, time offset, audio frequency and the message, for example
`123015 -12 +0.2 1234 ~ CQ K1ABC FN42`.

- **Set the clock first:** HARD > Set Clock, or `make settime` from the repository.
  After that, FT8 decodes keep the clock right (it turns green).
- Set your call sign with the console command `mycall`: the decoder then also tries
  harder for messages that contain your call.
- **Min SNR** in MODE hides weaker decodes.
- The scope and the spot map: see [Audio scope and spot map](#audio-scope-and-spot-map).

## WSPR

Set the dial 1.5 kHz below the WSPR window (for example 14.0956 MHz USB on 20 m;
choosing WSPR does this). Decodes appear after each even minute, about 114 s into the
2-minute slot.

- The scope and the spot map: see [Audio scope and spot map](#audio-scope-and-spot-map).

## Audio scope and spot map

FT8, FT4 and WSPR share two views in the place of the spectrum and waterfall.
Choosing one of them starts on the audio scope.

**Audio scope.** The spectrum and waterfall show the audio from 0 to 3 kHz, as the
WSJT-X wide graph does: 0 Hz at the left, a label every 500 Hz, 6.25 Hz (one FT8 tone
spacing) per pixel. The receive filter is shaded. The picture is relative: the noise
sits near the bottom of the scale whatever the AGC does, and VISUAL > FFT scale, WTF
gain, WTF delay and FFT color apply. A tap does not tune in this view. The decoder
lines show under the waterfall.

**Spot map.** Hold the scope or waterfall for 0.8 s: a world map takes the place of
the scope, the waterfall and the decoder lines (the decodes still go to the USB
console). Hold the map for 0.8 s to go back to the scope.

![Spot map, world view](images/wspr_map.png)

- The map is centred on the Pacific, from 60° S to 80° N. Grid lines and labels
  show the 2-character Maidenhead fields (20° × 10°).
- The red square is your locator: set it in HARD > Set Grid (or the console command
  `qth`). Without it, the map has no paths.
- Each station heard with a locator in the last hour is a cyan dot at its locator,
  with an orange great-circle line to you. One dot per call sign, at most 64.
  - WSPR: every decode with a locator (types 1 and 3).
  - FT8 and FT4: the sender of a message that ends in a locator (`CQ K1ABC FN42`,
    `K1ABC W9XYZ EN52`). `RR73` is a sign-off, not a square. Other messages keep a
    station already on the map fresh.
- **Tap a field** to zoom into it: its 100 4-character squares, the stations in it
  with their call signs, your own (MYCALL, or "home") if you are there, and the
  paths that cross it. Tap again to go back to the world.
- Choosing another decoder clears the map and starts on the scope.

![Spot map zoomed into the field QF](images/wspr_zoom.png)

*Both rendered by the host test with made-up spots. Land: Natural Earth 1:110m
(public domain); coarse when zoomed.*

## CW and CW-DEEP

**CW** decodes Morse with automatic speed. In CW mode it listens at the centre of the
filter passband; in USB or LSB it finds the tone by itself (the strongest steady tone
between 300 and 1200 Hz, so a carrier in the passband can capture it).

**CW-DEEP** uses the neural model of [DeepCW](https://github.com/e04/web-deep-cw-decoder)
(MIT licence), run on the radio. It finds the tone (200–1500 Hz), then prints a word at
a time, about 2 s behind the signal. The Decoder label shows `CW-DEEP *` while it
tracks a tone. On the PC it copies without errors down to −8 dB SNR in 2500 Hz, and
with about 1 % errors at −12 dB.

## RTTY and RTTY-DEEP

![RTTY settings on Auto](images/mode_rtty_auto.png)

**RTTY** decodes Baudot RTTY. Three tiles in MODE set it up; a tap steps each one:

- **RTTY baud:** 45.45, 50, 75 or **Auto**.
- **RTTY shift:** 85, 170, 425, 450, 850 Hz or **Auto**.
- **RTTY reverse:** Disable, Enable or **Auto**.

**With Auto** (the default for a new install), the decoder finds the signal by itself:

- the mark and space tones, anywhere in the SSB passband, so you do not need to tune
  exactly;
- the shift, then the baud rate (34–100 Bd);
- the polarity (normal or reversed) and the number of stop bits.

The main screen shows `RTTY search`, then what it found, for example
`RTTY 45/170 rev`:

![RTTY found 45 Bd, 170 Hz, reversed](images/main_rtty_info.png)

It needs about 4–8 s of signal to lock. If a different station appears, it locks onto
it after a few seconds. On the PC it locks on 45.45 to 100 Bd and 85 to 850 Hz shifts,
down to 3 dB SNR in 300 Hz, and noise or a strong carrier does not fool it. At 100 Bd,
a 170 Hz shift can show as 200 Hz; it still decodes correctly.

**With fixed values**, the tones must be at 2125 and 2295 Hz (centre 2210 Hz, as LSB
reception of amateur RTTY gives); on USB the polarity is inverted automatically.

**RTTY-DEEP** uses our own small neural model, trained on simulated noise, fading and
interference. It knows only amateur RTTY, 45.45 Bd with 170 Hz shift, and prints a few
characters at a time, 2–6 s behind. With Auto, it runs when the signal turns out to be
45.45 Bd / 170 Hz, on the tones and polarity found; for anything else, classic RTTY
copies it. On the PC it reaches 10 % errors at −10.5 dB SNR (2500 Hz), against −7 dB
for classic RTTY, and does much better in fading. It has not yet copied a real RTTY
signal.

## SONDE: weather-balloon radiosondes

Tap **SONDE** on the decoder screen to choose the type:

![SELECT RADIOSONDE (radio)](images/radio-sondes.png)

*SELECT RADIOSONDE on the radio.*

| Type | Signal | Shows |
|---|---|---|
| RS41 (Vaisala) | GFSK 4800 Bd, 400–406 MHz | Serial, position, altitude, climb rate, burst-kill state |
| iMet-4 (InterMet) | AFSK 1200 Bd, 400–406 MHz | Position, altitude, climb, temperature, humidity, pressure |
| C50 (Meteolabor SRS-C50) | AFSK 2400 Bd | Serial, position, altitude, climb, temperature, humidity |
| HORUS | Amateur balloons (below) | |

- Tune the sonde's frequency (sondehub.org lists launch sites and frequencies). NFM
  lets you listen; the decoder works whatever the mode.
- It follows ±8 kHz of drift.
- The screen also shows the distance, bearing and elevation from your locator.
- The iMet-4 does not send a serial number. Until its GPS has satellites, the screen
  shows "no GPS fix yet".

**QR code of the position.** When the decoder has a position, a QR code of it replaces
the spectrum and waterfall, with the decoder's lines beside it. Scan it with a phone:
the map app opens at the balloon. It is redrawn for each new position. Choose another
decoder to get the spectrum back.

![Radiosonde position as a QR code](images/sonde_qr.png)

The QR code holds `geo:latitude,longitude`. The iPhone camera may show only the text.

## HORUS: amateur balloons

On the SONDE screen. Decodes Horus Binary v1 and v2 (4FSK) and UKHAS RTTY
(`$$CALL,...*CRC`), detected automatically. Use USB with the dial about 1.5 kHz below
the payload frequency (for example 434.1985 MHz for 434.200 MHz). It shows the same QR
code as SONDE.

## APRS

Choosing APRS tunes 145.175 MHz NFM (the Australian APRS frequency). Each line shows
the call sign, the distance and bearing, and the text. Positions (plain, compressed and
Mic-E), objects, messages and status reports are decoded. The log has the full
`SRC>DEST,PATH:info` line.

## AIS

Choosing AIS tunes 162.000 MHz and decodes both channels (161.975 and 162.025 MHz) at
once. Each line shows the channel, MMSI, ship name, distance and bearing, speed and
course. The log has the `!AIVDM` sentences, which you can paste into OpenCPN. The A and
B channel labels are not yet verified.

## POCSAG

Tune the pager frequency (NFM to listen). 512, 1200 and 2400 Bd are found
automatically. Numeric, alphanumeric and tone-only messages are shown; long text wraps
over the decoder lines.

## SSTV

USB on HF (for example 14.230 MHz), NFM for the ISS (145.800 MHz). Modes: Robot 36 and
72, Martin, Scottie, and PD 50 to PD 290. The picture replaces the spectrum while it
comes in. Tap it to see it full size; tap again to return.

![SSTV picture being received](images/sstv.png)

## MESH: Meshtastic

Choosing MESH tunes 919.875 MHz, Meshtastic's LongFast channel in Australia (AU_915).
Receive only, with the default channel key: text, positions, node names and telemetry.
LongFast is 250 kHz wide and the radio sees about 145 kHz of it, so it is about 2.5 dB
less sensitive than a full Meshtastic receiver.

## NAVTEX

Marine safety messages (SITOR-B, 100 Bd). Use USB with the dial **1 kHz below** the
published frequency. BAND page 4 has the frequencies set this way: NAVTEX 490, 518 and
4209.5 kHz, and the HF maritime safety broadcasts 4210, 6314, 8416.5, 12579, 16806.5,
19680.5 and 22376 kHz.

Text appears as it is decoded; `*` marks a character lost in both copies. The decoder
finds the polarity and bit order by itself and follows ±150 Hz. Australia has no
NAVTEX station, so 518 kHz needs DX conditions; the HF frequencies carry more.

## WEFAX: weather fax

HF radiofax at 120 lines per minute. Use USB with the dial **1.9 kHz below** the
published frequency. BAND page 5 has the Bureau of Meteorology stations set this way:
VMC Charleville 2628, 5100, 11030, 13920 and 20469 kHz, and VMW Wiluna 5755, 7535,
10555, 15615 and 18060 kHz. These come from NOAA's worldwide radiofax schedule
(Australian entries dated 2020); check them against the Bureau's current schedule.

The start tone begins a new chart and the phasing lines it up. The chart replaces the
spectrum and scrolls as it comes in; tap it for full size.

![WEFAX chart starting](images/wefax.png)

## M17

M17 digital voice and data (4FSK 4800 Bd), receive only, no voice yet. Tune the
channel in NFM. It shows the call signs, the type and CAN of each transmission (also
when you join it part-way), its META text and its length, and SMS packets. The Decoder
label shows `M17 *` while a transmission comes in.

## Console commands for decoders

| Command | Effect |
|---|---|
| `dec off\|cw\|rtty\|ft8\|ft4\|wspr\|sonde\|horus\|aprs\|ais\|pocsag\|sstv\|mesh\|navtex\|wefax\|m17` | Choose the decoder |
| `dec rs41\|imet\|c50` | SONDE with that type |
| `dec cwdeep\|rttydeep` | The neural variants |
| `mycall CALL` | Your call sign (FT8/FT4) |
| `qth LOCATOR` | Your locator (distance and bearing) |
| `mem N HZ MODE`, `mem N off` | Set or clear BAND memory N (1–50) |

See [[USB connections|USB-connections]] for the console.
