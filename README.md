# Whisper SRT Generator

Generate clean, well-timed `.srt` subtitle files from any audio file using
[stable-whisper](https://github.com/jianfch/stable-ts) — a wrapper around
OpenAI Whisper with more accurate, stable word/segment timestamps.

Designed to run end-to-end in Google Colab: upload an audio file, transcribe
it, and download a ready-to-use SRT subtitle file.

## Features

- Converts any audio format to 16kHz mono WAV via `ffmpeg`
- Transcribes using `stable-whisper` for improved timestamp accuracy
- Formats captions with configurable rules:
  - Max characters per line (default: 32)
  - Max lines per caption (default: 2)
  - Minimum caption duration (default: 0.75s)
  - No overlapping timestamps between captions
- Outputs a standard `.srt` file, ready for YouTube, Premiere, CapCut, etc.

## Usage

1. Open `Transcribe.ipynb` in [Google Colab](https://colab.research.google.com/).
2. (Recommended) Switch the runtime to GPU: `Runtime > Change runtime type > GPU`.
3. Run the cells in order:
   - **Block 1** — installs `ffmpeg`, `openai-whisper`, and `stable-ts`
   - **Block 2** — upload your audio file and convert it to WAV
   - **Block 3** — run transcription (configure model size & language)
   - **Block 4** — generate and download the formatted `.srt` file

## Configuration

| Variable     | Location | Description                                  | Default |
|--------------|----------|-----------------------------------------------|---------|
| `MODEL_SIZE` | Block 3  | Whisper model: `base`, `small`, `medium`, ... | `small` |
| `LANG`       | Block 3  | Language code, or `None` for auto-detect      | `en`    |
| `MAX_CHARS`  | Block 4  | Max characters per subtitle line              | `32`    |
| `MAX_LINES`  | Block 4  | Max lines per caption block                   | `2`     |
| `MIN_DUR`    | Block 4  | Minimum caption duration (seconds)            | `0.75`  |
| `GAP`        | Block 4  | Minimum gap between captions (seconds)        | `0.02`  |

## Requirements

- Python 3.10+
- `ffmpeg`
- `openai-whisper`
- `stable-ts`

## Known Limitations

- Currently designed for Google Colab (uses `google.colab.files` for
  upload/download); a local-file fallback is planned.
- Caption timing within a single Whisper segment is split evenly across
  wrapped lines rather than using true word-level timestamps.
- Larger models (`medium`, `large`) on CPU will be slow — GPU runtime
  recommended for longer audio files.

## Roadmap

- [ ] Add local (non-Colab) input/output support
- [ ] Use word-level timestamps for more accurate caption splitting
- [ ] Pin dependency versions for reproducibility
- [ ] Add error handling for failed audio conversion

