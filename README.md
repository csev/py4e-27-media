# PY4E 2027 media tree

Binary media for the 2027 Python for Everybody recordings.
This folder lives at `/Users/csev/Desktop/teach/py4e-27-media`.

The layout matches `../py4e-media`. Whisper vocabulary, replacements, and
the caption cleanup prompt are copied from that tree and still use the
`py4e-*` filenames.

Course site: `/Users/csev/htdocs/py4e` until a 2027 site exists.  
`lessons.json` `media` paths, when added, should be relative to this directory.

## Layout

```text
py4e-27-media/
  00-Install/
  01-Intro/
  …
  16-viz/
  extras/
  captions/                 # published vtt/srt/txt
  caption-sources/whisper/  # raw Whisper sources
  caption-sources/ollama/   # Ollama-cleaned sources
  whisper/                  # vocabulary, replacements, and the cleanup prompt
  media.yaml
  media.env
  README.md
```

Retired masters can live in `../media-archive/py4e-27-archive/`.
`MEDIA_ARCHIVE` in `media.env` points there.

Chapter folders are ready for new lecture exports. They currently hold only
the worked-exercise / demonstration videos added to `py4e-media` in
December 2026:

- `01-Intro/01-Intro-Q-EX-hello.mp4`
- `02-Expressions/02-Expressions-Q-EX-02-02.mov`
- `02-Expressions/02-Expressions-R-EX-02-03.mov`
- `03-Conditional/03-Conditional-Q-EX-03-01.mov`
- `03-Conditional/03-Conditional-R-EX-03-02.mov`
- `04-Functions/04-Functions-Q-EX-04-06.mov`
- `05-Iterations/05-Iterations-Q-EX-05-01.mov`
- `06-Strings/06-Strings-Q-EX-06-05.mov`
- `07-Files/07-Files-Q-EX-07-01.mov`
- `08-Lists/08-Lists-Q-EX.mov`
- `09-Dictionaries/09-Dictionaries-Q-EX.m4v`
- `10-Tuples/10-Tuples-Q-EX.mov`

Older install and later-chapter demo files from `py4e-media` are not copied.
Lecture videos are not copied.

## Naming convention

Still being decided. The December demonstration files currently keep the
names they had in `py4e-media`.

Keep the container suffix from the source export (`.m4v`, `.mp4`, `.mov`).

## Captions

The December demonstration videos already have published captions and
Whisper/Ollama sources copied from `py4e-media`. `media.yaml` lists those
twelve files. YouTube ids are blank because this is a new publish tree.

Source `media.env` in this folder before running `tv`.
