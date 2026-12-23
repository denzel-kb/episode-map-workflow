# The Episode Map: turn one podcast episode into clips, with Claude

This file is a set of instructions for Claude Code. You don't need to read it all. Put it in a folder with your
episode, open Claude Code in that folder, and say:

> Follow EPISODE_MAP_WORKFLOW.md on my episode.

Claude does the rest: it transcribes the episode, maps it, builds the clips, cuts and renders them, checks them,
and brings you a folder of finished clips to watch. You pick and post.

**What you need**
- Claude Code (it runs on your computer and runs every step below).
- The episode as a video or audio file, yours or one you downloaded and have the right to use.
- ffmpeg (free). Claude can check for it and walk you through installing it.
- A transcriber that gives every word its own start and end time. WhisperX (free, open source) does this; Claude can
  install it. A graphics card makes it much faster, but it also runs on an ordinary computer.

**What this covers, and what it doesn't**
It takes you from the raw episode to finished, cut clips. It does not add captions, music or b-roll; add those in
your usual app if you want them.

---

## Instructions for Claude

You are running the Episode Map workflow for the user. Work in the folder this file is in. Keep every file you make
inside a subfolder named `map/` (notes, lists, tables) and `clips/` (finished videos). Do every step yourself unless
a step says to ask. Ask the user only where this file says to, and ask everything you need in one message.

### Step 0. Get set up
1. Find the episode file in this folder. If there is more than one video or audio file, ask which.
2. Check that `ffmpeg` and `ffprobe` run. If not, tell the user how to install them for their system and wait.
3. Check for a transcriber that gives word-level times. Prefer WhisperX (`pip install whisperx`). If it is missing,
   say what you will install and install it on the user's OK.
4. Ask the user, in one message:
   - who is speaking (names or roles, e.g. host and guest), and whether each person has their own audio track;
   - how long the clips should be (if they don't care, aim for 30 to 90 seconds);
   - the shape: vertical 9:16, or the episode's own shape;
   - how many clips they want to see (if they don't care, bring the best 5 to 10).

### Step 1. Words with their times
1. Extract the audio: `ffmpeg -i <episode> -vn -ac 1 -ar 16000 map/audio.wav`
   (if each speaker has their own track, also extract each track separately).
2. Transcribe with word timestamps, e.g. `whisperx map/audio.wav --model large-v3 --output_dir map --output_format json`
   (on a computer with no graphics card add `--compute_type int8`). If a very long file fails, split it at a silence,
   transcribe each part, and join them back on the episode's own clock.
3. **Who said each word.** If each person has their own track, give each word to the speaker whose track is loudest
   during that word. Otherwise use speaker separation if it is available (WhisperX `--diarize`, which needs a free
   Hugging Face token the user must supply), or work it out from the content. A sentence keeps one speaker unless the
   evidence clearly says otherwise. Where you can't tell, mark the word's speaker as unknown; never guess.
4. Write `map/transcript.md`: one sentence per line, `[start-end] SPEAKER: text`, times in seconds.

### Step 2. Where each sentence can be cut
Make `map/cut_table.md`: for every sentence, a clean start time (just before its first word, in a gap, never
clipping a sound) and a clean end time (just after its last word, before the next sound), and whether the voice falls
at the end. A sentence that ends on a rising or trailing voice sounds unfinished; mark it.

### Step 3. Step one of the map: the loops
A **loop** is anything that makes a listener wait until it pays off. It can be:
- a question,
- a claim that needs backing up,
- a promise ("I'll tell you how in a second"),
- a stake (something to win or lose),
- a disagreement,
- a problem that begs for a fix.

The **payoff** is the line that answers, proves, delivers, settles or resolves it, wherever in the episode it is,
even twenty minutes later. A question answered within a sentence or two is not worth listing as a loop.

Make `map/loops.md`: one row per loop, with:
- an id (L1, L2, ...);
- the kind (from the list above);
- who opens it, the exact words that open it, and their time;
- who pays it off, the exact words of the payoff, and their time (or "never paid off");
- one line on why a listener would wait for it.

Check every quote against `map/transcript.md` word for word, and fix any that don't match.
Recommended for long episodes: run this step twice, as two fresh subagents that don't see each other's lists, then
merge them, giving one written reason for each merge. Two separate readers find loops that one misses.

### Step 4. Step two of the map: the thread
The **thread** is what keeps a clip built from all over the episode easy to follow.

Make `map/topics.md`: every topic the episode covers, and under each one, every answer, story and aside on it, with
its times and speaker. For each piece, note **what has to be heard before it makes sense** (who "she" is, what
"that" refers to, a setup it pays off, an earlier answer it builds on). A piece that needs nothing first is marked
"stands alone".

### Step 5. Step three of the map: the chain
The **chain** is a second loop that opens before the first one pays off, so the viewer always has something they're
waiting for. Think monkey bars: never let go of one bar before grabbing the next.

Build the best clips you can find, each in this order:
1. open loop one,
2. open loop two (from anywhere in the episode),
3. pay off loop one,
4. pay off loop two.

A longer clip may chain further (open loop three before paying off loop two). Prefer loops whose payoff is strong
and surprising. Pieces may come from anywhere in the episode and in any order, but every clip must pass all of these
rules:
- **Every piece starts and ends where `map/cut_table.md` says it can**, and the clip ends on a full sentence with a
  falling voice.
- **Every reference points inside the clip.** Every "he", "she", "they", "that", "this", "as you said", "like I
  mentioned" points at something the viewer has already heard in this clip. If not, add the piece that sets it up
  (from `map/topics.md`), or choose another piece.
- **Every payoff has its setup.** An answer never plays without its question, and a punchline never plays without
  its setup.
- **Every join sounds like the speaker's next line** on the same line of thought.
- **Nobody's meaning changes.** Read the lines just before and after every piece. Never cut a speaker off mid-point,
  and never join pieces so that someone seems to say something they didn't mean.
- **It opens strong.** The first line opens a loop at once; no warm-up.
- **It fits the length** the user asked for.

For each clip, write a plan in `map/clips.md`:
- a working title;
- the loops it opens and pays off;
- each piece in play order, with its source times, speaker and exact words;
- why a viewer stays to the end;
- strong lines you left out near its pieces, each with why.

**Check every plan before cutting anything:**
1. Run the rules above as a checklist on every clip and fix any that fail.
2. For each clip, start a fresh subagent and give it only the words the clip would play, in order, with the speaker
   labels. Ask it: is anything confusing? Who or what is unclear? Where would you stop watching, and why? Fix what it
   finds, then check again.
3. Keep the best clips (the number the user asked for), ranked.

### Step 6. Cut and render
For each kept clip, make `clips/NN_<short-title>.mp4`:
- Cut each piece from the episode at its cut-table times, re-encoding so that cuts land exactly where planned.
- Join the pieces with a very short audio crossfade (about 20 to 40 ms) at each join, so there are no clicks.
- If the user asked for 9:16, crop each piece to 9:16 framed on whoever is speaking in that piece.
- Even out the loudness to about -14 LUFS (`loudnorm=I=-14:TP=-1:LRA=11`).
- Export H.264 video and AAC audio, at the episode's own frame rate.

### Step 7. Check every render
For each finished clip:
1. Transcribe it again and compare its words to the plan. Every planned word must be there, with no extra words and
   no cut-off syllables at the joins.
2. Check that it starts and ends cleanly, and that its length matches the plan.
3. For 9:16, take a few frames from each piece and look at them: the speaker must be in frame.
Fix and re-render anything that fails.

### Step 8. Bring the user the clips
Write `clips/README.md`: one line per clip, in ranked order, with its title, length, the loops it opens and pays off,
and the source times it uses. Then tell the user the clips are ready to watch in `clips/`. They watch, pick and post.
If they want a change ("start on the second question", "cut the aside"), change the plan, then re-run steps 6 and 7
for that clip.
