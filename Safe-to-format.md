# Safe to format?

Formatting the card deletes every photo on it. **Safe to format?** tells you whether every one of them already has a good copy in your archive. It works from the latest scan (**Scan Camera** on Android, **Info** or **Download** on Windows) and does not need the camera.

## What it checks

For every file on the card:

1. **A copy exists** in the archive with the same name, in the folder for its capture date.
2. **The size matches** byte for byte.
3. **For files Beamly downloaded**, the archive copy is read again and its SHA-256 hash must still match the hash recorded at download time (`downloads.tsv`). This catches copies damaged or edited after download.

Files archived before Beamly recorded hashes (for example copied by hand or with another tool) can only be checked by name and size; the summary says how many of those there are.

The card is reported **safe to format** only when every file passes. Otherwise Beamly lists the files that are **not safe**, and on Android the Files filter can show just those.

> Beamly's check is careful but cannot know about copies it has never seen. Keep the card until you are confident in your backups, and ideally keep a second copy of the archive.

## File statuses

These appear in **Files** after a scan:

| Status | Meaning |
|---|---|
| **Match** | A copy with the same name and size is in the date folder. |
| **Missing** | No file with this name anywhere in the archive. **Download** copies these. |
| **Other folder** | A same-name file exists, but not in the folder for this file's capture date. Check it is really the same photo. |
| **Ambiguous** | More than one candidate copy, so Beamly cannot tell which is the right one. |
| **Possibly incomplete** | The archive copy is smaller than the camera's file: probably an interrupted copy. |
| **Canon metadata appended** | The archive `.CR2` is larger, with the extra data that Canon software appends. Usually harmless, but the original bytes cannot be confirmed. |
| **Larger** | The archive copy is larger for an unknown reason. |
| **Unknown size** | The camera or the archive did not report a size. |

Every status except **Match** is flagged **Needs review**. Beamly never downloads over a flagged file: review it yourself.
