# AGENTS.md — Repository Guide for AI Agents

Welcome to **KZKT-DK** (`kzktdk`), the high-performance native Rust desktop toolkit and CLI for manga, comic, and manhwa translation, ported from [KZKT Android](https://github.com/kouzen-neo/kzkt).

This document serves as the single reference manual for autonomous AI agents working on this codebase.

---

## 1. Project Overview & Architecture

- **Language & Toolchain**: Rust (Edition 2024, Rust 1.85+).
- **Core Pipeline**:
  `Input (Image/Folder/CBZ/PDF)` → `YOLOv8 Bubble Detection (ONNX Runtime)` → `Adaptive Inpainting (Telea FMM)` → `LLM Translation (Gemini / OpenAI / Claude / Ollama)` → `Elliptical Typesetting (FontArc / ab_glyph)`.
- **GUI Backend**: Tauri bindings (`src/tauri.rs`) gated under `--features tauri`.

### Directory Layout

```
kzktdk/
├── src/
│   ├── main.rs              # Minimal CLI entrypoint (parse + dispatch)
│   ├── config.rs            # Single source of truth for ALL constants & URLs
│   ├── pipeline.rs          # Core translation orchestration & PageEvent callbacks
│   ├── editor.rs            # EditorSession & transactional EditPatch engine
│   ├── tauri.rs             # Tauri command wrappers (feature-gated)
│   ├── ocr.rs               # RapidOCR (PP-OCRv3 5-lang) & Tesseract integrations
│   ├── metadata.rs          # Project & PageEditData JSON schemas (.kedit.json)
│   ├── preparer.rs          # Reading order detection & freetext bounding
│   ├── typesetter.rs        # Elliptical line budget calculation & text rendering
│   ├── font.rs              # FontRegistry (~/.local/share/kzktdk/fonts)
│   ├── archive.rs           # CBZ, ZIP, EPUB, and PDF processing (Pdfium)
│   ├── cache.rs             # SQLite + blake3 translation cache
│   ├── cli/                 # Modular CLI subcommand handlers
│   │   ├── args.rs          # Clap CLI structs (Cli, TranslateArgs, MetadataCmd)
│   │   ├── translate.rs     # `kzktdk translate` handler
│   │   ├── detect.rs        # `kzktdk detect` handler
│   │   ├── metadata.rs      # `kzktdk metadata` (export/render/edit/preview/show/pack/watch)
│   │   ├── font.rs          # `kzktdk font` registry commands
│   │   ├── decrypt.rs       # `kzktdk decrypt-model` command
│   │   └── util.rs          # File resolution (find_file_in_candidates) & helpers
│   ├── model/
│   │   ├── yolo.rs          # ONNX YOLOv8 runtime, single forward pass + multi-scale decode
│   │   └── decrypt.rs       # Model AES/XOR decryptor for kzkt.dat -> kzkt.onnx
│   ├── inpaint/
│   │   └── mod.rs           # Telea inpainting, luminance thresholds (ITU-R BT.601)
│   └── translation/
│       └── mod.rs           # LLM client (Gemini/OpenAI/Claude) with OnceLock connection pool
├── tests/
│   ├── cli_contract.rs      # Hermetic CLI contract and stream tests
│   └── tauri_batch.rs       # Tauri batch translation & error recovery tests
├── models/
│   ├── kzkt.dat             # Encrypted YOLO model (distributed)
│   └── kzkt.onnx            # Decrypted ONNX model (auto-generated if missing)
├── fonts/                   # Default embedded/bundled fonts (Komika Axis, KosugiMaru)
├── install.sh / install.ps1 # One-liner standalone installers (Linux/macOS/Windows)
└── uninstall.sh / uninstall.ps1 # Clean removal scripts
```

---

## 2. Critical Invariants & Rules for AI Agents

### 🚫 Anti-Pattern Rules (Must Obey)

1. **No Runtime Panics**:
   - Zero `unwrap()` or `expect()` on runtime paths.
   - All errors must bubble up via `Result<T, anyhow::Error>` or `context(...)`.
   - Invariant exceptions are only allowed in `#[cfg(test)]` or with documented `// OK:`.

2. **No Magic Numbers**:
   - Centralize all constants (endpoints, timeouts, thresholds, default models/fonts) in `src/config.rs`.
   - Centralize image processing luminance values in `src/inpaint/mod.rs` (`LUM_R`, `LUM_G`, `LUM_B`, `rgb_to_lum_*`).

3. **No Redundant ONNX Passes**:
   - In `src/model/yolo.rs`, bubble detection must execute `session.run` **once** per image via `forward()`, then decode using `decode_detections()`. Never execute multiple `session.run` passes for the same frame.

4. **Connection Pooling**:
   - HTTP clients in `src/translation/mod.rs` must use the shared `OnceLock<reqwest::Client>` pool. Do not instantiate `reqwest::Client::new()` per translation request.

5. **Portable Path Resolution**:
   - Never assume relative paths exist only in the working directory. Always route asset lookups through `find_file_in_candidates` in `src/cli/util.rs` (which scans current dir, exe parent, `~/.local/share/kzktdk/`, and `%LOCALAPPDATA%\kzktdk`).

6. **Clean Machine-Readable Output**:
   - When `--format json` or `--quiet` is enabled, `stdout` must receive pure, unpolluted JSON/JSONL. All logging, progress indicators, and diagnostics must route to `stderr` via `tinfo!` or `eprintln!`.

7. **Documentation Language**:
   - All markdown documents (`README.md`, `DOCUMENTATION.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, etc.) must remain **100% in English**. Do not mix languages in documentation.

---

## 3. Verification & Testing Commands

Before submitting any code changes, agents must run and pass all of the following:

```bash
# 1. Format check
cargo fmt --check

# 2. Strict linter audit (must be 0 warnings)
cargo clippy --all-targets --features tauri -- -D warnings

# 3. Comprehensive test suite (43/43 tests must pass)
cargo test --all-targets --features tauri
```

---

## 4. Operational Environment & Guidelines

- **Disk Space Management**: The developer's disk partition may operate at high capacity. Always clean up temporary directories (`/tmp/...`) and test artifacts when testing large batches or video/image files.
- **Git Commit Discipline**:
  - Write concise, conventional commit messages: `feat: ...`, `fix: ...`, `refactor: ...`, `perf: ...`, `docs: ...`.
  - Do not commit scratch files, binaries, or `AGENTS.md` unless explicitly requested by the user.
