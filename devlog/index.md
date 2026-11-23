# Devlog

## 2026-11-24

- Split D3, the inference runtime and the LiteRT SDK into separate repositories.
- Switched the keyboard to the shared D3 decoder. Checked CPU and TPU execution
  on Pixel 10 Pro.

## 2026-11-19

- Nemotron 3.5 streaming and Omnilingual CTC ported to the TPU, compiled
  on the PC.
- Nemotron int8 on the phone: WER 8.5%, 0.2 of real time, 2.1 GB.
- Worked around a TPU compiler bug in the subsampling cache.

## 2026-11-18

- ML service core in Rust: LiteRT C API, own test models, no NNAPI.
- Op matrix on the TPU: 22 of 24 transformer ops, f32 and int8.
- TPU compilation on the PC: the phone's compiler under qemu.
- Phone runs PC bytecode: no compile, no allowlist, load 85 ms.

## 2026-11-16

- Music: auto queue: random songs from the library when the queue runs
  out, with a switch in the queue.
- Swipes between tabs, library shelves and songs; a swipe down closes
  the player.
- Wavy seek bar that flattens on pause and stays a line at the start and
  end of a song.
- Editing of titles, artists, albums and covers, written into MP3 and
  FLAC files.

## 2026-11-15

- Calendar: month, week, day and schedule views over the system calendar
  provider, so calendars synced by other apps show up too.
- Calendar: search, events with repeats, reminders and a choice of
  calendar; reminder notifications.
- Notepad: files of any size open at once and are edited in place; only
  changed rows stay in memory.
- Any file opens as text; control characters show as Unicode pictures,
  untouched bytes are saved as they were.
- One text field over a moving window of rows: keyboard, cursor and
  selection move between lines freely.
- Find and replace over the whole file in the background.
- Syntax colors for JSON, XML, Markdown, Kotlin, Java, JS, C, Python,
  shell and config files.
- Encodings, line endings, line numbers, word wrap, quick keys, drafts
  that survive the app being killed.
- Music: songs, albums, artists, playlists and folders over the system
  media store; search.
- Playback in a media session: notification, lock screen, headsets; the
  last queue comes back after a restart.
- Player with shuffle, repeat, sleep timer and favorites; queue with drag
  to reorder and swipe to remove.
- Keyboard: our Compose UI over the LatinIME word engine and its English
  and Russian dictionaries.
- Suggestions, next-word predictions and auto-correction; backspace
  undoes a fix.
- Symbols, a number pad, emoji with skin tones and recent ones; clipboard
  with pinned clips and images.
- Settings: languages, number row, taller keys, double space for a
  period, a paste button for fresh copies.

## 2026-11-14

- Calculator: scientific keys (trigonometry, logarithms, roots),
  percentages, degrees and radians, history.
- Clock: alarms with rising volume, snooze and a ring screen; they ring
  before the first unlock after a reboot.
- Clock: world clock, several timers at once, stopwatch with laps.
- Apps moved to one repository each; CI tests every push, a tag publishes
  a signed release.

## 2026-11-07

- Site started: VitePress, Material You theme.
- Web installer mock-up.
