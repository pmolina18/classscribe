# ClassScribe

macOS CLI that records system audio, transcribes it and writes study notes
(summary, outline, Mermaid diagram). User docs are in @README.md.

## Commands

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e . pytest ruff
ruff check classscribe tests
pytest -q
pytest -q tests/test_units.py -k duration   # a single group
```

Run ruff and pytest before calling a change done. CI runs on Python 3.11 and
3.12.

## Layout

| File | Role |
|------|------|
| `cli.py` | argparse commands, picks the transcription backend, prints errors |
| `config.py` | Settings: flags > env vars > `.classscribe.toml` > defaults |
| `recorder.py` | BlackHole capture through ffmpeg, duration parsing |
| `cloud_transcriber.py` | Groq Whisper backend (default) |
| `transcriber.py` | whisper.cpp backend, model download |
| `summarizer.py` | Prompts, LLM calls, Mermaid extraction |

Both transcription backends return the same dict: `{"txt", "srt", "vtt"}` paths.

## Rules

- No runtime dependencies. HTTP is plain `urllib`; `pyproject.toml` keeps
  `dependencies = []`. pytest and ruff are dev-only.
- Tests use no network, no audio and no real ffmpeg. Monkeypatch
  `subprocess.run` and `shutil.which`, as in `tests/test_cloud_upload.py`.
- Expected failures raise `RecordError`, `TranscribeError` or `SummaryError`,
  with a message that says how to fix it. `cli.main` turns them into exit code 1.
- Never print or log the API key. `classscribe config` only says if it is set.
- Prompts must keep the "do not invent facts" and "same language as the
  transcript" instructions.
- Code, comments and docs are in English.

## Easy to miss

- `VALID_DIAGRAM_TYPES` exists in both `config.py` and `summarizer.py`. Change
  both; a test checks they match.
- A new setting touches `Config`, `effective()`, `load_config()`,
  `.classscribe.toml.example` and the README table, plus `cli.py` if it has a flag.
- The version is in both `pyproject.toml` and `classscribe/__init__.py`.
- Keep the custom `User-Agent` header: Cloudflare blocks urllib's default one
  in front of Groq (403, code 1010).
- The Groq transcription backend reuses `llm_base_url`, so pointing the LLM at
  Ollama breaks it unless the provider is `local`.
- Do not add `ClassScribe/` to `.gitignore`: on case-insensitive macOS it also
  ignores the source package.

## Do not run unprompted

`record` and `pipeline` need a Mac with BlackHole. `transcribe`, `summarize` and
`diagram` send data to Groq by default. `setup` downloads about 1.5 GB.
