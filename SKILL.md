---
name: video-studio-skill
description: 'Vertical short-form video production for Muse across 3D, stickman, motion graphics, and presenter formats with locked characters and quality gates'
---

# Vertical Shorts Studio: Locked-Cast Video Production

Make a finished 9:16 short, not a pile of prompts: one locked cast, one scene
table the user approved, scenes produced against that table, then a captioned
master plus a posting package. Formats in scope include stickman line art,
Roblox-style and Onthel-style 3D, Remotion motion graphics, living-world
overlays, presenter replacement, and colored-pencil animation.

Written fresh for Muse work in original wording. The source that inspired it
is credited in `CREDITS.md`; nothing here reproduces that source's text.

## Reach for this studio when

- The user asks for a TikTok, Reels, or Shorts video to actually be made.
- A mascot, courier, or presenter has to look identical in every scene.
- Several scenes must join into one story instead of unrelated clips.
- A reference style should be recreated with original assets, never copied.
- An existing short needs a new scene that matches the old ones exactly.

Skip it for a single still image, a logo, or a long-form edit with no
recurring character; those are cheaper with a narrower tool.

## House rules before the first frame

- Honesty about status: never invent a render result, a view count, a
  connection, or a platform acceptance that was not observed.
- No watermark on miniature-diorama or animation output unless the user
  explicitly accepts one after seeing it.
- Story must advance. A scene that loops the previous action to fill time
  is a defect, not padding; lengthen the plot instead.
- Publishing, sending, paying, deleting, or installing waits for approval.
- GitHub-facing text is English; the app or web UI the user operates stays
  in Bahasa Indonesia unless they say otherwise.
- Smallest sufficient change first, then verify the actual file plays.

## From brief to posting package

### 1. Freeze format and cast sheet

Confirm format, target duration, aspect ratio, narration language, voice,
and music direction in one pass. Then write the cast sheet: silhouette,
colors, clothing, props, facial marks, and a short list of forbidden
changes (no new hat, no color swap, no extra character). Every later scene
prompt or drawing instruction quotes this sheet verbatim.

### 2. Table the scenes, get a yes

One row per scene: visual, single main action, camera move, dialogue or
narration line, sound cue, and seconds. Two big actions in one row means
the row splits. Show the table and wait for approval before any expensive
generation or render; re-tabling is free, re-rendering is not.

### 3. Produce scene by scene, numbered

Generate or code each scene against the same cast sheet and camera grammar.
Save intermediates with scene numbers (`scene-01`, `scene-02`, ...) so one
bad scene can be redone without rebuilding the whole short. Check each
scene against the cast sheet as it lands, not at the end.

### 4. Assemble, caption, master

Join in table order, normalize loudness for a phone speaker, and time
captions to the spoken line rather than the scene boundary. Export two
files: a clean uncaptioned master for future re-edits and a captioned
social cut. Watch the export end to end before calling it finished.

### 5. Package for posting

Hand over the video file, two or three title options, caption text, and
hashtags per platform, plus one honest line about what was verified and
what was not (for example, audio checked on desktop but not yet on the
user's phone). Posting itself still needs the user's go-ahead.

## Worked example: Leo carries a parcel that fights back

Leo the Stickman Courier is the recurring test case. A five-scene short,
roughly forty seconds, built exactly this way:

1. Cast sheet locked first: green cap, red scarf, brown parcel, bicycle.
   Forbidden: cap color changes, scarf disappearing, a second courier.
2. Scene table approved before rendering: bicycle ride through the market,
   parcel lid pops open, rooftop chase, capture, reveal of a larger crate.
3. Each scene produced separately and compared with scene one; the scene
   where the scarf turned orange was regenerated alone, not the whole film.
4. Captions timed to narration, loudness checked, master kept uncaptioned.
5. Delivered as a playable file with titles and caption text; the user
   decides when and where it posts.

The same shape scales to the Pasar Pagi miniature diorama: Scene 2 there
runs a full three minutes, so the table carries an advancing market story
(stalls opening, a delivery arriving, a small mishap, the morning rush)
instead of a five-second loop stretched to fill the slot.

## Traps that ruin a short

- Cast drift: the character slowly changes across scenes because each
  prompt was written from memory instead of from the cast sheet.
- Double-action scenes: a chase and a reveal crammed into one clip, so
  neither reads clearly on a phone screen.
- Rendering before approval: beautiful footage of the wrong story.
- Borrowed assets: lifting frames, music, or characters from the reference
  video instead of recreating the style with original material.
- Caption lag: text arriving after the joke, which reads as a mistake
  even when the visuals are perfect.
- Silent assumptions: claiming a file is ready when only a thumbnail or a
  progress bar was ever seen.

## The pre-post quality gate

- [ ] First, middle, and last scene show the identical cast design
- [ ] Each scene carries one clear action a viewer can retell
- [ ] Narration is intelligible on a phone speaker at half volume
- [ ] Export is vertical, plays to the final frame, no stray watermark
- [ ] Captions match the spoken words and land on time
- [ ] Duration matches what was promised, with story advancing throughout
- [ ] Anything unverified is named plainly in the handover note

## What to hand over at wrap

The finished file itself (not a description of it), the scene table it was
built from, title and caption options, and a short verification note. If a
scene could not be made to match, say which one and offer the concrete
options: regenerate, accept, or cut. Never report a short as done while it
is still queued, rendering, or only imagined.
