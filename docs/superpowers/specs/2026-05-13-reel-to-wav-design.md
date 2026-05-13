# reel-to-wav — v1 Design

**Date:** 2026-05-13
**Status:** Draft (pending spec review + user approval)
**Author:** brainstormed with the user
**Project root:** `reel-to-wav/`

---

## 1. Goal

A small command-line tool that takes an Instagram Reel URL as input and writes a `.wav` of the Reel's audio to `~/Downloads`. Optimized for paste-and-go ergonomics: one argument, predictable output path, quiet by default, clear errors on failure.

## 2. Non-goals (v1)

- Supporting non-Instagram URLs (use `yt-dlp` directly for that).
- Video output, thumbnails, captions, or metadata sidecars.
- Stdin / pipe input (no `-` argument).
- Retries, batch mode, or playlist handling.
- A configuration file. All config flows through one CLI flag and one env var.
- Auto-updating `yt-dlp`. We preflight existence only; user maintains versions.
- Custom WAV format flags. We accept whatever `yt-dlp -x --audio-format wav` produces.
- Cross-platform packaging. macOS + zsh/bash is the only supported environment in v1.

## 3. Approach summary

A **thin bash wrapper** around `yt-dlp` (which internally invokes `ffmpeg` for the WAV extraction). Both tools are external dependencies the user installs separately via Homebrew. The wrapper adds:

1. CLI argument parsing.
2. Preflight dependency check.
3. URL validation (Instagram Reel pattern only).
4. Output-path computation with collision suffixing.
5. Quiet-by-default invocation with a `--verbose` escape hatch.
6. Cookies support for non-public Reels.
7. Normalized exit codes and one-line stderr error messages with actionable hints.

This was chosen over (a) a two-step `yt-dlp` + explicit `ffmpeg` pipeline and (b) a Python CLI, because the single-command path covers every decision in this spec with the least code.

## 4. Project layout

```
reel-to-wav/
├── reel-to-wav                              # the executable bash script (chmod +x, no extension)
├── README.md                                # install + usage
├── .gitignore                               # ignores *.wav, .DS_Store
├── docs/
│   └── superpowers/
│       └── specs/
│           └── 2026-05-13-reel-to-wav-design.md
└── tests/
    ├── test_url_validation.sh               # offline shell-level test of the URL parser
    └── manual.md                            # human checklist for IG-network behavior
```

- The folder **is** a git repository (`main` branch, initialized at creation).
- Installation is documented two ways in README:
  1. Add `reel-to-wav/` to `$PATH`, or
  2. Symlink the script into `~/bin` or `/usr/local/bin`.
- No `Makefile`, no installer, no submodules.

## 5. CLI surface

### 5.1 Usage

```text
reel-to-wav [--cookies <path>] [--verbose] <instagram-reel-url>
reel-to-wav --help
reel-to-wav --version
```

### 5.2 Positional argument

- Exactly one positional argument is required: a string that must match the Instagram Reel URL pattern in §6.3.
- Zero or 2+ positional arguments → usage error (exit `2`).

### 5.3 Flags

| flag                  | meaning                                                                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `--cookies <path>`    | Netscape-format cookies file passed to `yt-dlp`. Overrides `$REEL_TO_WAV_COOKIES`. If neither is set, the download is attempted without cookies. |
| `--verbose`           | Show full `yt-dlp` / `ffmpeg` output. Default is quiet (one start line, one success line, or one error line).                    |
| `--help`, `-h`        | Print usage and exit `0`.                                                                                                        |
| `--version`, `-V`     | Print version string `reel-to-wav 0.1.0` and exit `0`.                                                                            |

### 5.4 Environment variables

| var                       | meaning                                                                            |
| ------------------------- | ---------------------------------------------------------------------------------- |
| `REEL_TO_WAV_COOKIES`     | Default cookies file path. Used when `--cookies` is not provided. Optional.        |

### 5.5 Exit codes

| code | meaning                                                                       |
| ---- | ----------------------------------------------------------------------------- |
| 0    | success                                                                       |
| 1    | unexpected/unknown error                                                      |
| 2    | bad CLI usage                                                                 |
| 3    | missing dependency (`yt-dlp` or `ffmpeg` not on `$PATH`)                       |
| 4    | URL did not match the Instagram Reel pattern                                  |
| 5    | output path collision could not be resolved within 99 attempts                |
| 6    | `yt-dlp` returned `0` but no WAV was written                                  |
| 7    | `yt-dlp` failed (auth, network, extractor broken, etc.); its raw code is shown only in `--verbose` |
| 130  | interrupted by `SIGINT` (Ctrl-C); partial output deleted                       |

## 6. Behavior & data flow

End-to-end for a successful run of:

```bash
reel-to-wav 'https://www.instagram.com/reel/Cxyz123/'
```

### 6.1 Argument parsing

- Flags are accepted in any order before the positional URL.
- Resolve cookies path: `--cookies` value, else `$REEL_TO_WAV_COOKIES`, else unset.
- If a cookies path is resolved but the file does not exist or is not readable → error message + exit `2`.

### 6.2 Preflight

- `command -v yt-dlp` and `command -v ffmpeg` must both succeed.
- On failure, print: `reel-to-wav: missing dependency '<name>'. Install with: brew install yt-dlp ffmpeg` and exit `3`.

### 6.3 URL validation

- Regex: `^https?://(www\.)?instagram\.com/(reel|reels|p)/([A-Za-z0-9_-]+)/?(\?.*)?$`
- Captures the shortcode in group 3.
- On miss: `reel-to-wav: not an Instagram Reel URL: <url>` and exit `4`.

### 6.4 Output path

- Base: `${HOME}/Downloads/reel-<shortcode>.wav`.
- If base exists, try `reel-<shortcode> (2).wav`, `reel-<shortcode> (3).wav`, … up to `(99)`.
- If `(99)` is also taken: `reel-to-wav: too many existing files for shortcode <code> in ~/Downloads` and exit `5`.

### 6.5 Download

Single `yt-dlp` invocation:

```bash
yt-dlp \
  -x --audio-format wav \
  --no-playlist \
  ${COOKIES:+--cookies "$COOKIES"} \
  -o "$OUT_PATH" \
  -- "$URL"
```

Quiet mode (default) additionally passes `--quiet --no-warnings --no-progress` and captures stderr to a temp file for the hinting logic in §7.2.
Verbose mode omits those flags and lets `yt-dlp` stream directly to the terminal.

`--` is included before `$URL` to prevent any leading-dash URL from being misread as a flag. All variable expansions are quoted. `set -euo pipefail` is at the top of the script.

### 6.6 Verification

After `yt-dlp` exits 0, confirm `OUT_PATH` exists and is non-empty. If not → exit `6`.

### 6.7 Success

Print exactly one line to stdout:

```
Saved: /Users/felix/Downloads/reel-Cxyz123.wav
```

Exit `0`.

## 7. Error handling

### 7.1 General

- All error messages go to **stderr**, single line, prefixed with `reel-to-wav: `.
- The success message goes to **stdout**.
- Every failure exits with a code from §5.5.

### 7.2 Hinting on `yt-dlp` failure (quiet mode only)

After printing the generic line:

```
reel-to-wav: download failed (yt-dlp exit <N>). Re-run with --verbose for details.
```

Scan the captured stderr once and append **at most one** hint:

| pattern (case-insensitive)                            | hint                                                                                          |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| `login required` \| `rate-limit` \| `HTTP Error 401\|403` | `Hint: this Reel may require login. Try --cookies <path> or set $REEL_TO_WAV_COOKIES.`         |
| `Unsupported URL` \| `Unable to extract`               | `Hint: yt-dlp's Instagram extractor may be out of date. Try: brew upgrade yt-dlp`             |
| `HTTP Error 404` \| `does not exist`                   | `Hint: the Reel may be private, deleted, or geo-restricted.`                                  |

If no pattern matches, no hint is appended. The temp stderr file is deleted at the end of the run.

In `--verbose` mode the stderr stream is not intercepted; `yt-dlp`'s native output is the diagnostic.

### 7.3 Signal handling

- A `trap` on `INT TERM` deletes a partially-written output file (if it exists) and exits `130`.
- The temp stderr file is also removed by an `EXIT` trap regardless of exit code.

### 7.4 No retries

v1 does not retry on failure. Users re-run. This is intentional to keep failure modes legible.

## 8. Testing strategy

### 8.1 Automated

- `tests/test_url_validation.sh` — pure-shell test of the URL-validation function against a table of valid and invalid URLs. No network. Asserts the regex's pass/fail and the captured shortcode for valid inputs. Exits non-zero on any mismatch.
- Test cases include:
  - Valid: `reel/<code>`, `reels/<code>`, `p/<code>`, with and without `www.`, with and without trailing slash, with and without query string.
  - Invalid: TikTok URLs, YouTube URLs, malformed strings, empty string, URLs with embedded shell metacharacters.

### 8.2 Manual

- `tests/manual.md` — checklist run on first build and whenever `yt-dlp` is upgraded:
  - Public Reel URL → WAV produced in `~/Downloads`.
  - Bad URL → exit 4, expected message.
  - Missing dep simulation (`PATH=/usr/bin:/bin reel-to-wav ...`) → exit 3.
  - `--cookies <file>` → cookies forwarded; verify via a Reel that requires login.
  - `--verbose` → full `yt-dlp` output shown.
  - Ctrl-C mid-download → no leftover `.wav` in `~/Downloads`.

### 8.3 Not tested in v1

- The actual Instagram extractor against live URLs (too fragile to fake; covered by the manual checklist).
- Filesystem races on the collision-suffix loop (acceptable given single-user, single-process use case).

## 9. Implementation notes

- The script is bash (not zsh or POSIX sh) so we can rely on `[[ … ]]` matching, `${VAR:+expansion}`, and `BASH_REMATCH` for the regex capture.
- Shebang: `#!/usr/bin/env bash`.
- Header: `set -euo pipefail; IFS=$'\n\t'`.
- The script should be runnable directly (`./reel-to-wav <url>`) as well as via a `$PATH` install.
- Version string is hardcoded in the script (no separate version file in v1).

## 10. Open questions

None blocking v1. Possible v1.1 follow-ups (not in scope):

- `--retries N` if intermittent IG failures become annoying.
- `-o <path>` to override the default `~/Downloads/reel-<shortcode>.wav` location.
- `--format speech` shortcut for 16 kHz mono PCM (Whisper-friendly).
- Stdin (`-`) input mode for pasted-URL pipelines.

## 11. Acceptance criteria

v1 ships when all of the following are true:

1. `reel-to-wav <public-reel-url>` produces a playable `.wav` in `~/Downloads` with the documented filename, on a fresh checkout with `brew install yt-dlp ffmpeg`.
2. All §5.5 exit codes are reachable and observed in `tests/manual.md`.
3. `tests/test_url_validation.sh` passes with no network access.
4. README documents install, usage, env var, cookies workflow, and troubleshooting hints.
5. The script passes `shellcheck -s bash` with no warnings, or any warnings are documented and intentional.
