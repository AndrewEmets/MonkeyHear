# MonkeyHear

MonkeyHear is a keyboard-first ear trainer for intervals, functional pitch, note names, chord qualities, and scales. The entire app is in `index.html` and plays synthesized audio through the browser. [Play on GitHub Pages](https://andrewemets.github.io/MonkeyHear/).

## Practice

Open `index.html`, choose a skill from the top strip and a set from the row beneath it, then press **Space** to hear the first prompt. Use the displayed keys or tap an answer. Press **Space** to replay and **Enter** to advance after answering. When a set contains more than ten choices, the remaining keys are **Q**, **W**, and **E**. From the Play button, **Tab**, then **Enter**, restarts the round.

The on-screen piano is available in every drill. In Notes, playing a key after the prompt submits its pitch class in any octave. Use the chevrons below the piano to shift octaves, or focus a piano key and move between keys with **Left** and **Right**. The piano icon below the exercise toggles it. The gear icon opens searchable settings for input, sound, and theme. **Esc** or **Ctrl/Cmd+Shift+P** opens the command line, and the theme name in the footer opens the theme picker.

For a hardware keyboard, open the HTTPS site in a browser with Web MIDI support and choose **Settings → Input → Connect MIDI**. MIDI notes work like the on-screen keys. If the keyboard has its own sound, turn off **Settings → Sound → Sound for MIDI notes**. [Web MIDI browser support](https://developer.mozilla.org/en-US/docs/Web/API/Web_MIDI_API#browser_compatibility).

| Skill | What you hear | What you identify |
| --- | --- | --- |
| Intervals | Two notes, played up, down, or together | The interval from unison through octave |
| Functional | A four-chord cadence and one note, followed by its resolution after a correct answer | The scale degree in a major or minor key |
| Notes | A single pitch, with an optional A4 reference | The pitch class |
| Chords | A triad or seventh chord, blocked or arpeggiated, with optional inversions | The chord quality |
| Scales | An ascending or descending scale | The scale or mode |

Round accuracy counts correct first attempts. A prompt can be retried or revealed. Stats shows first-try accuracy and its running average across completed rounds, plus daily practice activity. Use the skill dropdown to filter both graphs. History and settings stay in the current browser, with up to 500 completed rounds stored. Changing the drill settings starts a fresh round.

## GitHub Pages

The site publishes from the root of `main`. `index.html` has everything it needs to run without a build step.

## References

- [Monkeytype](https://monkeytype.com/) and [MonkeyScore](https://github.com/MonkeyScore/app) informed the keyboard-driven practice flow.
- The embedded [Roboto Mono](https://github.com/googlefonts/robotomono) font is distributed under the SIL Open Font License included in `index.html`.
- [Complete Ear Trainer](https://completeeartrainer.com/) informed the drill categories and small starter sets.
- [Functional Ear Trainer](https://apps.apple.com/ca/app/functional-ear-trainer/id1088761926) informed the cadence and resolution exercise based on Alain Benbassat’s method.

See [DESIGN.md](DESIGN.md) for exercise rules, architecture, and the next development milestones.
