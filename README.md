# JamaHora

**A free, single-file Jamakol (Kerala Jamakkol Praśna) workbench for Vedic astrologers.**
Open one HTML file in any browser and cast, read and annotate a Jamakol chart. No install, no account, no server.

By Astrogaami · www.astrogaami.com

---

## What it is

JamaHora is a Praśna (horary) tool built around the traditional Jamakol square. You enter a place and a moment, and it draws the chart with three layers you can switch on and off:

- **Birth**: the native's natal planets (optional)
- **Transit**: the sky at the query moment
- **Jāma**: the eight Jāma grahas cast for the query, placed on the outer ring of the Jamakol square, with the Kuliga-Vela (KV) catch worked out for each

An optional **Progression** layer can be switched on in Settings.

It is one self-contained `.html` file. Open it from your disk, or embed it in a page (for example a Google Sites frame).

## What you get

**Chart and views**
- Compact chart for daily use, with a one-click switch to a bigger Traditional chart
- Simple, 108 Pada and Direction (compass) views
- Houses: Regular (whole-sign, the default), Placidus, Sripati or Equal, switchable from the header
- Lagna, Udaya and Ārūḍha as the "houses from" reference

**What the chart tells you at a glance**
- The planet caught by KV is picked first and highlighted, so the eye goes straight to what matters
- Rāhu Kāla and Yamaganda for the day, with the chart time marked when it falls inside one
- Rāśi, nakṣatra, pada, navāṁśa and direction for any planet you hover or click
- Colour follows one rule everywhere: Birth blue, Transit red, Jāma green

**Working tools**
- Move the transit time with a date field and Year/Month/Day/Hour/Minute/Second steppers, or jump to Now or the query time
- Notes for the question, the reading and the author, printed in the centre of the saved image
- Draw and number arrows on the chart for teaching or case notes
- Save the current view as an image; export and import all charts in a session as one JSON file

**Works without JHora, plays well with it**
- Enter a place, date and time and the built-in ephemeris computes the chart (sidereal, Lahiri ayanāṁśa)
- Place search uses a keyless online lookup, with a built-in city list as a fallback; the browser can also supply your current location
- If you already use Jagannatha Hora, you can paste its chart text for Birth or Transit instead. JHora input is optional

## Who benefits

- **Praśna and Jamakol practitioners** who want a clean, fast chart on any device, with the KV catch and the direction worked out for them
- **Students and teachers** who want a visual way to learn the Jamakol square, with plain-language tooltips and arrows for explaining a chart
- **Researchers** who collect cases: charts, notes and settings export to one JSON file that is easy to archive and share
- **Developers** who want a readable, dependency-light starting point for a Jyotisha tool

## Getting started

1. Download `JamaHora.html`.
2. Open it in a modern browser (Chrome, Edge, Firefox or Safari).
3. Click **Chart Data**, enter the place, date and time (or tap **Now**), and the chart appears.
4. Use the eye menu to choose layers, the header to choose views and houses, and the right-hand panel for details on any planet.

To embed it, host the file anywhere that serves static HTML and point an iframe at it.

## Privacy

Everything is computed in your browser. Your charts and notes stay on your device. The only network calls are optional: the place-name lookup and the web font. With no connection you can still use the built-in city list and enter coordinates by hand.

## Honest notes and limits

- Jamakol has several schools and rule variants. JamaHora follows one clearly stated set of conventions; the About panel in the app lists what is imported from JHora and what is computed here.
- The built-in ephemeris is meant for everyday Praśna work. If you need to cross-check a chart, paste the same chart from JHora and compare.
- A few conventions are still open for discussion, for example how Avayogi is counted, an optional geocentric Moon, and reference data for Placidus cusps. Feedback from practitioners is welcome.

## Contributing

Issues and pull requests are welcome, especially:
- test charts with known results from your own practice or from JHora
- notes on rule variants from other Jamakol lineages
- translations, accessibility fixes and small-screen polish

Please keep changes small and focused, and keep the tool as one dependency-free file.

## Licence

_Choose before publishing._ Common choices for a tool like this:
- **MIT**: simplest, anyone may use and modify it with credit
- **GPL-3.0**: modified versions must stay open source
- **CC BY-NC-SA 4.0** for the text and teaching material, if you want to limit commercial reuse (this is not a software licence, so pair it with one of the above for the code)

## Credits

Built by Astrogaami with devotion to the goddess Bala Tripura Sundari and with gratitude to the teachers of the Jyotisha tradition.

www.astrogaami.com | astrogaami@gmail.com | +91-8500-74-1729
