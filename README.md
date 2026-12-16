# soar-t

A German glider-theory question collection. Downloadable APKG packages for use with
Anki and/or Ankidroid are available here as part of the releases.
APKG files from future, improved releases can be used to update your local collection,
preserving your learning progress.

## Contents

```text
collection.json       all questions, answers, figure references and active flags
card-template.json    Anki note type, front/back templates, shuffle scripts and CSS
media/                figures referenced by collection.json
```

- `collection.json` is authoritative for question content.
- `card-template.json` is authoritative for the Anki presentation.
- `media/` is authoritative for figures; filenames are content-addressed

## Contributing

Issues with questions can be reported directly on this page

## Contributing: adding or editing notes

`collection.json` is edited directly. Keep `schema_version` at `1` and leave
`card_template` matching the `template_id` in `card-template.json`.

### Adding a question

1. Generate a new UUID for the question. Never reuse or change an existing
   UUID: the UUID determines the Anki note identity and preserves review
   history across rebuilds.

   ```bash
   uuidgen
   # or: python3 -c 'import uuid; print(uuid.uuid4())'
   ```

2. Choose the subject number from `1` to `9` (for example `5` for
   `050 Meteorologie`).

3. Add one object to the `questions` array:

   ```json
   {
     "id": "0b6e3c2a-6d0a-4b9e-9f0e-2a1b3c4d5e6f",
     "subject": 5,
     "question": "Der Fragetext?",
     "answers": {
       "correct": "Die richtige Antwort",
       "incorrect_1": "Erste falsche Antwort",
       "incorrect_2": "Zweite falsche Antwort",
       "incorrect_3": "Dritte falsche Antwort"
     },
     "figures": [],
     "figure_required": false,
     "active": true
   }
   ```

   All four answer texts must be non-empty and distinct. Correctness is stored
   in `answers.correct`, never by answer position. To retain a withdrawn
   question in history, set `"active": false` instead of deleting it.

4. Set `"figure_required": true` if the question needs a figure but none is
   available yet. It remains visible in the build output and is tagged
   `soarq::missing_figure`. Set it to `false` for questions without a figure
   requirement.

5. To edit an existing question, keep its `id` unchanged and edit only its
   text or answers. The next APKG import updates the existing Anki note.

### Adding figures and choosing the correct filename

Figures live in `media/`. Each filename must use this exact pattern:

```text
s<subject:02d>_<question-uuid>_<position:02d>_<sha256-prefix>.<extension>
```

Example:

```text
s05_0b6e3c2a-6d0a-4b9e-9f0e-2a1b3c4d5e6f_01_a1b2c3d4.png
```

- `subject` is the two-digit subject number.
- `question-uuid` must match the question's `id`.
- `position` starts at `01` and increments for multiple figures on the same
  question (`02`, `03`, …).
- `extension` must be `png`, `jpg` or `gif`, and the file content must actually
  be that format. Convert WebP or other formats to PNG first.
- Reference the file in the question's `figures` array as
  `"media/<filename>"`, including the `media/` prefix.

**Hash requirement:** compute SHA-256 over the exact bytes of the final file
that will be stored in `media/`, then use the **first 8 lowercase hexadecimal
characters** as `<sha256-prefix>`:

```bash
sha256sum converted-figure.png
# e.g. a1b2c3d4e5f6...  converted-figure.png
# filename uses: a1b2c3d4
```

For the example above:

```bash
cp converted-figure.png \
  media/s05_0b6e3c2a-6d0a-4b9e-9f0e-2a1b3c4d5e6f_01_a1b2c3d4.png
```

Then add the reference to the question:

```json
"figures": [
  "media/s05_0b6e3c2a-6d0a-4b9e-9f0e-2a1b3c4d5e6f_01_a1b2c3d4.png"
],
"figure_required": true
```

`build-anki` checks that the file exists, that its SHA-256 begins with the
8-character prefix in the filename, and that the extension matches the actual
image format. If you later change the image bytes, you must rename the file
with the new hash prefix and update the JSON reference. Do not edit a figure
in place under its old filename.

### Building and committing changes

From `~/soft/soarq`:

```bash
uv run soarq build-anki \
  --input ~/soft/soar-t/collection.json \
  --output ~/soft/soarq/dist/soarq-de-alle.apkg \
  --all
```

Review the build summary, then commit the JSON and any added or renamed media
files:

```bash
cd ~/soft/soar-t
git add collection.json media/
git commit -m "Describe the collection change"
```

## Attribution

GVVV Montricher · Segelflugverband der Schweiz · Soarsavvy ·
Segelfluggruppe Bad Ragaz.

No warranty is given for correctness, completeness or exam relevance. For
personal study use only.
