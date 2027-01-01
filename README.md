# Guitar & Drums

Tracks your progress on guitar and drums: what you can play, what to learn next, and how much you practise.

Live page: https://claude.ai/artifact/6QTa6aYS9D1NUdgvu4Dewf

## Tabs

**Guitar / Drums / Both switch** at the top (Guitar by default): every tab, and the numbers above them, show only the chosen instrument (Progress, Practice, Lessons, Log, Skills, Tips). The chord counter appears for Guitar and Both. The choice is remembered in this browser; `#guitar` opens Guitar, `#drums` and `#pad` open Drums.

- **Next 10 minutes** (top of Progress and Lessons): one short session built from your saved progress: tuning and a warm-up, the next chord pair with its target, a chord pair from your current song, and the song. For drums: a stroke, a beat or a rudiment in turn, and the song. It can start a 10-minute timer and log the session.
- **Progress**: one card per instrument with overall progress, lesson progress, minutes this week against your weekly goal, practice streak and what to learn next. Below: minutes per week for the last 8 weeks, skills due for review, and your weekly goals.
- **Practice**: a practice timer and a chord counter.
  - **Timer**: stopwatch or a 1, 5, 10, 15, 20 or 30-minute countdown that chimes at the end. It keeps running on other tabs (the tab label shows the time) and after a reload. When paused, **Save … min to the log** records the session.
  - **Tune by ear** (guitar): plays the six open strings as reference notes. It doesn't listen, because the microphone is blocked on claude.ai.
  - **Chord counter** (guitar): pick the chords you'll play (or a one-minute pair) and it finds each strum, names the chord and counts strums, times each chord was played and changes between chords. It only chooses among the selected chords, so select just the ones you play. Sessions are kept under **Counted sessions** with all-time totals per chord. For a one-minute pair it offers to save the change count as your best.
  - **Listen live** uses the microphone. On claude.ai the page's frame blocks the microphone, so there you record with your phone's voice recorder (or a video) and use **Analyse a recording**. Live listening works when `index.html` is opened directly in a browser.
  - **Video fallback**: if a video's sound can't be decoded directly (some iPhone .mov files), the page offers **Start analysing**: it plays the video silently and listens to it, which takes as long as the video. Everything runs in the browser; recordings are never uploaded and no Claude tokens are used.
  - Each one-minute change in Lessons has a **Count for me** button that opens the counter set to that pair and 1 minute. Deep links `#practice` and `#timer` open the tab.
  - **Stroke check** (drums, Practice tab on Drums or Both): record a run of strokes on a pad or drum (live, a recording or a phone video) and get a score out of 100 with sub-scores for timing (against a local pulse), even volume, accent contrast, left/right hand balance (including the second note of doubles) and tempo against your target, plus charts of timing and volume per hit and tips on what to work on. Exercises: single strokes (8ths, 16ths), doubles, accents and taps, paradiddle, accent grid, triplets, flams, drags and free play. For **flams and drags** it separates the grace notes from the main stroke and adds scores for grace notes heard (flat ones count against you), spacing (flams 15–40 ms, drags 18–50 ms and evenly spaced) and how soft the grace notes are (10 dB or more quieter), with tips such as wide or flat flams and one side wider than the other. Drills with a preset have a **Check my strokes** button in Lessons. Scores are kept under **Stroke scores** with your best per exercise.
- **Lessons**: step-by-step lessons with a built-in metronome (4/4 or 3/4, accent on beat 1).
  - **Songs** (a folded card): songs per instrument with the chords to know first, a tip, a video link and a stage from "Know the parts" to "Along with the recording".
  - Guitar: first chords, strumming patterns, more open chords, barre and power chords, picking and scales, riffs and lead. A folded **longer path** shows the order from first chords to electric guitar.
  - Drums: strokes, essential rudiments, first beats, fills and feel, plus four **practice pad** lessons for home: a daily 15-minute pad routine, feet without a kit, beats on the pad (pad + knee + floor taps) and fills on the pad. **Show: Practice pad / Drum kit** filters the list; strokes and rudiments count for both.
  - Deep links: `#guitar`, `#drums` and `#pad` open the Lessons tab for that instrument (Life OS habits use them).
  - **Chords** have a diagram and a mastery level from "Can form the shape" to "Switch on every beat".
  - **One-minute changes**: count how many clean changes between two chords you make in 60 seconds. 30 is good, 60 is automatic.
  - **Drills** (strokes, rudiments, grooves, strumming and picking) have a tempo ladder. Tap a tempo once you play it cleanly 3 times in a row. A drill's level is the share of its tempo steps you've reached. **▶ Click at … BPM** starts the metronome at your next step.
  - Every chord and drill has a link to a YouTube search for a video lesson.
- **Log**: record a practice session (instrument, minutes, date, what you worked on, a note).
- **Skills**: the long-term roadmap, 14 skills per instrument with stages 0–5. A skill comes back for review after 1, 3, 7, 14 or 30 days, depending on its stage. You can add your own skills.
- **Tips & tricks**: practice habits, guitar chord, strumming and picking tips, drum technique and beat tips, a tempo guide and links to free resources.
- **Backup**: copy all your data as text and restore it.

## Your data

Progress is not stored in this repository. It lives in the artifact's database on claude.ai (`data/users/<id>/music`, with a `logs` collection), private to your account. Opened outside claude.ai, the page falls back to the browser's localStorage.

## Files

- `index.html`: the whole app (HTML, CSS, JavaScript), no build step. Lessons, songs, chord shapes and tips are the `LESSONS`, `SONGS`, `CHORDS` and `TIPS` constants near the top of the script.

## Updating the live page

Edit `index.html`, then republish it to the same artifact URL. Commit the same change here, so git matches the live page.
