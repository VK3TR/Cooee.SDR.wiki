# Decoders

All decoders run on the radio itself. Decoded text appears in the three lines at the
bottom of the main screen and in the USB console log.

*Screenshots marked "radio" are captured from the radio over USB. The others are
rendered by the firmware's own screen code in the PC test, with test data.*

## Choosing a decoder

Tap **DECODE** on the left rail. The screen has one button per decoder, and **Off**.
Tap one: it becomes the decoder and you return to the main screen. On this screen the
volume knob also steps through them.

![DECODE](images/decoders.png)

- **SONDE >** opens a second screen to choose the balloon type (below).

**Choosing a decoder tunes the radio** to its usual frequency and mode (not at
power-on):

- FT8, FT4, WSPR, CW, RTTY and SSTV: their usual frequency in the band you are on,
  else in the nearest amateur band, else on 20 m.
- APRS 145.175 MHz, AIS 162.000 MHz, Meshtastic 919.875 MHz, HORUS 434.1985 MHz USB,
  POCSAG 148.3375 MHz, SONDE 401.5 MHz (it stays put if you are already in
  400–406 MHz).
- NAVTEX, WEFAX and WWV: the nearest frequency in their list.
- NCDXF: the beacon frequency in the amateur band you are on, else the nearest (CW).

The console logs `decoder preset: <Hz> <mode>, <band>`. The list is in
`app/band_plan.c`. Typed frequencies and tuning are never moved.

**Your location:** the balloon, APRS, AIS and Meshtastic decoders show the distance and
bearing to each station. Set your locator with **MENU > Decoders > My locator** or the
console command `qth`.

## Summary

| Decoder | Receives | Status |
|---|---|---|
| FT8 / FT4 | Weak-signal digital modes | On air |
| WSPR | WSPR-2 beacons | On air |
| CW | Morse code | Host-tested |
| RTTY | Baudot radioteletype | Host-tested |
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
| ISM | 433.92 MHz weather sensors and remotes | Nexus on air; others host-tested |
| NCDXF | The NCDXF/IARU beacon network | Host-tested; schedule runs on air |
| WWV | WWV/WWVH time code: sets the clock | Host-tested; locks to the seconds on air |

---

## FT8 and FT4

Choose FT8 or FT4; the radio tunes the band's FT8 or FT4 frequency in USB. Each line
shows the time, SNR, time offset, audio frequency and the message, for example
`123015 -12 +0.2 1234 ~ CQ K1ABC FN42`.

- **Set the clock first:** MENU > System > Set clock, or `make settime` from the
  repository. After that, FT8 decodes keep the clock right.
- Set your call sign with the console command `mycall`: the decoder then also tries
  harder for messages that contain your call.
- **Min SNR** in MENU > Decoders hides weaker decodes.
- The scope and the spot map: see [Audio scope and spot map](#audio-scope-and-spot-map).

## WSPR

Set the dial 1.5 kHz below the WSPR window (for example 14.0956 MHz USB on 20 m;
choosing WSPR does this). Decodes appear after each even minute, about 114 s into the
2-minute slot.

- The scope and the spot map: see [Audio scope and spot map](#audio-scope-and-spot-map).

## Audio scope and spot map

FT8, FT4 and WSPR have three views: the audio scope, the world map and the azimuth
map. Choosing one of these decoders starts on the audio scope. The info line names the
other two views at its right (for example `MAP / AZIMUTH`): tap one to show it.

**Audio scope.** The spectrum and waterfall show the audio from 0 to 3 kHz, as the
WSJT-X wide graph does: 0 Hz at the left, a label every 500 Hz, 6.25 Hz (one FT8 tone
spacing) per pixel. The receive filter is shaded. The picture is relative: the noise
sits near the bottom of the scale whatever the AGC does, and the range, colours and
waterfall settings in MENU > Spectrum apply. A tap does not tune in this view. The decoder
lines show under the waterfall.

**World map.** Tap **MAP**, or hold the scope or waterfall for 0.8 s: a world map takes
the place of the scope, the waterfall and the decoder lines (the decodes still go to
the USB console). Tap **SCOPE**, or hold the map for 0.8 s, to go back to the scope.

![Spot map, world view](images/wspr_map.png)

- The map is centred on the Pacific, from 60° S to 80° N. To centre it on Europe, the
  Americas or Oceania, use MENU > Decoders > Map centre. Each country has one of
  seven colours (neighbours differ), with dark borders and coasts.
- The orange square is your locator: set it in MENU > Decoders > My locator (or the
  console command `qth`). Without it, the map has no paths.
- Each station heard with a locator in the last hour is a dot at its locator, with a
  white great-circle line to you. One dot per call sign; the newest 64 are drawn.
  - WSPR: every decode with a locator (types 1 and 3).
  - FT8 and FT4: the sender of a message that ends in a locator (`CQ K1ABC FN42`,
    `K1ABC W9XYZ EN52`). `RR73` is a sign-off, not a square. Other messages keep a
    station already on the map fresh.
- **Tap** to zoom into the 2-character Maidenhead field there (20° × 10°): the
  stations in it with their call signs, your own (MYCALL, or "home") if you are there,
  and the paths that cross it.
- **Drag** the zoomed map to move it; it follows your finger, round the world east and
  west and up to the poles. The strip at the bottom names the 4-character square at
  the centre and counts the stations in view. Tap to go back to the world.
- Choosing another decoder clears the map and starts on the scope.

![Spot map zoomed into the field QF](images/wspr_zoom.png)

**Azimuth map.** Tap **AZIMUTH**: a map centred on your locator, with north up. Each
station is at its true bearing from you, and its distance from the centre is its
distance from you (an azimuthal equidistant map). The rings are every 5000 km; the
edge of the disc is the far side of the Earth, 20,000 km away. The white beam lines from
the centre are straight (the selected station's is orange), so you can read the bearing to point an antenna.

![Azimuth map with a station selected](images/wspr_azimuth_sel.png)

- The title line shows the decoder and the frequency (tap it for the keypad), and
  **SCOPE / MAP** to change the view.
- **Tap a station** to select it. The panel at the right shows its call sign, locator,
  SNR, distance, bearing and when it was last heard. Tap away from the stations to
  clear the selection.
- Under it: the number of stations heard in the last hour, and your locator. Without
  a locator, the map asks you to set one.
- Hold the map for 0.8 s to go back to the scope.

*The map pictures are rendered by the host test with made-up spots. Countries:
Natural Earth 1:110m admin-0 (public domain); coarse when zoomed.*

## CW

**CW** decodes Morse with automatic speed. In CW mode it listens at the centre of the
filter passband; in USB or LSB it finds the tone by itself (the strongest steady tone
between 300 and 1200 Hz, so a carrier in the passband can capture it).

## RTTY

![RTTY settings on Auto](images/menu_decoders.png)

**RTTY** decodes Baudot RTTY. Three rows in MENU > Decoders set it up:

- **RTTY baud:** 45.45, 50, 75 or **Auto**.
- **RTTY shift:** 85, 170, 425, 450, 850 Hz or **Auto**.
- **RTTY reverse:** Off, On or **Auto**.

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

**Tuning guides:** tap **AUDIO** at the right of the info strip to see the audio
(0–3 kHz) in the scope. Dashed lines then mark the tones the decoder uses: the mark in
orange (**M** on the scale) and the space in blue (**S**). With fixed values they show
where the tones must be, so tune until the two peaks sit on the lines. With Auto they
appear when the decoder has locked and show the tones it found. Tap **RF** to go back.

![RTTY tuning guides on the audio scope](images/rtty_guides.png)

*A PC render of the screen, with a 170 Hz signal on the guides.*

## SONDE: weather-balloon radiosondes

Tap **SONDE >** on the decoder screen to choose the type:

![The radiosonde types](images/sondes.png)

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

On the SONDE > screen. Decodes Horus Binary v1 and v2 (4FSK) and UKHAS RTTY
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
published frequency. BAND memory page 3 has the frequencies set this way: NAVTEX 490, 518 and
4209.5 kHz, and the HF maritime safety broadcasts 4210, 6314, 8416.5, 12579, 16806.5,
19680.5 and 22376 kHz.

Text appears as it is decoded; `*` marks a character lost in both copies. The decoder
finds the polarity and bit order by itself and follows ±150 Hz. Australia has no
NAVTEX station, so 518 kHz needs DX conditions; the HF frequencies carry more.

## WEFAX: weather fax

HF radiofax at 120 lines per minute. Use USB with the dial **1.9 kHz below** the
published frequency. BAND memory page 4 has the Bureau of Meteorology stations set this way:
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

## ISM

Weather sensors and remotes on 433.92 MHz that use on-off keying (OOK), written by
DL8LDN. Choosing ISM tunes 433.920 MHz AM; use a VHF/UHF antenna. One line for each
transmission it decodes:

| Device | Example line |
|---|---|
| Nexus, FreeTec NC-7345, TFA 30.3209 | `Nexus-TH id 229 ch1 16.5 C 14 %` |
| Prologue, FreeTec NC-7104, ThermoPro TX-2 | `Prologue id 167 ch1 18.3 C 55 %` |
| Acurite 609TXC | `Acurite-609 id 75 21.5 C 47 %` |
| Oregon Scientific v2.1: THN132N, THR228N, THGR122N/228N, THGR968 | `Oregon THGR122N/228N id 188 ch1 22.6 C 41 %` |
| Fine Offset WH2, Telldus | `WH2 id 123 19.4 C 53 %` |
| EV1527 and PT2262 remotes, door bells, switches | `EV1527 id A5C3E key 8 (4 frames)` |

Any other pulse train gets a one-line analysis: the range of pulse widths and of gap widths
in microseconds, PPM or PWM, the number of bits and the first bits in hex, for example
`OOK 469-531/969-2000 PPM 26b:E580A680`. When no bits can be read, the line gives the number
of pulses instead (`OOK 27p 469-531/969-2000 PCM?`). A low battery adds `BAT LOW`.

On the screen, each line starts with the UTC time (hours and minutes), for example
`2358 Nexus-TH id 229 ch1 17.2 C 13 %`. Each sensor and each remote button keeps one
line: a new reading replaces its old line and moves to the bottom, so one sensor that
sends every minute does not push the others off. Lines from unknown pulse trains are
always added. The USB log has every line.
The Decoder label shows `ISM *` while a pulse train comes in.

MENU > Decoders > **ISM channel** sets how far from 433.920 MHz a transmitter can be:
±10, ±20 (the default) or ±40 kHz. Cheap sensors are often tens of kHz off. A wider
channel also lets in more noise.

FSK sensors (for example Fine Offset WH24 and WH25) are not decoded. On the radio, a
Nexus sensor decodes; the other devices are tested on the PC with simulated signals.

## NCDXF: the beacon network

The NCDXF/IARU beacons are 18 stations around the world. They take turns on 14.100,
18.110, 21.150, 24.930 and 28.200 MHz. Each beacon sends for 10 s every 3 minutes: its
call sign at 22 wpm, then four 1 s dashes at 100 W, 10 W, 1 W and 0.1 W. It then
moves to the next band up. So the dashes you hear show how open the path is.

Choosing NCDXF tunes the beacon frequency in CW, with the dial 650 Hz below it (the
tone is in the middle of the CW filter). The decoder needs the clock right to about a
second: without it, the strip says **set clock**. The strip shows the beacon on the air
and the seconds left in its slot. Each beacon heard gives a line, for example:

    03:52:20 14.100 VK6RBP Australia       1W +14 dB  2710 km 281

This is the weakest dash heard, the SNR of the 100 W dash, and the distance and bearing
from your locator (MENU > Decoders > My locator). Beacons not heard give no line.

The world map and the azimuth map mark all 18 beacons with grey dots. A beacon heard in
the last hour is drawn as a spot, with its path from your location. Change the band while the decoder runs to follow the beacons up the
bands; a slot that you tuned away from during its 10 s is not reported.

## WWV: time signals

WWV (Colorado) and WWVH (Hawaii) send a time code on 2.5, 5, 10, 15, 20 and 25 MHz:
a 100 Hz tone, one bit a second, a full frame each minute. Choosing WWV tunes the
nearest of these frequencies in AM. The strip shows **search**, **seconds** (the
decoder has found the second pulses) or **time ok**. The text shows the bits of the
minute as they come in (`0`, `1`, `P` for a marker, `?` when unsure), then the decoded time:

    04:13 UTC 2026 day 360  DUT1 +0.3 s  clock +1234 ms (check)

"(check)" shows until two frames agree. Then the radio sets its clock: if the clock is
1 s or more out, or was never set, it steps; otherwise it slews (changes speed until
correct). It also writes the real-time clock. The decoder takes off the time the signal
takes to come from the nearer station (from your locator), about 3.3 ms for each
1000 km.

The decoder needs about 12 dB of signal over the noise in ±300 Hz. In Australia, WWVH on
10 MHz is usually best at night. On 10 MHz, BPM (China) can be stronger. BPM sends a
different time code, which this decoder does not read: then all bits show as holes and
no time is decoded.

## Console commands for decoders

| Command | Effect |
|---|---|
| `dec off\|cw\|rtty\|ft8\|ft4\|wspr\|sonde\|horus\|aprs\|ais\|pocsag\|sstv\|mesh\|navtex\|wefax\|m17\|ism\|ncdxf\|wwv` | Choose the decoder |
| `dec rs41\|imet\|c50` | SONDE with that type |
| `mycall CALL` | Your call sign (FT8/FT4) |
| `qth LOCATOR` | Your locator (distance and bearing) |
| `mem N HZ MODE`, `mem N off` | Set or clear BAND memory N (1–64) |

See [[USB connections|USB-connections]] for the console.
