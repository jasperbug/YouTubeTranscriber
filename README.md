# YouTubeTranscriber

YouTubeTranscriber turns a YouTube video into a readable transcript and a timeline of the topics discussed. It downloads the audio with yt-dlp, transcribes it locally with [OpenAI Whisper](https://github.com/openai/whisper), and then sends the transcript to GPT-4o for cleanup and topic detection.

```text
YouTube URL -> yt-dlp (MP3 audio) -> Whisper (local transcription)
                                        |-> GPT-4o -> cleaned transcript
                                        '-> GPT-4o -> topic timeline
```

## Output

If the source audio is still in `transcripts/`, the script reuses it instead of downloading it again.

Files are saved in `transcripts/<video title>/`, with a shared timestamp in each filename:

| File | Contents |
| --- | --- |
| `whisper_raw_<timestamp>.json` | Original Whisper output |
| `whisper_text_<timestamp>.txt` | Plain-text Whisper transcript |
| `gpt_transcript_<timestamp>.txt` | Transcript cleaned up and divided into paragraphs |
| `gpt_topics_<timestamp>.txt` | Topic timeline generated from the timestamped transcript |

The current prompts ask GPT to write the cleanup and topic timeline in Chinese. If a later run uses the same video title, the script reuses the saved Whisper transcription. If the GPT step fails, the Whisper files are kept.

## Setup

You need Python, [FFmpeg](https://ffmpeg.org/), and an OpenAI API key.

```bash
git clone https://github.com/jasperbug/YouTubeTranscriber.git
cd YouTubeTranscriber
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env_ .env
```

On Windows, activate the environment with `.venv\Scripts\activate`.

Install FFmpeg with `brew install ffmpeg` on macOS or `sudo apt install ffmpeg` on Ubuntu/Debian.

Open `.env` and fill in your API key:

```dotenv
OPENAI_API_KEY=your_openai_api_key
WHISPER_MODEL=small
LANGUAGE=zh
```

| Variable | Description | Default |
| --- | --- | --- |
| `OPENAI_API_KEY` | Key used for the two GPT-4o requests | Required |
| `WHISPER_MODEL` | Whisper model size, such as `tiny`, `base`, `small`, `medium`, or `large` | `small` |
| `LANGUAGE` | Spoken language for transcription, such as `zh`, `en`, or `ja` | `zh` |

## Usage

```bash
python yttr.py "https://www.youtube.com/watch?v=VIDEO_ID"
```

Whisper uses an Apple GPU (MPS) or an NVIDIA GPU (CUDA) when available and otherwise runs on CPU. The installed PyTorch build needs to support the GPU you want to use.

## Limitations

- The script sends the full transcript to GPT-4o without splitting it into chunks, so long videos can exceed the model's context limit.
- Only process videos you have the right to download and transcribe.

## License

This project is licensed under the [MIT License](LICENSE).

## Contact

Open an issue in this repository, or email [j@aspertw.com](mailto:j@aspertw.com).
