# YouTubeTranscriber

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Turns a YouTube video into a cleaned transcript and a topic timeline. Downloads audio with `yt-dlp`, transcribes locally with [OpenAI Whisper](https://github.com/openai/whisper), and sends the transcript to GPT-4o for cleanup and topic segmentation.

## Pipeline

```mermaid
flowchart LR
    U[YouTube URL] --> D[yt-dlp<br/>MP3 audio]
    D --> W[OpenAI Whisper<br/>local transcription]
    W --> C[GPT-4o<br/>cleaned transcript]
    W --> T[GPT-4o<br/>topic timeline]
```

## Output

If the downloaded audio or Whisper transcript for the same video title already exists in `transcripts/`, subsequent runs reuse it instead of redoing that step. If the GPT step fails, the Whisper files are preserved.

Files are saved under `transcripts/<video title>/` with a shared timestamp:

| File | Contents |
| --- | --- |
| `whisper_raw_<timestamp>.json` | Raw Whisper output with timestamps |
| `whisper_text_<timestamp>.txt` | Plain-text Whisper transcript |
| `gpt_transcript_<timestamp>.txt` | Cleaned, paragraphed transcript |
| `gpt_topics_<timestamp>.txt` | Topic timeline generated from timestamped segments |

The current prompts ask GPT-4o to write the cleaned transcript and topic timeline in Chinese.

## Quick start

Requires Python 3.10+, [FFmpeg](https://ffmpeg.org/), and an OpenAI API key.

```bash
git clone https://github.com/jasperbug/YouTubeTranscriber.git
cd YouTubeTranscriber
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env_ .env
```

On Windows, activate the environment with `.venv\Scripts\activate`. Install FFmpeg via `brew install ffmpeg` (macOS) or `sudo apt install ffmpeg` (Ubuntu/Debian).

Edit `.env`:

```dotenv
OPENAI_API_KEY=your_openai_api_key
WHISPER_MODEL=small
LANGUAGE=zh
```

| Variable | Description | Default |
| --- | --- | --- |
| `OPENAI_API_KEY` | API key used for the two GPT-4o requests | Required |
| `WHISPER_MODEL` | Whisper model size (`tiny`, `base`, `small`, `medium`, `large`) | `small` |
| `LANGUAGE` | Spoken language code (`zh`, `en`, `ja`, etc.) | `zh` |

## Usage

```bash
python yttr.py "https://www.youtube.com/watch?v=VIDEO_ID"
```

Whisper automatically uses Apple Silicon (MPS) or NVIDIA (CUDA) when available in your PyTorch installation, and falls back to CPU otherwise.

## Project layout

```text
yttr.py            CLI entry point (download, Whisper transcription, GPT-4o cleanup & topics)
requirements.txt   Python dependencies
.env_              Example environment file
LICENSE            MIT license
```

## Limitations

- Sends the full transcript to GPT-4o without chunking, so very long videos can exceed the context window.
- Only process videos you have the right to download and transcribe.

## Author

Built by [Jasper Tsai](https://github.com/jasperbug) ([LinkedIn](https://www.linkedin.com/in/jasper850903) · [j@aspertw.com](mailto:j@aspertw.com)).

## License

[MIT](LICENSE) © 2026 Jasper Tsai
