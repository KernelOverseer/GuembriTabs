# GuembriTabs

An open-source platform for learning the guembri, the three-stringed instrument at the heart of Moroccan Gnawa music. Teachers create playable lessons from tabs or recordings. Learners follow the tab on screen, play their own guembri into a microphone, and get feedback on their notes and timing.

> **Project status:** Early design. The features below describe what we’re building.

## For teachers: turn a riff into a lesson

Write a tab by hand, or record a short phrase and let the app suggest a tab. The app detects which pitches were played and when each note started. It then maps those notes to the lesson’s tuning. If the same pitch can be played on more than one string, the teacher can choose the intended fingering before sharing the lesson.

## For learners: play along and see where you drift

Pick a lesson, set a comfortable tempo, and start after a count-in. The tab moves in time as you play, like Guitar Hero, but with a real guembri. Your score shows note accuracy and timing separately, so you can tell whether you played the wrong note or just came in late. Replay the phrase at a slower tempo and try again.

The microphone can judge the pitch it hears. It won’t penalize you for using a different fingering when the audio can’t distinguish the strings.

## First milestone

- [ ] Make one handwritten riff playable with a count-in and adjustable tempo.
- [ ] Score note accuracy and timing from a clean solo recording, using one reference tuning and one pitched note at a time.
- [ ] Connect the scorer to live microphone input and account for audio delay.
- [ ] Reuse the note detector to turn a teacher’s recording into an editable tab.

## First contributor task: score a four-note phrase

Given an expected tab and a list of detected notes with timestamps, write a scorer that matches them and reports the result for each note. Start with a fixture containing one correct note, one wrong pitch, one correct pitch played late, and one missed note. Add a test that applies the same known recording delay to every detected note: after compensating for that delay, the genuinely late note should still be marked late.

Keep this first task independent of microphone access and pitch detection so anyone can run the tests.
