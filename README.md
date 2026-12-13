# PDF to Voice

Reads a PDF aloud, with a small desktop window or from the command line.

## How it works

- Text is extracted with PyPDF2
- Speech is produced offline with pyttsx3
- `gui.py` offers play, volume and speed controls; `test (3).py` is the command-line version

## Run it

```bash
pip install PyPDF2 pyttsx3
python gui.py
```
