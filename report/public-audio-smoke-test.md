# Public audio smoke test

- Purpose: verify the STT API and local audio-upload path only.
- Source: [OpenAI Whisper public test audio](https://github.com/openai/whisper/raw/main/tests/jfk.flac).
- This is external English audio, not the student's voice, demo, or evaluation set.
- Model: `gpt-4o-transcribe`.
- Result: request succeeded.

Transcript:

> And so, my fellow Americans: ask not what your country can do for you—ask what you can do for your country.

This result must not be counted as one of the student's 22 Vietnamese end-to-end evaluation questions. The audio file and API key are not committed.
