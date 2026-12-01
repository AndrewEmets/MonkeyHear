# MonkeyHear

MonkeyHear is a keyboard-first ear trainer for intervals, functional pitch, note names, chord qualities, and scales. The entire app is in `index.html` and plays synthesized audio through the browser.

## Practice

Open `index.html`, choose a skill and a set, then press **Space** to hear the first prompt. Use the displayed keys or tap an answer. Press **Space** to replay and **Enter** to advance after answering. When a set contains more than ten choices, the remaining keys are **Q**, **W**, and **E**. Sound settings control the instrument, volume, and whether advancing plays the next prompt immediately.

| Skill | What you hear | What you identify |
| --- | --- | --- |
| Intervals | Two notes, played up, down, or together | The interval from unison through octave |
| Functional | A four-chord cadence and one note, followed by its resolution after a correct answer | The scale degree in a major or minor key |
| Notes | A single pitch, with an optional A4 reference | The pitch class |
| Chords | A triad or seventh chord, blocked or arpeggiated, with optional inversions | The chord quality |
| Scales | An ascending or descending scale | The scale or mode |

Round accuracy counts correct first attempts. A prompt can be retried or revealed. Progress by skill and the last 14 completed finite rounds are stored in the current browser. Changing the drill settings starts a fresh round.

## GitHub Pages

The repository root is ready to serve as a static site. In **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/(root)`. Private-repository Pages availability depends on the GitHub plan. See [GitHub’s publishing source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## References

- [Monkeytype](https://monkeytype.com/) and [MonkeyScore](https://github.com/MonkeyScore/app) informed the keyboard-driven practice flow.
- [Complete Ear Trainer](https://completeeartrainer.com/) informed the drill categories and small starter sets.
- [Functional Ear Trainer](https://apps.apple.com/ca/app/functional-ear-trainer/id1088761926) informed the cadence and resolution exercise based on Alain Benbassat’s method.

See [DESIGN.md](DESIGN.md) for exercise rules, architecture, and the next development milestones.
