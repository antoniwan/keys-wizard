# Plan: one practice app for keys and guitar

Status: **superseded on November 28, 2026.** Antonio chose a full native rewrite in Swift instead: Fermata. Read [`NATIVE.md`](NATIVE.md). This file stays as the record of the web plan; do not build it.

Builder: read `AGENTS.md` first, then this file. Do the phases in order. Check each phase before you start the next one.

## Why

Antonio plays piano and guitar. He wants to play more, and he wants his tools to make less noise. A session goes like this: he turns on the instrument, he warms up, then he picks a song or an exercise. The app must make that last step fast.

Two tools did parts of this job:

- **Keys Wizard** (this repo): falling notes on a keyboard, wait mode, and a USB MIDI keyboard. It is public at https://keys.antoniwan.online.
- **Casa's Tabs page** (`~/Developer/casa/site/tabs.js`, private): the tab player for guitar, made with alphaTab. It shows the tab with its rhythm and has speed, loop, count-in, and metronome.

Casa and Taller are retired (Antonio, November 28, 2026). Keys Wizard becomes the one practice app, and it takes over the tab player.

## Decisions

| Decision | Who and when |
| --- | --- |
| Separate web apps, one job each (music, bookmarks, …), not one app that does everything. | Antonio, Nov 28 |
| Keys Wizard is the music app, for piano and guitar. | Antonio, Nov 28 |
| It stays on Vite and TypeScript, with no UI framework. Next.js adds a server and routing; this app needs neither. | Agreed Nov 28 |
| The library is a plain folder: `~/Music/Practice/`, with `Songs/` and `Exercises/`. Finder manages the files. | Antonio, Nov 28 |
| Local only for now. No sign-in, no server, no upload. | Antonio, Nov 28 |
| Later, people can sign in and upload their own songs. That is not part of this plan. | Antonio, Nov 28 |
| The test for every feature: what is native, what is quicker, what is most effective, what is the least noise. | Antonio, Nov 28 |

## Rules for this work

- **Songs.** The files in `~/Music/Practice/` are mostly commercial songs. They never go in this repo, in a test, or in a screenshot. Tests use made-up melodies. Personal test files go in `local-songs/`, which git ignores. Read the song rules in `AGENTS.md`.
- **Privacy.** Everything in this plan runs in the browser. The app reads files that the person picks and keeps them in that browser (IndexedDB). Nothing is sent to a server, so `privacy.html` does not change. If a phase needs a change there, stop and ask Antonio.
- **The engine stays pure.** New logic that has no DOM (library scan, sorting, practice log) goes in plain modules with unit tests, like `src/engine/practice.ts`.
- **Assets need a licence.** The tab player needs two files that alphaTab ships. Both allow redistribution. Record them in `public/README.md` (or next to the files), with their licences:
  - `Bravura.woff2`, the music font: SIL Open Font License.
  - `sonivox.sf2`, the sound for playback: Apache 2.0 (Sonic Network Inc.).
- **Words.** All text in the app follows `AGENTS.md`: Simplified Technical English, short sentences, honest about limits.

## What the browser can and cannot do

Know these before you design a screen.

| Need | Chrome, Edge | Firefox | Safari |
| --- | --- | --- | --- |
| USB MIDI keyboard (Web MIDI) | Yes | Yes | **No** |
| Pick a whole folder once (`<input webkitdirectory>`) | Yes | Yes | Yes |
| Keep access to the folder and read it again with one click (`showDirectoryPicker`, handle kept in IndexedDB) | Yes | No | No |
| Watch the folder for new files | No | No | No |
| Microphone | Yes | Yes | Yes |

So:

- **At the piano**, use Chrome or Edge. Safari cannot read the keyboard. The app already says so; keep that message clear.
- **In the garage**, guitar mode needs no MIDI, so any browser works.
- **New files** show up after *Update library*. In Chrome and Edge that is one click. In Safari and Firefox, the person picks the folder again. Say this on the button's hint; do not hide it.

## Phase 1: the library

The start screen becomes the library. It opens straight to the list that the browser remembers, with no network call.

1. **Connect the folder.** A button: *Choose your library folder*. Read every file in it whose type `loadSong` accepts (`ACCEPT` in `src/song/load.ts`). Use `showDirectoryPicker` where it exists, and keep the handle. Otherwise use `<input webkitdirectory>`.
2. **Read each file once.** For each file, keep in IndexedDB: the path in the folder, size, last-modified time, the bytes, and what the file says about itself: title, artist, format, tracks (name, instrument, note count), tempo, and length. Store the bytes too (the files are about 50 KB each). Then a song opens at once, even in Safari, where the folder cannot be read again without a pick.
3. **Kind from the folder.** A file in `Exercises/` is an exercise. A file in `Songs/` (or anywhere else) is a song. Subfolders are tags, for example `Exercises/Warm-ups/`. Do not add a tag editor: Finder is the editor.
4. **Instrument from the tracks.** Mark an entry *guitar*, *bass*, *piano*, or a mix, from its track instruments (alphaTab gives the tuning and string count; MIDI gives the program). Keep the rule in a pure function with tests.
5. **Update library.** Read the folder again. Add new files, change files whose size or time changed, and remove entries whose file is gone. Show a short line: "3 new, 1 changed, 0 removed."
6. **The list.** Exercises first, then songs. Sort by title. A search box (`/` goes to it, Esc clears it). Each row: title, artist, instrument, tempo, length.
7. **Keep what exists.** The bundled CC0 songs and *Open song* (drop one file) stay for visitors who have no library. A person's dropped songs stay as they are now.

Database: raise the version in `src/library.ts` from 1 to 2 and add a `library` store. Keep the `songs` store and its data.

Done when: a test folder of made-up files (alphaTex and MIDI made by the tests) gives the right entries, kinds, and instruments; *Update library* reports new, changed, and removed files correctly; the start screen opens with no network request; `npm test`, `npm run typecheck`, and `npm run build` pass.

## Phase 2: guitar mode

Casa's tab player, moved here and made with the npm package (`@coderline/alphatab`), not a copied file.

1. **A second view.** A Guitar Pro, MusicXML, or alphaTex file can open in **Keys** (what exists) or **Guitar**. Guitar shows the tab with its rhythm, drawn by alphaTab's `AlphaTabApi`. Load alphaTab only when the view opens, as `src/song/guitarpro.ts` does now.
2. **Pick the track.** The guitar part of a band score. Remember the choice for each library entry.
3. **The controls from Casa:** play and pause (Space), stop (back to the start), speed (25% to 150%, the same control as Keys mode), loop a passage (select bars), count-in (one bar), and metronome (a click on each beat).
4. **Staff or tab.** Tab only, notation only, or both. Large or normal size. Remember the choice.
5. **Colors** follow the app's theme, as Casa did with `display.resources`.
6. **Files.** Serve `Bravura.woff2` and `sonivox.sf2` from this site, with their licences. Do not load them from a CDN.

Not in this phase: the microphone in guitar mode, or scoring what the guitar plays. The microphone hears one note at a time; tell the truth about that if it comes later.

Done when: a made-up alphaTex file with two tracks opens in Guitar view, plays at 50%, loops two bars, and counts in; the Keys view of the same file still works; the build has no new request to another site.

## Phase 3: where you sit

1. **The table.** One setting: *Piano* or *Guitar*. Remember it.
2. **The library follows it.** At the piano, show piano entries first and open in Keys view. At the guitar, show guitar and bass first and open in Guitar view. A switch in the song's bar changes the view.
3. **Warm-up first.** When the table changes, the list starts with that instrument's exercises.

Done when: changing the table changes the order of the list and the view a song opens in, and both stay after a reload.

## Phase 4: a small practice log

Local only, in IndexedDB.

1. For each entry: when you last played it, how many times, and the last speed and loop.
2. A *Recent* group at the top of the library: the last five you played.
3. Opening an entry again starts at the last speed and loop.

Done when: the log survives a reload and a library update, and it is removed when its file is removed from the folder.

## Open questions for Antonio

- **The name.** "Keys Wizard" does not say guitar. Keep the repo and the address; the product name can change later. No phase waits on this.
- **Visit counters.** The live site loads Vercel's and Umami's counters. Should the owner's own use skip them (for example, a setting that turns them off in this browser)? Ask before you build it, because it touches `vite.config.ts` and `privacy.html`.
- **Panda.** Panda's `Areas/Music/Tabs/` has tab notes made by the Panda Tabs skill. Do those files move to `~/Music/Practice/`, or does the skill write there from now on? That change is in Panda, not in this repo.
- **Other devices.** An iPad on the music stand would need the library in iCloud Drive. iCloud can keep a file only online to save space, and then the browser cannot read it until it downloads. Decide this only when it is needed.

## Not in this plan

- Sign-in, accounts, uploads, or any server.
- Syncing the library between devices.
- Recorded instruments or new sound fonts beyond `sonivox.sf2`.
- Bookmarks. That is its own app and its own thread.
