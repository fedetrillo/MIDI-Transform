# Changelog

## Unreleased

- **LUNA Builder SDK 3.1.3:** `vendor/luna.global.js` is now the 3.1.3 build (was 3.1.2). The manifest drops the unused `engines` field.

## 1.3.0 — 2026-12-07

- **Velocity:** new Limit mode with a minimum and a maximum (1–127). Velocities below the minimum
  go up to it and those above the maximum come down to it; the rest stay as they are. Leave
  Minimum at 1 or Maximum at 127 to set only one limit.

## 1.2.0 — 2026-11-30

- **Solid colours:** the accent colour is now one flat colour, without gradients.
- When LUNA closes the window or quits, the Add On now closes its connection to LUNA and stops, instead of staying behind.
- **Memory:** closing the window now unloads the Add On, so LUNA gets its memory back; it opens fresh next time.
- The guide's buttons no longer spill out of their box in some languages.

## 1.1.2 — 2026-11-26

- **Fixed on Windows:** LUNA on Windows sizes the page to the window's outer size, title bar and frame included, so the bottom 39 px and the right 16 px were hidden. The page now leaves that space out on Windows, so everything at the bottom and right edges shows in full.
- **Report copy:** Alt-click on the version now always says in the status bar that the report was copied. Where the system clipboard is blocked (seen on some Windows set-ups) it uses a fallback, and if that fails too it shows the report selected so you can copy it by hand.

## 1.1.1 — 2026-11-25

- A short getting-started guide: the first time it opens it asks for your language, then walks
  you through the window in it. The **Guide** button brings it back.

## 1.1.0 — 2026-11-25

- **Groove:** MPC swing (50–75%), shuffle, funk 16, house, push and laid-back templates on 1/8 or
  1/16, with quantize, timing and velocity amounts. **Mine** captures the feel of the selected
  notes and applies it to others.
- **Strum:** chords played one note after another, low to high, high to low or alternating, with
  spread, curve and velocity fade.
- **Chop:** chop notes into grid repeats (gate, velocity fade), add flams and ruffs (one to four
  grace notes), or glue repeated notes of the same pitch.
- **Pitch:** new Fit range mode, which moves notes by octaves into a range.
- Wider window (1000 × 640) for the nine tools.

## 1.0.0 — 2026-11-24

- First release: six tools for the MIDI notes selected in LUNA, or every note in a selected
  range of MIDI clips on one or more tracks.
- **Quantize:** 1/4 to 1/32 in six feels (straight, triplet, dotted, quintuplet, septuplet and
  mixed straight + triplet), with strength, swing, catch range, free zone and note ends.
- **Humanize:** small random changes to timing (in ms), velocity and length; notes of a chord
  move together; roll again for a new take.
- **Velocity:** scale (squeeze or spread the dynamics) with offset, a fixed value, or a ramp
  (crescendo or decrescendo) with a curve.
- **Length:** legato with a gap, a fixed length, or a percentage.
- **Pitch:** transpose by semitones and octaves, force to a scale (key read from LUNA, eight
  scales), or invert around the lowest note, the centre or the highest note.
- **Time:** reverse, double speed, half speed (the clip grows if there is room) or shift by
  grid steps.
- Before and after preview with a velocity lane; each Apply is one undo step, selected notes
  stay selected, and muted notes stay muted.
- Dark and grey themes, seven colours, 7 languages, Alt-click the version for a support report.
