# Sample content for github.com/tagpresets/content

Everything in this folder is what the client's public GitHub repo should hold.
Upload these files to the repo (github.com/tagpresets/content → Add file → Upload files)
and the app picks them up on its next start (GitHub can take ~5 minutes).
No token or other GitHub setup is needed; the repo just has to stay **public**, branch `main`.

| File | What it does |
|---|---|
| `music.txt` | One line: the filename of the MP3 to play as background music |
| `*.mp3` | Any number of tracks. Only the one named in `music.txt` plays |
| `aboutversion.txt` | Update notice / admin notes shown in a bar at the top of the app |

## Background music

`music.txt`:

    resilience-d-savage-type-beat.mp3

- To switch tracks, change that line (try `resilience-sped-up.mp3`).
- Names must match exactly, capitals included. Simple names without spaces are safest.
- Give a new track a new filename instead of replacing an old file:
  the app only downloads again when the name changes.
- Max 15 MB per MP3 (1–3 minutes is plenty).
- `music.txt` missing/empty/wrong name → the app plays its built-in track.

## Update notice & notes (`aboutversion.txt`)

    version: 0.2.0
    update: A new version is out:
    - faster stutter
    Contact admin to get it.
    notes: Holiday sale this week!

- Apps **older** than `version` show the `update` text in a cyan **UPDATE** bar
  (comes back every start until they get the new version).
- Apps already on that version show `notes` in a purple **NOTES** bar.
  Users can close it; it comes back only when the notes text changes.
- A line without `version:` / `update:` / `notes:` continues the line above.
- Plain text with none of those labels = all notes.
- Empty file or no file → no bar.

The sample says `version: 0.1.1`, the same as the current app, so it shows the **notes**.
Change it to `0.2.0` to see the **update** bar.

## Try it locally before uploading

From the app repo (one terminal serves this folder, the other runs the app):

    cd content-repo-sample && python3 -m http.server 8765
    TAGPRESETS_CONTENT_URL=http://127.0.0.1:8765/ uv run python -m app.main
