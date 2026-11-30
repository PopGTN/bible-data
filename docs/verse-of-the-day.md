# Verse of the Day list

The app's Verse of the Day screen shows one verse per calendar date. The app
has a copy of the list built in, and also downloads the list in
`catalog/production/verse-of-the-day.json` (at most once a day) and keeps the
last good copy. So **changing the list here changes it in every installed app,
with no app update.**

Only references are stored. The verse text comes from the Bible already on the
reader's device, in their chosen translation (KJV if their translation does
not have the verse).

## Format

Schema: `../schemas/verse-of-the-day-v1.schema.json`.

```json
{
  "format": "basic-bible-verse-of-the-day",
  "schemaVersion": 1,
  "updated": "2026-11-30",
  "references": [ "2CO 5:17", "JHN 1:12", "... 366 in all ..." ],
  "years": { "2027": [ "... 366 references for 2027 only ..." ] }
}
```

- `references` is January 1 first and December 31 last, **always 366 entries**
  (February 29 included, so every year uses the same positions).
- A reference is `BOOK C:V`, `BOOK C:V-V`, or for one-chapter books
  `BOOK V-V` (`JUD 24-25`). `BOOK` is the 3-character book id (`JHN`, `1CO`).
- `years` is optional. A year listed there uses that list; every other year
  uses `references`. This is how to give next year its own set of verses
  while older apps and other years keep working.

## Updating it

1. Edit `catalog/production/verse-of-the-day.json` (or add a `years` list).
   Keep every reference a verse that exists in the KJV.
2. Set `updated` to today's date.
3. Merge to `main`. The app reads the `main` branch.

## Safety

The app refuses the **whole file** if it is not a complete valid list (wrong
number of entries, a malformed reference, an unknown `format`, or a
`schemaVersion` newer than the app understands) and keeps the previous list.
A bad edit therefore cannot blank the screen, but it also will not take effect
until it is fixed. If the format ever has to change in a way old apps cannot
read, publish it under a new file name and bump `schemaVersion`; do not
change what version 1 means.
