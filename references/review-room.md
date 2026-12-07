# The review room

What it is: a local page where the person watches a cut, clicks on the picture and leaves a note on that exact frame. The maker reads the notes from a file. It replaces "watch it and type what you think" and screenshots. Notes pinned to a frame are far more exact than notes typed from memory.

## Files
`scripts/review-room/server.mjs` and `scripts/review-room/index.html`. No dependencies beyond Node. The page carries the Take One logo from `assets/logo/` (header, tab icon, title), so keep that folder beside `scripts/` when the skill is copied.

## Run
```
node <skill>/scripts/review-room/server.mjs <folder with the exported .mp4 cuts> [port=4400]
```
Then open http://localhost:4400. It only listens on 127.0.0.1; nothing is uploaded. Run it in the background and leave it running for the whole project.

### On a phone (optional, off by default)
```
node <skill>/scripts/review-room/server.mjs <cuts folder> 4400 --phone <this computer's name on your private network>
```
For a person who reviews from a phone. The name is how the phone reaches this computer on a private network the person already uses, such as the machine name Tailscale shows. With `--phone` the room also listens on the network, answers only that name, and needs a key that is new each time it starts; it prints the full link (`http://<name>:4400/?key=...`) to give the person. Opening the link once sets the key in the phone's browser. The cuts and notes still stay on this computer, but anyone who has the link and is on that network can open the room, so use a private network, not public Wi-Fi, and give the link only to the reviewer. Do not put a proxy on this computer in front of the room (for example `tailscale serve`): every visitor would then look local and skip the key. If a cut will not play inside the page on a phone, the direct cut link works too: `http://<name>:4400/video/<cut>.mp4` (open the room link first, for the key).

## What the person can do
- Pick a cut (newest first), play, step frame by frame.
- Click on the picture: a pinned note on that frame. Also a note on the frame with no pin, or on the whole film.
- Play a second cut next to the first, in sync, to compare.
- Press "Send notes" when done.

## What the maker reads
- `<cuts folder>/review-notes/notes.json`: every note with `cut`, `t` (seconds), `frame`, `x` and `y` (0 to 1), `text`, `done`.
- `<cuts folder>/review-notes/shots/<id>.jpg`: the noted frame with the pin drawn in. Open these as images; the pin shows what the note points at.
- `<cuts folder>/review-notes/sent.log`: one line starting `SENT` each time the button is pressed. Watch this file (a background monitor, 30 minutes at most, re-arm it) so the person does not have to come back and type "done".

## The loop
1. Export the cut, run the quality gate, then say one line: the cut is in the review room.
2. Arm the watch on `sent.log`.
3. When notes arrive: read every note AND its snapshot. Copy the person's words into the project record before changing anything. When a note can mean two things, say back what you see in its snapshot and how you read it before fixing.
4. Answer note by note in the next cut. Mark a note done (`POST /api/notes/<id>` with `{"done":true}`) only when the new cut really answers it. A note the maker disagrees with stays open and is raised in words.
5. Notes that are about taste or direction (not a fix) are the person's decision: ask, do not guess.
6. Change only what the notes ask for. A check may flag something the person did not note; it never changes it on its own (adding motion or redrawing a face to clear a check broke shots the person had already accepted). Before the new cut goes back, compare it with the last cut they saw: every changed shot has a note behind it.

## Limits
- The page assumes 30 frames a second for the frame counter (`FPS=30` in `index.html`).
- Files with `silent` or `small` in the name are hidden from the list (working files).
- One reviewer at a time; notes carry no name.
