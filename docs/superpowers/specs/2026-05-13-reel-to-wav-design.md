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
| `--verbose`           | Show full `yt-dlp` / `ffmpeg` output. Default is quiet: exactly one success line on stdout, or one error line (plus optional one-line hint) on stderr.                    |
| `--help`, `-h`        | Print usage and exit `0`.                                                                                                        |
| `--version`, `-V`     | Print version string `reel-to-wav 0.1.0` and exit `0`.                                                                            |

### 5.4 Environment variables

| var                       | meaning                                                                            |
| ------------------------- | ---------------------------------------------------------------------------------- |
| `REEL_TO_WAV_COOKIES`     | Default cookies file path. Used when `--cookies` is not provided. Optional.        |

### 5.5 Exit codes

| code | meaning                                                                       | trigger path (where in §6 / §7 this is emitted)                                       |
| ---- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| 0    | success                                                                       | §6.7 after verification passes                                                        |
| 1    | uncaught shell error                                                          | `set -e` / `ERR` trap fires for any unanticipated failure (disk full, permission denied on `~/Downloads`, mv/rm failure during collision-suffix loop, etc.). Triggered exclusively via the trap — code paths that have a more specific exit code use that one instead. |
| 2    | bad CLI usage                                                                 | §6.1: zero or 2+ positionals; unknown flag; flag-shaped token appearing after the positional URL; cookies path resolved but file missing or unreadable |
| 3    | missing dependency (`yt-dlp` or `ffmpeg` not on `$PATH`)                       | §6.2 preflight                                                                       |
| 4    | URL did not match the Instagram Reel pattern                                  | §6.3 validation                                                                       |
| 5    | output path collision could not be resolved within 99 attempts                | §6.4 collision loop exhaustion                                                        |
| 6    | `yt-dlp` returned `0` but no WAV was written                                  | §6.6 verification failure                                                             |
| 7    | `yt-dlp` failed (auth, network, extractor broken, etc.); its raw code is shown only in `--verbose` | §6.5: any non-zero exit from `yt-dlp`                                                  |
| 130  | interrupted by `SIGINT` (Ctrl-C); partial output deleted                       | §7.3 signal trap                                                                      |

## 6. Behavior & data flow

End-to-end for a successful run of:

```bash
reel-to-wav 'https://www.instagram.com/reel/Cxyz123/'
```

### 6.1 Argument parsing

- Flags are accepted in any order **before** the positional URL.
- Once the positional URL has been consumed, any subsequent token that begins with `-` (other than a bare `-`, which is invalid in v1) is a usage error: `reel-to-wav: unexpected argument after URL: <token>` and exit `2`.
- An unknown flag before the URL (e.g., `--foo`) is a usage error: `reel-to-wav: unknown flag: <flag>` followed by the usage line, and exit `2`.
- Zero or 2+ positional arguments → `reel-to-wav: expected exactly one Instagram Reel URL` followed by the usage line, and exit `2`.
- Resolve cookies path: `--cookies` value, else `$REEL_TO_WAV_COOKIES`, else unset.
- If a cookies path is resolved but the file does not exist or is not readable:
  `reel-to-wav: cookies file not found or unreadable: <path>` and exit `2`.

### 6.2 Preflight

- `command -v yt-dlp` and `command -v ffmpeg` must both succeed.
- On failure, print: `reel-to-wav: missing dependency '<name>'. Install with: brew install yt-dlp ffmpeg` and exit `3`.

### 6.3 URL validation

- Regex: `^https?://(www\.)?instagram\.com/(reel|reels|p)/([A-Za-z0-9_-]+)/?(\?.*)?$`
- Captures the shortcode in group 3.
- The `/p/` path is accepted because Instagram frequently shares Reels under both `/reel/<code>` and `/p/<code>` URLs, and `yt-dlp` handles both. If the URL points to a `/p/` post that does not actually contain Reel-style video, the resulting failure surfaces as exit `7` (yt-dlp error), not exit `4`. This is intentional: we validate URL **shape**, not content.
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

After `yt-dlp` exits 0, confirm `OUT_PATH` exists and is a non-empty regular file. If not:
`reel-to-wav: yt-dlp reported success but no WAV was written to <OUT_PATH>` and exit `6`.

Any cleanup of `OUT_PATH` on this failure path is handled by the `EXIT` trap (§7.3), which deletes `OUT_PATH` whenever the script exits before reaching §6.7, regardless of file size.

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

Scan the captured stderr once with `grep -E -i -m 1` against each pattern in the table below, in order, and append **at most one** hint (the first pattern that matches wins; subsequent patterns are not tried).

The pattern column is a single extended regular expression. The literal pipe `|` inside that regex is the alternation operator.

| order | extended regex (case-insensitive)                                   | hint                                                                                          |
| ----- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| 1     | `login required\|rate.?limit\|HTTP Error (401\|403)`                  | `Hint: this Reel may require login. Try --cookies <path> or set $REEL_TO_WAV_COOKIES.`         |
| 2     | `Unsupported URL\|Unable to extract`                                  | `Hint: yt-dlp's Instagram extractor may be out of date. Try: brew upgrade yt-dlp`             |
| 3     | `HTTP Error 404\|does not exist`                                      | `Hint: the Reel may be private, deleted, or geo-restricted.`                                  |

If no pattern matches, no hint is appended.

**Temp file mechanism.** The captured stderr lives in a file created via `mktemp -t reel-to-wav.XXXXXX`. The path is stored in a script-local variable. An `EXIT` trap (§7.3) unconditionally removes this file regardless of exit code.

In `--verbose` mode the stderr stream is not intercepted; `yt-dlp`'s native output is the diagnostic, and no temp file is created.

### 7.3 Traps & partial-file cleanup

The script installs three traps:

1. **`ERR` trap** — fires on any uncaught non-zero command under `set -e`. Prints `reel-to-wav: unexpected error at line <LINENO>` to stderr and exits `1`. This is the *only* path to exit code `1`; deliberate error paths in §6 / §7 use their own codes and `return` / `exit` directly without tripping the `ERR` trap.
2. **`INT TERM` trap** — prints `reel-to-wav: interrupted` to stderr and exits `130`. Cleanup of any partial output is delegated to the `EXIT` trap below so there is exactly one cleanup site.
3. **`EXIT` trap** — runs on every exit, regardless of code:
   - If `OUT_PATH` is set and refers to an existing path, *and* the script did not reach the §6.7 success block, delete it. Otherwise leave it. This covers SIGINT, `yt-dlp` failure (exit 7), verification failure (exit 6), and any `ERR`-trap exit.
   - If the temp stderr file (§7.2) variable is set and the file exists, delete it.

Both cleanup branches must tolerate either variable being **unset** (the script runs under `set -u`, so the trap uses `${OUT_PATH:-}` / `${YTDLP_STDERR:-}` and a defensive `[[ -n "$VAR" && -e "$VAR" ]]` guard).

`OUT_PATH` and `YTDLP_STDERR` are initialized to the empty string at the top of the script so the trap is safe even if it fires before §6.4 / §7.2 set them.

A simple `SCRIPT_SUCCEEDED=0` flag (also initialized at the top) is flipped to `1` only at the start of §6.7 so the `EXIT` trap can distinguish success from any failure.

### 7.4 No retries

v1 does not retry on failure. Users re-run. This is intentional to keep failure modes legible.

## 8. Testing strategy

### 8.1 Automated

- `tests/test_url_validation.sh` — pure-shell test of the URL-validation function against a table of valid and invalid URLs. No network. Asserts the regex's pass/fail and the captured shortcode for valid inputs. Exits non-zero on any mismatch.
- Test cases include:
  - Valid: `reel/<code>`, `reels/<code>`, `p/<code>`, with and without `www.`, with and without trailing slash, with and without query string.
  - Invalid: TikTok URLs, YouTube URLs, malformed strings, empty string, URLs with embedded shell metacharacters.

### 8.2 Manual

`tests/manual.md` is a checklist run on first build and whenever `yt-dlp` is upgraded. It covers every exit code in §5.5:

| # | scenario                                                                                              | expected exit | expected behavior                                                                                   |
| - | ----------------------------------------------------------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------- |
| 1 | Public Reel URL                                                                                        | 0             | WAV produced at `~/Downloads/reel-<shortcode>.wav`; success line on stdout                          |
| 2 | Trigger `ERR` trap (e.g., run with `~/Downloads` removed or read-only)                                 | 1             | `reel-to-wav: unexpected error at line <N>` on stderr                                                |
| 3 | No args / two args / unknown flag / flag after URL / cookies path that doesn't exist                   | 2             | matching stderr message from §6.1 + usage line                                                       |
| 4 | Missing dep simulation: `PATH=/usr/bin:/bin reel-to-wav <url>`                                         | 3             | `reel-to-wav: missing dependency '<name>'. Install with: brew install yt-dlp ffmpeg`                  |
| 5 | Bad URL (TikTok URL, empty string, malformed)                                                          | 4             | `reel-to-wav: not an Instagram Reel URL: <url>`                                                      |
| 6 | Force collision overflow: pre-create `reel-<shortcode>.wav` through `reel-<shortcode> (99).wav`        | 5             | `reel-to-wav: too many existing files for shortcode <code> in ~/Downloads`                            |
| 7 | Force verification failure: replace `yt-dlp` on `PATH` with a stub that exits 0 but writes nothing     | 6             | `reel-to-wav: yt-dlp reported success but no WAV was written to <OUT_PATH>`                          |
| 8 | Real `yt-dlp` failure: known-bad Reel URL (private/deleted), or replace `yt-dlp` with a stub `exit 1`  | 7             | generic failure line + one hint when stderr matches §7.2; in `--verbose` mode, full output shown    |
| 9 | Ctrl-C mid-download                                                                                    | 130           | `reel-to-wav: interrupted` on stderr; no leftover `.wav` in `~/Downloads`                            |
| 10 | `--cookies <file>`                                                                                    | 0             | `yt-dlp` invocation includes `--cookies <file>` (verify with `--verbose`)                            |
| 11 | `--verbose`                                                                                            | 0             | Full `yt-dlp` output visible on stderr/stdout                                                        |

### 8.3 Not tested in v1

- The actual Instagram extractor against live URLs (too fragile to fake; covered by the manual checklist).
- Filesystem races on the collision-suffix loop (acceptable given single-user, single-process use case).

## 9. Implementation notes

- The script is bash (not zsh or POSIX sh) so we can rely on `[[ … ]]` matching, `${VAR:+expansion}`, and `BASH_REMATCH` for the regex capture.
- Shebang: `#!/usr/bin/env bash`.
- Header: `set -euo pipefail; IFS=$'\n\t'`.
- The script should be runnable directly (`./reel-to-wav <url>`) as well as via a `$PATH` install.
- Version string is hardcoded in the script (no separate version file in v1).
- The `--help` / `-h` output is exactly:

  ```
  Usage: reel-to-wav [--cookies <path>] [--verbose] <instagram-reel-url>
         reel-to-wav --help
         reel-to-wav --version

  Downloads an Instagram Reel's audio to ~/Downloads as a WAV.

  Options:
    --cookies <path>   Netscape-format cookies file (overrides $REEL_TO_WAV_COOKIES).
    --verbose          Show full yt-dlp / ffmpeg output.
    -h, --help         Show this help and exit.
    -V, --version      Show version and exit.

  Environment:
    REEL_TO_WAV_COOKIES   Default cookies file path when --cookies is not given.

  Output:
    ~/Downloads/reel-<shortcode>.wav
    On collision, suffixed " (2)", " (3)", … up to " (99)".

  Exit codes: 0 success, 1 unexpected error, 2 bad usage, 3 missing dep,
  4 not an IG Reel URL, 5 collision overflow, 6 no file written,
  7 yt-dlp failed, 130 interrupted.
  ```

- The "one start line" referenced for default (quiet) mode in §6.7 is intentionally **not** printed — quiet mode prints only the success line on stdout, or an error line on stderr. (Earlier drafts mentioned a start line; the canonical behavior is "one success line or one error line, nothing else.")
- Any intentional `shellcheck` warning suppressions live **inline** in the script using `# shellcheck disable=<code> # <rationale>` comments. The README does not maintain a duplicate list.

## 10. Open questions

None blocking v1. Possible v1.1 follow-ups (not in scope):

- `--retries N` if intermittent IG failures become annoying.
- `-o <path>` to override the default `~/Downloads/reel-<shortcode>.wav` location.
- `--format speech` shortcut for 16 kHz mono PCM (Whisper-friendly).
- Stdin (`-`) input mode for pasted-URL pipelines.

## 11. Acceptance criteria

v1 ships when all of the following are true:

1. `reel-to-wav <public-reel-url>` produces an output file in `~/Downloads` with the documented filename, on a fresh checkout with `brew install yt-dlp ffmpeg`. The file is verified by:
   - non-zero size, **and**
   - `file <out>` identifies it as `RIFF (little-endian) data, WAVE audio` (or equivalent), **and**
   - `ffprobe -hide_banner <out>` exits 0 and reports at least one audio stream.
2. Every exit code in §5.5 is reachable and is observed during execution of the `tests/manual.md` checklist (rows 1–11 in §8.2 map 1:1 to codes 0, 1, 2, 3, 4, 5, 6, 7, 130, plus rows 10–11 which exercise auxiliary success paths).
3. `tests/test_url_validation.sh` passes with no network access.
4. README documents install, usage, env var, cookies workflow, and troubleshooting hints.
5. The script passes `shellcheck -s bash` with no warnings, or any warning has an inline `# shellcheck disable=<code> # <rationale>` comment.
