# MonkeyHear design

## Practice loop

Choose a skill and a compact answer set, hear one prompt, and answer with the keyboard or touch. A wrong answer stays marked so the user can listen again and try another choice. Reveal closes the prompt and displays the right answer. A correct guess, a correct retry, and a reveal each have their own round marker. A round consists of 10 or 20 prompts, or continues until the user restarts or switches skills in Endless mode. Choices are drawn independently so short sets remain unpredictable.

The practice page follows the Monkeytype and MonkeyScore layout. The icon navigation sits beside the lowercase wordmark. A compact mode and round-length strip sits above the custom dropdowns and the open exercise area. Serika Dark is the default theme. Input, sound, and theme settings can each be folded. Settings search opens matching sections and the command line lets users find actions and preferences from the keyboard. The footer shows shortcuts and opens the theme picker. The answers move into two columns in portrait, while short landscape layouts put the toolbar beside the header. Screen readers announce answer feedback.

The piano sits below the exercise and spans two octaves on desktop or one on narrow screens. Octave controls shift the range, and the keyboard can be hidden. Both the on-screen and MIDI keyboards play reference notes in each drill. During an unanswered Notes prompt they also submit a pitch class, and keys outside the active note set are unavailable until the prompt is closed. Prompt and resolution playback temporarily disable piano input so browser-generated reference tones stay separate from the exercise audio. The on-screen keys are dimmed as a group so black keys stay opaque over the white keys.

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

`index.html` includes the markup, styles, font, drill definitions, Web Audio player, and browser state. The drill definitions build timed note events using MIDI note numbers. The audio player schedules those events on the Web Audio clock and cancels outstanding sounds when the user changes drills or advances. The piano uses the same audio engine and a separate output bus so notes can overlap during reference playback.

Progress and settings are stored in a versioned `localStorage` record. Per-skill totals and daily practice counts update as each prompt closes. A completed finite round contributes its first-try accuracy and weighted running average to the stats graph. Previous versions provide activity counts for the rounds they retained. The current prompt and round are ephemeral. No network calls, accounts, third-party runtime dependencies, or build step are required. Hardware MIDI uses browser permission and handles note events across connected input ports.

MonkeyScore already uses MIDI pitch numbers, Web Audio synthesis, and local progress. MonkeyHear follows those patterns and uses its own implementation for cancelable sequences, cadence resolution, and MIDI input. If both apps later need the same player or pitch utilities, extract a small module with the agreed behavior and license. To preserve MonkeyHear’s single-file release, an optional packaging script could inline the shared module at release time.

## Next development milestones

1. Add guided paths using focused two- and three-choice contrasts, short examples, mixed review, and per-answer accuracy. Keep free practice available in every skill.
2. Add custom drill presets for answer sets, root ranges, and presentation, then use those presets as the data model for guided lessons.
3. Expand listening skills with inversion identification, compound intervals, chord progression recognition, and short melodic dictation. These fit the same timed-event player, with a sequence-answer interaction for dictation.
4. Extend progress with error patterns and revisit weak items across rounds. Keep export and cross-device progress optional.
