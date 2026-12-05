# audio_splitter

Offline Gleam tool that takes a long dialogue mp3 + its transcript, and splits
it into per-turn mp3 clips with an ETF (OTP External Term Format) manifest.
Uses whisper_cpp word timestamps + **trigram anchor alignment** — accurate even
when whisper hallucinates text (timestamps come from audio, not text quality).

Generic: works with any `D:`/`P:` speaker-prefix dialogue transcript format.
No dependency on speak_engl or any other domain.

## Requirements

- **ffmpeg** on `PATH` (`brew install ffmpeg`)
- **whisper model** at `~/.cache/whisper/ggml-tiny.bin` (or set `SPEAK_ENGL_WHISPER_MODEL`)
- **Gleam 1.18+** and **Erlang/OTP 28/29**

```sh
mkdir -p ~/.cache/whisper
curl -L -o ~/.cache/whisper/ggml-tiny.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-tiny.bin
```

## Usage

```sh
# Single dialogue
gleam run -m audio_splitter /path/to/dialogue.mp3 /path/to/transcript.txt /path/to/output_dir

# Example
gleam run -m audio_splitter data/GAS0001.mp3 data/GAS0001.txt out/GAS0001
```

### Batch all dialogues (single VM)

```sh
# whisper model loads ONCE and stays cached for ALL dialogues (~5.5h for 272 on CPU)
gleam run -m audio_splitter/batch /path/to/assets_dir

# Expected directory layout:
#   assets_dir/audio/*.mp3          — input mp3s
#   assets_dir/transcripts/*.txt    — D:/P: transcripts (UTF-8, UTF-16 LE/BE all supported)
#   assets_dir/split/<dialogue_id>/ — output (one manifest + per-turn mp3 per dialogue)
```

The batch runner skips any dialogue that already has a `manifest.etf` in its split
output directory, so it's safe to re-run — it picks up where it left off.

#### Shell loop (fallback — slower, whisper reloads per dialogue)

```sh
for mp3 in data/audio/*.mp3; do
  id=$(basename "$mp3" .mp3)
  txt="data/transcripts/${id}.txt"
  if [ -f "$txt" ]; then
    echo "=== $id ==="
    gleam run -m audio_splitter "$mp3" "$txt" "out/$id"
  fi
done
```

## Output

```
out/GAS0001/
├── turn_0000.mp3      # ffmpeg -ss -t lossless frame extraction
├── turn_0001.mp3
├── ...
└── manifest.etf       # OTP External Term Format binary (term_to_binary)
```

manifest.etf is a single `term_to_binary` blob of the `Manifest` container type.
Every field — `SpeakerLabel` variant, `Float` precision, `Confidence` tag — is
preserved intact; no JSON codec, no string downgrades. Read it back with
`erlang:binary_to_term/1`:

```gleam
import gleam/dynamic/decode as decode

let bits = ... // file_io.read_binary("manifest.etf")
case decode.run(bits, decode.any) {
  Ok(term) -> // term is the full Manifest container
  Error(_) -> // decode failed
}
```

## How alignment works (trigram anchor matching)

Each boundary between transcript turns is a 3-word anchor from the tail of
the previous turn and a 3-word anchor from the head of the next turn. We
combine them into a 6-word search target and slide it through whisper's
timestamped word stream, scoring each position with exact/prefix/fuzzy
matching. This gives a precise boundary timestamp even when whisper
mishears words — timestamps come from audio analysis, not text quality.

See [docs/ALIGNMENT_ALGORITHM.md](docs/ALIGNMENT_ALGORITHM.md) for details.

## Algorithm pipeline

1. **ffmpeg decode** — mp3 → f32le PCM (16kHz mono)
2. **whisper_cpp transcribe** — with `word_timestamps: true`
3. **transcript_parser** — parse `D:`/`P:` format, merge continuation lines
4. **anchor_extractor** — extract 3-word boundary anchors from each turn pair
5. **trigram_alignment** — slide combined 6-word anchors through whisper's
   word stream in a ±5% window, score each position (exact / prefix / fuzzy
   match), return timestamp + Confidence
6. **enforce_monotonic** — append 0.0 and audio_duration edges, enforce
   non-decreasing order with 0.01s minimum gap (handles whisper coarse
   time resolution for rapid-fire exchanges)
7. **clamp_aligned_to_duration** — ensure no turn extends past audio end;
   **guarantees transcript turn count == split count** (never drops turns)
8. **ffmpeg split** — `-ss start -t duration` per turn (lossless, instant)
9. **manifest.etf** — whole `Manifest` container serialised via `term_to_binary`

## Confidence levels

| Level | Meaning | Reliability |
|-------|---------|-------------|
| Exact | Turn[0] only (start=0.0 is always known) | 100% |
| Fuzzy | Trigram match scored ≥1.5 with exact/prefix/fuzzy word matching | ~95% |
| Fallback | Trigram failed — proportional interpolation via whisper_index ratio | ~80% |

**Real results**: GAS0001 (75 turns) — 1 Exact, 70 Fuzzy, 4 Fallback.
CAR0001 (121 turns) — 1 Exact, 118 Fuzzy, 2 Fallback.

## Architecture

All code lives under a single top-level module `audio_splitter` (no namespace pollution):

```
src/
└── audio_splitter.gleam              # Main module: single-dialogue CLI + flat pipeline
└── audio_splitter/
    ├── batch.gleam                    # Batch CLI — single VM, whisper cached, UTF-16 aware
    ├── dialogue_types.gleam           # Generic Turn/Role
    ├── transcript_parser.gleam        # D:/P: format parser
    ├── shell.gleam                    # @external erlang:os:cmd (single source of truth)
    ├── file_io.gleam                  # @external erlang:file:* (single source of truth)
    ├── whisper_driver.gleam           # Opaque WhisperModel, word-timestamp decode
    ├── word_matcher.gleam             # Tokenize + exact/prefix/fuzzy per-word matching
    ├── anchor_extractor.gleam         # Extract 3-word boundary anchors + proportional expected whisper_index
    ├── trigram_alignment.gleam        # Slide 6-word anchor through whisper stream, score positions
    ├── aligner.gleam                  # Pipeline orchestrator — extract → match → enforce monotonic
    ├── splitter.gleam                 # ffmpeg extraction
    └── manifest.gleam                 # ETF manifest writer (term_to_binary)
```

Module names: `audio_splitter`, `audio_splitter.batch`, `audio_splitter.aligner`, etc.
Consumers `import audio_splitter.aligner`, no conflicts with any other hex package.

## Transcript encoding support

Transcripts are read as raw bytes and decoded via a pure-Gleam BOM-aware decoder in
`audio_splitter.batch` (one safe BEAM @external: `erlang:binary_to_list`). All common
encodings work without any hand-written Erlang:

| BOM bytes | Encoding | Decoder action |
|-----------|----------|----------------|
| `255, 254` | UTF-16 LE | Pair bytes as `lo + hi * 256` → codepoints |
| `254, 255` | UTF-16 BE | Pair bytes as `hi * 256 + lo` → codepoints |
| `239, 187, 191` | UTF-8 BOM | Strip BOM, use `bit_array.to_string` |
| None | Plain UTF-8 | Use `bit_array.to_string`, fall back to Latin-1 |

The single-dialogue CLI (`alignment.gleam`) uses `file_io.read_text` which assumes
UTF-8. For UTF-16 transcripts, either pre-convert with `iconv` or use `gleam run -m audio_splitter/batch`.

## Gleam patterns enforced

- **Opaque types** hide FFI handles (`pub opaque type WhisperModel`)
- **Single @external boundary** — `shell.gleam` has `os_cmd`, `file_io.gleam` has file externals
- **`use x <- result.try(...)`** flattens Result chains — no nested callbacks
- **Typed error propagation** — every fallible function returns `Result(value, error)`
- **Zero compiler warnings** on build
- **Qualified imports everywhere** — no wildcard imports

## Build commands

```sh
gleam build                                # compile (zero warnings expected)
gleam run -m audio_splitter <mp3> <txt> <out>   # single dialogue CLI
gleam run -m audio_splitter/batch <assets_dir>            # batch CLI (single VM, whisper cached)
gleam test                                 # run tests
gleam build --warnings-as-errors           # CI gate
gleam export hex-tarball                   # prepare hex package
gleam publish                              # publish to hex.pm
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `gleam_stdlib` | Standard library |
| `gleam_erlang` | Erlang interop (atom, charlist, lists:seq) |
| `gleam_regexp` | regex-based tokenization + normalization (by lpil) |
| `edit_distance` | Pure-Gleam levenshtein for fuzzy matching (v3.0.1) |
| `whisper_cpp` | whisper.cpp speech-to-text NIF (>= 0.5.0) |
| `gleeunit` | Test framework (dev only) |

## Version history

- **v2.0.3** — Maintenance cleanup + formatting:
  - Removed now-unused `gleam_json` dependency (the ETF migration made it dead weight).
  - Applied `gleam format` to all source and test modules.
- **v2.0.1** — ETF manifest migration:
  - Replaced hand-written JSON codec (gleam/json) with `erlang:term_to_binary`.
    The whole `Manifest` container serialises in one call; `SpeakerLabel`,
    `Float` precision, and `Confidence` tags preserved intact — no codec layer.
  - Added `file_io.write_binary` for BitArray output.
  - New output file: `manifest.etf` (OTP External Term Format).
- **v2.0.0** — Breaking type refactor:
  - `Role { Doctor Patient }` → `SpeakerA`, `SpeakerB` (generic positions)
    plus `Doctor = SpeakerA`, `Patient = SpeakerB` domain aliases and
    `SpeakerLabel` sum type wrapping them.
  - `Turn.role` → `Turn.speaker_label`; `role_letter` → `label_letter`.
  - Allows reuse in any two-way dialogue domain, not just medical English.
- **v1.2.1** — Added `--limit N` flag to batch CLI to cap dialogue count per run.
- **v1.2.0** — Broke single-module consolidation into the 12-module layout, plus
  batch CLI and UTF-16 LE/BE transcript decoder.
- **v1.1.0** — Major upgrade (trigram + batch + UTF-16):
  - Replaced old proportional + silence-gap algorithm with trigram anchor matching.
    Each boundary verified by sliding 3-word tail + 3-word head anchor through
    whisper's word stream. Guaranteed transcript turn count == split count.
    Added `word_matcher`, `anchor_extractor`, `trigram_alignment` modules.
  - New `batch.gleam` CLI — processes all dialogues in one BEAM VM. Whisper
    model loads once and stays cached for the entire batch (~5.5h for 272
    dialogues on CPU). Skips dialogues that already have `manifest.json`.
  - Pure-Gleam UTF-16 BOM-aware transcript decoder (UTF-16 LE/BE, UTF-8 BOM,
    plain UTF-8 all supported). Single safe BEAM @external (`erlang:binary_to_list`).
    No hand-written Erlang code.
  - Fixed `file_exists` helper (was always returning `True`).
  - Added `edit_distance` + `gleam_regexp` deps.
- **v1.0.0** — Initial release: ffmpeg decode, whisper transcribe,
  proportional + silence-gap alignment, per-turn mp3 split, JSON manifest.
