# MonkeyHear design

## Practice loop

Choose a skill and a compact answer set, hear one prompt, and answer with the keyboard or touch. A wrong answer stays marked so the user can listen again and try another choice. Reveal closes the prompt and displays the right answer. A correct guess, a correct retry, and a reveal each have their own round marker. A round consists of 10 or 20 prompts, or continues until the user restarts or switches skills in Endless mode. Choices are drawn independently so short sets remain unpredictable.

The interface uses muted dark surfaces, monospace control labels, a lime highlight, and one prominent playback control. The waveform marks playback activity and uses the same shape for every answer. The choices move into two columns on narrow screens. The screen reader announces answer feedback, and keyboard shortcuts leave native form controls available.

## Exercise rules

| Skill | Starter options | Expanded options |
| --- | --- | --- |
| Intervals | Unison, both thirds, perfect fourth, fifth, and octave | Chromatic distances 0–12. Ascending, descending, simultaneous, or mixed presentation |
| Functional | Tonic-triad degrees in major or minor | All diatonic or chromatic degrees. Fixed C or transposed tonic |
| Notes | Natural pitch classes in C4–B4 | Twelve pitch classes over C3–B5. A4 reference available in both sets |
| Chords | Major and minor triads | Diminished and augmented triads, and five seventh qualities. Root position or mixed inversions, blocked or arpeggiated |
| Scales | Major, natural minor, harmonic minor, and jazz melodic minor | Diatonic modes, both pentatonic scales, blues, and whole tone. Ascending or descending, using the same jazz melodic-minor collection in both directions |

Functional prompts use I–IV–V–I in major and i–iv–V–i in minor. The dominant contains the leading tone in either key. The minor diatonic answer set uses natural minor. After a correct answer, the played note moves by scale steps to the nearer tonic. A tritone is equally far from either tonic and resolves downward by convention in this app. A tonic answer repeats the tonic. The resolution is replayable from the question screen.

## Implementation

`index.html` includes the markup, styles, drill definitions, Web Audio player, and browser state. The drill definitions build timed note events using MIDI note numbers. The audio player schedules those events on the Web Audio clock and cancels outstanding sounds when the user changes drills or advances. The waveform and answer buttons consume playback state without depending on note content.

Progress and settings are stored in a versioned `localStorage` record. Per-skill totals update as each prompt closes. Completed finite rounds also appear in recent history. The current prompt and round are ephemeral. No network calls, accounts, third-party runtime dependencies, or build step are required.

MonkeyScore already uses MIDI pitch numbers, Web Audio synthesis, and local progress. MonkeyHear follows those patterns and uses its own implementation for cancelable sequences and cadence resolution. The staff, clefs, MIDI input, and theme catalog belong to MonkeyScore’s reading exercises. If both apps later need the same player or pitch utilities, extract a small module with the agreed behavior and license. To preserve MonkeyHear’s single-file release, an optional packaging script could inline the shared module at release time.

## Next development milestones

1. Add guided paths using focused two- and three-choice contrasts, short examples, mixed review, and per-answer accuracy. Keep free practice available in every skill.
2. Add custom drill presets for answer sets, root ranges, and presentation, then use those presets as the data model for guided lessons.
3. Expand listening skills with inversion identification, compound intervals, chord progression recognition, and short melodic dictation. These fit the same timed-event player, with a sequence-answer interaction for dictation.
4. Extend progress with error patterns and revisit weak items across rounds. Keep export and cross-device progress optional.
