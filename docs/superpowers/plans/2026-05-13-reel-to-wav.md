# reel-to-wav Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement v1 of `reel-to-wav` — a tiny bash CLI that downloads an Instagram Reel's audio to `~/Downloads` as a WAV, per the spec at `docs/superpowers/specs/2026-05-13-reel-to-wav-design.md`.

**Architecture:** Single bash script (`reel-to-wav`) using the **main-guard pattern** so functions can be sourced for tests without executing `main`. External dependencies (`yt-dlp`, `ffmpeg`) are installed by the user via Homebrew. Tests are pure bash plus PATH-stub-based integration tests (no network, no external test runner).

**Tech Stack:** bash 3.2+, `yt-dlp`, `ffmpeg`, `grep -E`, `mktemp`, `shellcheck`. macOS-first.

---

## Reference

- **Spec:** `docs/superpowers/specs/2026-05-13-reel-to-wav-design.md` — the source of truth. Re-read it before each task.
- **Hard rules** (from spec, do not invent variants):
  - Header: `#!/usr/bin/env bash` + `set -euo pipefail; IFS=$'\n\t'`.
  - `--` precedes the URL in every `yt-dlp` call.
  - Exact error messages and exit codes as documented in spec §5.5 / §6 / §7.
  - All error messages: stderr, single line, prefixed `reel-to-wav: `.
  - Success: exactly one line on stdout: `Saved: <abs-path>`.

## File Structure (final state)

```
reel-to-wav/
├── reel-to-wav                                  # single bash script (chmod +x)
├── README.md                                    # install + usage
├── .gitignore                                   # *.wav, .DS_Store, tests/tmp/  (already exists, extend)
├── docs/superpowers/specs/2026-05-13-reel-to-wav-design.md   # spec (already exists)
├── docs/superpowers/plans/2026-05-13-reel-to-wav.md          # this plan
└── tests/
    ├── lib/
    │   ├── assert.sh                            # tiny assertion helpers
    │   └── stub.sh                              # helpers to build yt-dlp / ffmpeg PATH stubs
    ├── run_all.sh                               # runs every test_*.sh, prints summary
    ├── test_smoke.sh                            # exit codes for --help, --version, no-args
    ├── test_url_validation.sh                   # URL regex table (spec §8.1 deliverable)
    ├── test_arg_parsing.sh                      # flag combos, unknown flag, cookies-path errors
    ├── test_preflight.sh                        # missing-dep detection
    ├── test_output_path.sh                      # collision-suffix loop (uses HOME override)
    ├── test_integration.sh                      # stubbed yt-dlp end-to-end exit codes 0/6/7/130
    └── manual.md                                # 11-row human checklist (spec §8.2)
```

**Splitting rationale:** one test file per unit of behavior so failures are localized. Stubs live in `tests/lib/stub.sh` so every test uses the same builders.

## Decomposition Decisions Locked Here

- **One script, no library files.** Cohesion matters more than separation for ~200 LOC.
- **Sourceability via main guard.** The script ends with `if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then main "$@"; fi`. Tests `source` the script to call individual functions.
- **Globals over passing state.** Bash function returns are awkward; the script uses a small set of named globals (`SHORTCODE`, `OUT_PATH`, `YTDLP_STDERR`, `SCRIPT_SUCCEEDED`, `ARG_*`) initialized at the top and set by the corresponding step.
- **`HOME` override for path tests.** Tests set `HOME=$(mktemp -d)` so they never write to the real `~/Downloads`.
- **PATH stubs for `yt-dlp`/`ffmpeg`.** Tests prepend a temp directory containing fake executables; this is the only way to deterministically exercise exit codes 6 and 7 offline.

---

## Pre-Flight: Workspace Sanity

Before Task 1, in this same chat or worktree:

- [ ] Confirm `bash --version` is 3.2+ (any macOS default works).
- [ ] Confirm `shellcheck --version` is installed (`brew install shellcheck` if not).
- [ ] Confirm `yt-dlp` and `ffmpeg` are installed for the *manual* checklist later (`brew install yt-dlp ffmpeg`). Not required for the automated tests because of stubs.
- [ ] `cd reel-to-wav && git status` shows clean working tree on `main`.

---

## Task 1: Project Scaffolding & Test Harness

**Files:**
- Create: `reel-to-wav` (executable bash, empty `main` returning 0 for now)
- Create: `tests/lib/assert.sh`
- Create: `tests/run_all.sh`
- Create: `tests/test_smoke.sh`
- Modify: `.gitignore` (add `tests/tmp/`)

- [ ] **Step 1: Extend `.gitignore`**

Edit `.gitignore` to:

```gitignore
*.wav
.DS_Store
tests/tmp/
```

- [ ] **Step 2: Create the empty script with shebang and main guard**

Create `reel-to-wav`:

```bash
#!/usr/bin/env bash
# reel-to-wav v0.1.0
# Downloads an Instagram Reel's audio to ~/Downloads as a WAV.

set -euo pipefail
IFS=$'\n\t'

readonly VERSION="0.1.0"
readonly PROG="reel-to-wav"

main() {
  return 0
}

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
  main "$@"
fi
```

- [ ] **Step 3: Make script executable**

```bash
chmod +x reel-to-wav
```

- [ ] **Step 4: Create assertion library at `tests/lib/assert.sh`**

```bash
# tests/lib/assert.sh
# Minimal assertion helpers. All asserts increment a counter and exit 1 on first failure.

TESTS_RUN=0
TESTS_FAILED=0

_fail() {
  TESTS_FAILED=$((TESTS_FAILED + 1))
  printf '  FAIL: %s\n' "$*" >&2
  return 1
}

assert_eq() {
  local actual="$1" expected="$2" msg="${3:-values differ}"
  TESTS_RUN=$((TESTS_RUN + 1))
  if [[ "$actual" != "$expected" ]]; then
    _fail "$msg: expected '$expected', got '$actual'"
    exit 1
  fi
}

assert_contains() {
  local haystack="$1" needle="$2" msg="${3:-substring not found}"
  TESTS_RUN=$((TESTS_RUN + 1))
  if [[ "$haystack" != *"$needle"* ]]; then
    _fail "$msg: '$needle' not in '$haystack'"
    exit 1
  fi
}

assert_exit_code() {
  local actual="$1" expected="$2" msg="${3:-wrong exit code}"
  TESTS_RUN=$((TESTS_RUN + 1))
  if [[ "$actual" != "$expected" ]]; then
    _fail "$msg: expected $expected, got $actual"
    exit 1
  fi
}

assert_file_exists() {
  local path="$1" msg="${2:-file should exist}"
  TESTS_RUN=$((TESTS_RUN + 1))
  if [[ ! -f "$path" ]]; then
    _fail "$msg: $path"
    exit 1
  fi
}

assert_file_absent() {
  local path="$1" msg="${2:-file should not exist}"
  TESTS_RUN=$((TESTS_RUN + 1))
  if [[ -e "$path" ]]; then
    _fail "$msg: $path"
    exit 1
  fi
}

report() {
  printf 'ran %d assertions, %d failed\n' "$TESTS_RUN" "$TESTS_FAILED"
  [[ "$TESTS_FAILED" -eq 0 ]]
}
```

- [ ] **Step 5: Create the smoke test at `tests/test_smoke.sh`**

```bash
#!/usr/bin/env bash
# tests/test_smoke.sh
set -euo pipefail
IFS=$'\n\t'

HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT="$(cd "$HERE/.." && pwd)"
# shellcheck source=lib/assert.sh
source "$HERE/lib/assert.sh"

SCRIPT="$ROOT/reel-to-wav"

# script exists and is executable
[[ -x "$SCRIPT" ]] || { echo "FAIL: $SCRIPT not executable" >&2; exit 1; }

# running with no args currently returns 0 because main is a stub.
# This assertion will be flipped in Task 4 once arg-parsing is implemented.
rc=0
"$SCRIPT" >/dev/null 2>&1 || rc=$?
assert_exit_code "$rc" 0 "stub main should exit 0"

report
```

- [ ] **Step 6: Create the runner at `tests/run_all.sh`**

```bash
#!/usr/bin/env bash
# tests/run_all.sh
set -uo pipefail
IFS=$'\n\t'

HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
FAILED=0
TOTAL=0

shopt -s nullglob
for t in "$HERE"/test_*.sh; do
  TOTAL=$((TOTAL + 1))
  printf '==> %s\n' "$(basename "$t")"
  if ! bash "$t"; then
    FAILED=$((FAILED + 1))
  fi
done

printf '\n%d test files, %d failed\n' "$TOTAL" "$FAILED"
[[ "$FAILED" -eq 0 ]]
```

- [ ] **Step 7: Make all test files executable & run the smoke test**

```bash
chmod +x tests/test_smoke.sh tests/run_all.sh
bash tests/run_all.sh
```

**Expected output:**
```
==> test_smoke.sh
ran 1 assertions, 0 failed
1 test files, 0 failed
```

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "feat: scaffold script skeleton and test harness"
```

---

## Task 2: `--help` and `--version`

**Files:**
- Modify: `reel-to-wav` (add usage function + flag handling)
- Create: `tests/test_help_version.sh`

- [ ] **Step 1: Write failing tests at `tests/test_help_version.sh`**

```bash
#!/usr/bin/env bash
# tests/test_help_version.sh
set -uo pipefail
IFS=$'\n\t'

HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT="$(cd "$HERE/.." && pwd)"
# shellcheck source=lib/assert.sh
source "$HERE/lib/assert.sh"
SCRIPT="$ROOT/reel-to-wav"

# --version short and long
for flag in --version -V; do
  out="$("$SCRIPT" "$flag")"
  assert_eq "$out" "reel-to-wav 0.1.0" "version output for $flag"
done

# --help short and long should mention Usage and exit 0
for flag in --help -h; do
  rc=0
  out="$("$SCRIPT" "$flag")" || rc=$?
  assert_exit_code "$rc" 0 "help should exit 0 for $flag"
  assert_contains "$out" "Usage: reel-to-wav" "help text for $flag"
  assert_contains "$out" "--cookies" "help mentions --cookies"
  assert_contains "$out" "REEL_TO_WAV_COOKIES" "help mentions env var"
done

report
```

- [ ] **Step 2: Make it executable and run to verify failure**

```bash
chmod +x tests/test_help_version.sh
bash tests/test_help_version.sh
```
**Expected:** FAIL (current script ignores all args).

- [ ] **Step 3: Implement `usage()` and minimal flag dispatch in `reel-to-wav`**

Replace the `main` stub with this expanded body:

```bash
usage() {
  cat <<'EOF'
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
EOF
}

main() {
  if [[ $# -gt 0 ]]; then
    case "$1" in
      -h|--help)
        usage
        return 0
        ;;
      -V|--version)
        printf '%s %s\n' "$PROG" "$VERSION"
        return 0
        ;;
    esac
  fi
  return 0
}
```

- [ ] **Step 4: Run tests to verify pass**

```bash
bash tests/run_all.sh
```
**Expected:** all assertions pass; `2 test files, 0 failed`.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat: --help and --version output"
```

---

## Task 3: URL Validation Function

**Files:**
- Modify: `reel-to-wav` (add `validate_url`, `URL_REGEX`, `SHORTCODE`)
- Create: `tests/test_url_validation.sh` (this is the spec §8.1 deliverable)

- [ ] **Step 1: Write the spec-mandated URL validation tests**

Create `tests/test_url_validation.sh`:

```bash
#!/usr/bin/env bash
# tests/test_url_validation.sh
# Spec §8.1: offline test of URL validation against a table of cases.
set -uo pipefail
IFS=$'\n\t'

HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT="$(cd "$HERE/.." && pwd)"
# shellcheck source=lib/assert.sh
source "$HERE/lib/assert.sh"

# Source the script without executing main.
# shellcheck source=../reel-to-wav
source "$ROOT/reel-to-wav"
# The script's `set -e` would otherwise stay on inside this test and cause
# expected non-zero returns from helpers to abort the file. Tests do their
# own pass/fail via assert_*, so disable -e here.
set +e

# valid_cases: url|expected_shortcode
valid_cases=(
  "https://www.instagram.com/reel/Cxyz123/|Cxyz123"
  "https://instagram.com/reel/Cxyz123|Cxyz123"
  "https://www.instagram.com/reels/abc_DEF-001/|abc_DEF-001"
  "http://www.instagram.com/p/AAAA_BBBB/|AAAA_BBBB"
  "https://www.instagram.com/reel/Cxyz123/?igsh=xxx|Cxyz123"
)

for case in "${valid_cases[@]}"; do
  url="${case%%|*}"
  expected="${case##*|}"
  SHORTCODE=""
  rc=0
  ( validate_url "$url" ) || rc=$?
  assert_exit_code "$rc" 0 "valid url should exit 0: $url"
  # validate_url ran in subshell, so to inspect SHORTCODE we re-run in current shell
  SHORTCODE=""
  validate_url "$url" >/dev/null
  assert_eq "$SHORTCODE" "$expected" "shortcode for $url"
done

invalid_cases=(
  "https://www.tiktok.com/@user/video/123"
  "https://youtu.be/abc"
  "not a url"
  ""
  "https://www.instagram.com/"
  "https://www.instagram.com/user/Cxyz123/"
  "ftp://www.instagram.com/reel/Cxyz123/"
)

for url in "${invalid_cases[@]}"; do
  rc=0
  ( validate_url "$url" ) >/dev/null 2>&1 || rc=$?
  assert_exit_code "$rc" 4 "invalid url should exit 4: '$url'"
done

report
```

- [ ] **Step 2: Run to confirm failure**

```bash
chmod +x tests/test_url_validation.sh
bash tests/test_url_validation.sh
```
**Expected:** error sourcing the script (no `validate_url` defined yet) or assertion failure.

- [ ] **Step 3: Add validation in the script**

Add after the `readonly` block in `reel-to-wav`:

```bash
readonly URL_REGEX='^https?://(www\.)?instagram\.com/(reel|reels|p)/([A-Za-z0-9_-]+)/?(\?.*)?$'

SHORTCODE=""

err() { printf '%s: %s\n' "$PROG" "$*" >&2; }
info() { printf '%s\n' "$*"; }

validate_url() {
  local url="$1"
  if [[ "$url" =~ $URL_REGEX ]]; then
    SHORTCODE="${BASH_REMATCH[3]}"
    return 0
  fi
  err "not an Instagram Reel URL: $url"
  exit 4
}
```

- [ ] **Step 4: Run tests to verify pass**

```bash
bash tests/run_all.sh
```
**Expected:** all green.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat: validate Instagram Reel URLs and extract shortcode"
```

---

## Task 4: Argument Parsing

**Files:**
- Modify: `reel-to-wav` (add `parse_args`, replace `main` head)
- Create: `tests/test_arg_parsing.sh`

- [ ] **Step 1: Write failing tests at `tests/test_arg_parsing.sh`**

```bash
#!/usr/bin/env bash
# tests/test_arg_parsing.sh
set -uo pipefail
IFS=$'\n\t'

HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT="$(cd "$HERE/.." && pwd)"
# shellcheck source=lib/assert.sh
source "$HERE/lib/assert.sh"
SCRIPT="$ROOT/reel-to-wav"

run() {
  # Echo the script's exit code; capture stderr separately
  local out
  local rc=0
  out=$("$SCRIPT" "$@" 2>&1) || rc=$?
  printf '%s\n' "$rc"
  printf '%s' "$out"
}

# no args -> 2 with usage hint
rc_out="$(run)"
rc="${rc_out%%$'\n'*}"
msg="${rc_out#*$'\n'}"
assert_exit_code "$rc" 2 "no args"
assert_contains "$msg" "expected exactly one Instagram Reel URL" "no-args error msg"

# unknown flag -> 2
rc_out="$(run --bogus 'https://www.instagram.com/reel/Cxyz123/')"
rc="${rc_out%%$'\n'*}"
msg="${rc_out#*$'\n'}"
assert_exit_code "$rc" 2 "unknown flag"
assert_contains "$msg" "unknown flag: --bogus" "unknown-flag msg"

# flag after URL -> 2
rc_out="$(run 'https://www.instagram.com/reel/Cxyz123/' --verbose)"
rc="${rc_out%%$'\n'*}"
msg="${rc_out#*$'\n'}"
assert_exit_code "$rc" 2 "flag after URL"
assert_contains "$msg" "unexpected argument after URL: --verbose" "flag-after-url msg"

# too many positionals -> 2
rc_out="$(run 'https://www.instagram.com/reel/A/' 'https://www.instagram.com/reel/B/')"
rc="${rc_out%%$'\n'*}"
assert_exit_code "$rc" 2 "two URLs"

# missing --cookies arg -> 2
rc_out="$(run --cookies)"
rc="${rc_out%%$'\n'*}"
assert_exit_code "$rc" 2 "--cookies without value"

# --cookies points at nonexistent file -> 2
rc_out="$(run --cookies /no/such/file 'https://www.instagram.com/reel/Cxyz123/')"
rc="${rc_out%%$'\n'*}"
msg="${rc_out#*$'\n'}"
assert_exit_code "$rc" 2 "cookies path missing"
assert_contains "$msg" "cookies file not found or unreadable: /no/such/file" "cookies-missing msg"

# $REEL_TO_WAV_COOKIES env-var fallback should also be checked for readability
rc=0
out=$(REEL_TO_WAV_COOKIES=/no/such/file "$SCRIPT" 'https://www.instagram.com/reel/Cxyz123/' 2>&1) || rc=$?
assert_exit_code "$rc" 2 "env-var cookies path missing"
assert_contains "$out" "cookies file not found or unreadable: /no/such/file" "env-var cookies-missing msg"

# --cookies overrides the env var (we can verify by pointing env at a file that
# would fail and flag at one that exists; the flag must win and not error).
COOKIES_OK="$(mktemp -t reel-to-wav-cookies.XXXXXX)"
rc=0
# We can't run the full pipeline here (no yt-dlp stub in this test), so we just
# verify that parse_args does NOT exit 2 when the flag points at an existing
# file even though env points at a bad one. The script will then proceed and
# fail later for a different reason (missing dep / yt-dlp), which is fine —
# we only care that exit code is NOT 2.
out=$(REEL_TO_WAV_COOKIES=/no/such/file PATH=/usr/bin:/bin "$SCRIPT" --cookies "$COOKIES_OK" 'https://www.instagram.com/reel/Cxyz123/' 2>&1) || rc=$?
[[ "$rc" -ne 2 ]] || { echo "FAIL: --cookies should override env-var; got exit 2" >&2; exit 1; }
rm -f "$COOKIES_OK"

report
```

- [ ] **Step 2: Run to confirm failures**

```bash
chmod +x tests/test_arg_parsing.sh
bash tests/test_arg_parsing.sh
```
**Expected:** failures (no parser yet, script returns 0).

- [ ] **Step 3: Implement `parse_args` and integrate**

Add globals and `parse_args` to the script, and update `main`:

```bash
ARG_URL=""
ARG_COOKIES=""
ARG_VERBOSE=0

parse_args() {
  while [[ $# -gt 0 ]]; do
    case "$1" in
      -h|--help)
        usage; exit 0;;
      -V|--version)
        printf '%s %s\n' "$PROG" "$VERSION"; exit 0;;
      --verbose)
        ARG_VERBOSE=1; shift;;
      --cookies)
        if [[ $# -lt 2 ]]; then
          err "--cookies requires a path argument"
          usage >&2
          exit 2
        fi
        ARG_COOKIES="$2"; shift 2;;
      -*)
        if [[ -z "$ARG_URL" ]]; then
          err "unknown flag: $1"
        else
          err "unexpected argument after URL: $1"
        fi
        usage >&2
        exit 2;;
      *)
        if [[ -n "$ARG_URL" ]]; then
          err "expected exactly one Instagram Reel URL"
          usage >&2
          exit 2
        fi
        ARG_URL="$1"; shift;;
    esac
  done

  if [[ -z "$ARG_URL" ]]; then
    err "expected exactly one Instagram Reel URL"
    usage >&2
    exit 2
  fi

  if [[ -z "$ARG_COOKIES" && -n "${REEL_TO_WAV_COOKIES:-}" ]]; then
    ARG_COOKIES="$REEL_TO_WAV_COOKIES"
  fi

  if [[ -n "$ARG_COOKIES" && ! -r "$ARG_COOKIES" ]]; then
    err "cookies file not found or unreadable: $ARG_COOKIES"
    exit 2
  fi
}

main() {
  parse_args "$@"
  return 0
}
```

Remove the old `-h/-V` block inside `main` (now handled by `parse_args`).

- [ ] **Step 4: Run all tests**

```bash
bash tests/run_all.sh
```
**Expected:** all green.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat: argument parsing with usage and cookies validation"
```

---

## Task 5: Preflight Dependency Check

**Files:**
- Modify: `reel-to-wav` (add `preflight`)
- Create: `tests/test_preflight.sh`

- [ ] **Step 1: Write failing test**

`tests/test_preflight.sh`:

```bash
#!/usr/bin/env bash
# tests/test_preflight.sh
set -uo pipefail
IFS=$'\n\t'

HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT="$(cd "$HERE/.." && pwd)"
# shellcheck source=lib/assert.sh
source "$HERE/lib/assert.sh"
SCRIPT="$ROOT/reel-to-wav"

# Strip PATH so yt-dlp/ffmpeg are unavailable, but keep enough for the script to run.
# /usr/bin and /bin provide bash, mktemp, grep, etc. Neither has yt-dlp/ffmpeg on macOS.
rc=0
out=$(PATH=/usr/bin:/bin "$SCRIPT" 'https://www.instagram.com/reel/Cxyz123/' 2>&1) || rc=$?
assert_exit_code "$rc" 3 "missing dep should exit 3"
assert_contains "$out" "missing dependency 'yt-dlp'" "yt-dlp missing message"
assert_contains "$out" "brew install yt-dlp ffmpeg" "install hint"

report
```

- [ ] **Step 2: Run to confirm failure**

```bash
chmod +x tests/test_preflight.sh
bash tests/test_preflight.sh
```

- [ ] **Step 3: Implement `preflight` and call it from `main`**

Add to the script:

```bash
preflight() {
  local dep
  for dep in yt-dlp ffmpeg; do
    if ! command -v "$dep" >/dev/null 2>&1; then
      err "missing dependency '$dep'. Install with: brew install yt-dlp ffmpeg"
      exit 3
    fi
  done
}
```

Update `main`:

```bash
main() {
  parse_args "$@"
  preflight
  validate_url "$ARG_URL"
  return 0
}
```

- [ ] **Step 4: Update `tests/test_smoke.sh` expectation first** (parse_args now exits 2 on no-args, which would break the old smoke assertion)

Replace the smoke test's call:

```bash
rc=0
"$SCRIPT" >/dev/null 2>&1 || rc=$?
assert_exit_code "$rc" 2 "no args should exit 2 (usage error)"
```

- [ ] **Step 5: Run all tests**

```bash
bash tests/run_all.sh
```
**Expected:** all green.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "feat: preflight check for yt-dlp and ffmpeg"
```

---

## Task 6: Output Path Computation with Collision Suffix

**Files:**
- Modify: `reel-to-wav` (add `compute_output_path`, `OUT_PATH`)
- Create: `tests/test_output_path.sh`

- [ ] **Step 1: Write failing test**

`tests/test_output_path.sh`:

```bash
#!/usr/bin/env bash
# tests/test_output_path.sh
set -uo pipefail
IFS=$'\n\t'

HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT="$(cd "$HERE/.." && pwd)"
# shellcheck source=lib/assert.sh
source "$HERE/lib/assert.sh"
# shellcheck source=../reel-to-wav
source "$ROOT/reel-to-wav"
# See test_url_validation.sh for the rationale.
set +e

setup() {
  TMP="$(mktemp -d -t reel-to-wav-test.XXXXXX)"
  export HOME="$TMP"
  mkdir -p "$HOME/Downloads"
}

teardown() {
  rm -rf "$TMP"
}

# clean dir -> base name
setup
SHORTCODE="Cxyz123"; OUT_PATH=""
compute_output_path
assert_eq "$OUT_PATH" "$HOME/Downloads/reel-Cxyz123.wav" "clean dir"
teardown

# one collision -> (2)
setup
SHORTCODE="Cxyz123"; OUT_PATH=""
touch "$HOME/Downloads/reel-Cxyz123.wav"
compute_output_path
assert_eq "$OUT_PATH" "$HOME/Downloads/reel-Cxyz123 (2).wav" "first collision"
teardown

# fill 1..50, next is 51
setup
SHORTCODE="Cxyz123"; OUT_PATH=""
touch "$HOME/Downloads/reel-Cxyz123.wav"
for i in $(seq 2 50); do touch "$HOME/Downloads/reel-Cxyz123 ($i).wav"; done
compute_output_path
assert_eq "$OUT_PATH" "$HOME/Downloads/reel-Cxyz123 (51).wav" "many collisions"
teardown

# fill 1..99 -> exit 5
setup
SHORTCODE="Cxyz123"; OUT_PATH=""
touch "$HOME/Downloads/reel-Cxyz123.wav"
for i in $(seq 2 99); do touch "$HOME/Downloads/reel-Cxyz123 ($i).wav"; done
rc=0
( compute_output_path ) >/dev/null 2>&1 || rc=$?
assert_exit_code "$rc" 5 "overflow exits 5"
teardown

report
```

- [ ] **Step 2: Run to confirm failure**

```bash
chmod +x tests/test_output_path.sh
bash tests/test_output_path.sh
```

- [ ] **Step 3: Implement `compute_output_path`**

Add to the script (before `main`):

```bash
OUT_PATH=""

compute_output_path() {
  local base="$HOME/Downloads/reel-$SHORTCODE.wav"
  if [[ ! -e "$base" ]]; then
    OUT_PATH="$base"
    return 0
  fi
  local i
  for ((i = 2; i <= 99; i++)); do
    local candidate="$HOME/Downloads/reel-$SHORTCODE ($i).wav"
    if [[ ! -e "$candidate" ]]; then
      OUT_PATH="$candidate"
      return 0
    fi
  done
  err "too many existing files for shortcode $SHORTCODE in ~/Downloads"
  exit 5
}
```

Wire into `main`:

```bash
main() {
  parse_args "$@"
  preflight
  validate_url "$ARG_URL"
  compute_output_path
  return 0
}
```

- [ ] **Step 4: Run tests, commit**

```bash
bash tests/run_all.sh
git add -A
git commit -m "feat: compute output path with collision suffix"
```

---

## Task 7: Stub Framework + Download (Quiet & Verbose)

**Files:**
- Create: `tests/lib/stub.sh`
- Modify: `reel-to-wav` (add `download`, `YTDLP_STDERR`)
- Create: `tests/test_integration.sh` (initial cases; expanded later)

- [ ] **Step 1: Create the stub helper at `tests/lib/stub.sh`**

```bash
# tests/lib/stub.sh
# Builds a temp directory of fake yt-dlp / ffmpeg executables that the script
# will pick up via a prepended PATH.

make_stub_dir() {
  mktemp -d -t reel-to-wav-stub.XXXXXX
}

# Usage: make_yt_dlp_stub <dir> <exit_code> [stderr_text] [write_file? 1|0]
# When write_file=1, the stub creates the file passed via -o so that
# verification in the real script passes.
#
# stderr_text is bake-in to the stub at generation time (quote-safe via %q)
# rather than referenced as a runtime variable inside the stub, because the
# stub runs in a fresh shell that does not inherit local() variables.
make_yt_dlp_stub() {
  local dir="$1" exit_code="$2" stderr_text="${3:-}" write_file="${4:-0}"

  local stderr_line=""
  if [[ -n "$stderr_text" ]]; then
    # Bake into the stub as: echo <quoted-text> >&2
    # echo adds a real trailing newline; %q safely escapes spaces/quotes/etc.
    stderr_line="echo $(printf '%q' "$stderr_text") >&2"
  fi

  local write_line=""
  if [[ "$write_file" -eq 1 ]]; then
    write_line='[[ -n "$out_path" ]] && printf fake-wav-bytes > "$out_path"'
  fi

  cat >"$dir/yt-dlp" <<EOF
#!/usr/bin/env bash
out_path=""
while [[ \$# -gt 0 ]]; do
  case "\$1" in
    -o) out_path="\$2"; shift 2;;
    --) shift; break;;
    *) shift;;
  esac
done
$stderr_line
$write_line
exit $exit_code
EOF
  chmod +x "$dir/yt-dlp"

  # ffmpeg stub: never invoked by the real script directly, but preflight needs it.
  cat >"$dir/ffmpeg" <<'EOF'
#!/usr/bin/env bash
exit 0
EOF
  chmod +x "$dir/ffmpeg"
}
```

- [ ] **Step 2: Write initial integration test at `tests/test_integration.sh`**

```bash
#!/usr/bin/env bash
# tests/test_integration.sh
set -uo pipefail
IFS=$'\n\t'

HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT="$(cd "$HERE/.." && pwd)"
# shellcheck source=lib/assert.sh
source "$HERE/lib/assert.sh"
# shellcheck source=lib/stub.sh
source "$HERE/lib/stub.sh"
SCRIPT="$ROOT/reel-to-wav"

URL='https://www.instagram.com/reel/Cxyz123/'

run_with_stubs() {
  local stub_dir="$1"; shift
  local home_dir="$1"; shift
  PATH="$stub_dir:$PATH" HOME="$home_dir" "$SCRIPT" "$@"
}

# happy path: stub succeeds and writes the file -> exit 0, success line, file present
HOME_DIR="$(mktemp -d -t reel-to-wav-home.XXXXXX)"; mkdir -p "$HOME_DIR/Downloads"
STUB="$(make_stub_dir)"; make_yt_dlp_stub "$STUB" 0 "" 1
rc=0
out="$(run_with_stubs "$STUB" "$HOME_DIR" "$URL")" || rc=$?
assert_exit_code "$rc" 0 "happy path exit"
assert_contains "$out" "Saved: $HOME_DIR/Downloads/reel-Cxyz123.wav" "success line"
assert_file_exists "$HOME_DIR/Downloads/reel-Cxyz123.wav" "wav present"
rm -rf "$HOME_DIR" "$STUB"

report
```

- [ ] **Step 3: Run; expect failure (no `download` yet)**

```bash
chmod +x tests/test_integration.sh
bash tests/test_integration.sh
```

- [ ] **Step 4: Implement `download` in `reel-to-wav`**

Add globals and function:

```bash
YTDLP_STDERR=""

download() {
  local args=(-x --audio-format wav --no-playlist)
  if [[ "$ARG_VERBOSE" -eq 0 ]]; then
    args+=(--quiet --no-warnings --no-progress)
  fi
  # Spec §6.5: include --cookies only when a value is set.
  # Equivalent to ${ARG_COOKIES:+--cookies "$ARG_COOKIES"}, but expressed as an
  # array append for clarity inside this builder.
  if [[ -n "${ARG_COOKIES:-}" ]]; then
    args+=(--cookies "$ARG_COOKIES")
  fi
  args+=(-o "$OUT_PATH" -- "$ARG_URL")

  local yt_exit=0
  if [[ "$ARG_VERBOSE" -eq 1 ]]; then
    yt-dlp "${args[@]}" || yt_exit=$?
  else
    YTDLP_STDERR="$(mktemp -t reel-to-wav.XXXXXX)"
    yt-dlp "${args[@]}" 2>"$YTDLP_STDERR" || yt_exit=$?
  fi

  if [[ "$yt_exit" -ne 0 ]]; then
    err "download failed (yt-dlp exit $yt_exit). Re-run with --verbose for details."
    exit 7
  fi
}
```

Wire into `main`:

```bash
main() {
  parse_args "$@"
  preflight
  validate_url "$ARG_URL"
  compute_output_path
  download
  info "Saved: $OUT_PATH"
}
```

- [ ] **Step 5: Run all tests**

```bash
bash tests/run_all.sh
```
**Expected:** all green.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "feat: yt-dlp download invocation with quiet/verbose modes"
```

---

## Task 8: Verification + EXIT-Trap Cleanup

**Files:**
- Modify: `reel-to-wav` (add `verify_output`, traps, `SCRIPT_SUCCEEDED`)
- Modify: `tests/test_integration.sh` (add exit-6 case + leftover-file check)

- [ ] **Step 1: Extend `tests/test_integration.sh` with the exit-6 case**

Append before the final `report`:

```bash
# verification failure: stub exits 0 but writes nothing -> exit 6 + no file
HOME_DIR="$(mktemp -d -t reel-to-wav-home.XXXXXX)"; mkdir -p "$HOME_DIR/Downloads"
STUB="$(make_stub_dir)"; make_yt_dlp_stub "$STUB" 0 "" 0
rc=0
out=$(PATH="$STUB:$PATH" HOME="$HOME_DIR" "$SCRIPT" "$URL" 2>&1) || rc=$?
assert_exit_code "$rc" 6 "exit 6 when no file written"
assert_contains "$out" "yt-dlp reported success but no WAV was written to $HOME_DIR/Downloads/reel-Cxyz123.wav" "exit-6 message"
assert_file_absent "$HOME_DIR/Downloads/reel-Cxyz123.wav" "no leftover wav"
rm -rf "$HOME_DIR" "$STUB"
```

- [ ] **Step 2: Run; expect new assertion to fail**

```bash
bash tests/test_integration.sh
```

- [ ] **Step 3: Implement verification, traps, and SUCCESS flag**

Add to the script:

```bash
SCRIPT_SUCCEEDED=0

verify_output() {
  if [[ ! -f "$OUT_PATH" || ! -s "$OUT_PATH" ]]; then
    err "yt-dlp reported success but no WAV was written to $OUT_PATH"
    exit 6
  fi
}

cleanup_exit() {
  local code=$?
  if [[ "$SCRIPT_SUCCEEDED" -eq 0 ]]; then
    if [[ -n "${OUT_PATH:-}" && -e "${OUT_PATH:-/dev/null}" ]]; then
      rm -f -- "$OUT_PATH" 2>/dev/null || true
    fi
  fi
  if [[ -n "${YTDLP_STDERR:-}" && -e "${YTDLP_STDERR:-/dev/null}" ]]; then
    rm -f -- "$YTDLP_STDERR" 2>/dev/null || true
  fi
  return "$code"
}

on_err() {
  local lineno=$1
  err "unexpected error at line $lineno"
  exit 1
}

on_interrupt() {
  err "interrupted"
  exit 130
}
```

Replace `main` once more:

```bash
main() {
  trap 'on_err $LINENO' ERR
  trap 'on_interrupt' INT TERM
  trap 'cleanup_exit' EXIT

  parse_args "$@"
  preflight
  validate_url "$ARG_URL"
  compute_output_path
  download
  verify_output

  SCRIPT_SUCCEEDED=1
  info "Saved: $OUT_PATH"
}
```

- [ ] **Step 4: Run tests**

```bash
bash tests/run_all.sh
```
**Expected:** all green.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat: verify output and clean up on failure via EXIT trap"
```

---

## Task 9: Hint Logic + Signal Handling Tests

**Files:**
- Modify: `reel-to-wav` (add `emit_hint`, wire into `download`)
- Modify: `tests/test_integration.sh` (add exit-7 + hint + SIGINT cases)

- [ ] **Step 1: Append exit-7/hint cases to `tests/test_integration.sh`**

Append before `report`:

```bash
# generic failure: stub exits 1 with no recognizable stderr -> exit 7, no hint
HOME_DIR="$(mktemp -d -t reel-to-wav-home.XXXXXX)"; mkdir -p "$HOME_DIR/Downloads"
STUB="$(make_stub_dir)"; make_yt_dlp_stub "$STUB" 1 "boom" 0
rc=0
out=$(PATH="$STUB:$PATH" HOME="$HOME_DIR" "$SCRIPT" "$URL" 2>&1) || rc=$?
assert_exit_code "$rc" 7 "exit 7 on yt-dlp failure"
assert_contains "$out" "download failed (yt-dlp exit 1)" "exit-7 base msg"
rm -rf "$HOME_DIR" "$STUB"

# hint: 403 -> cookies hint
HOME_DIR="$(mktemp -d -t reel-to-wav-home.XXXXXX)"; mkdir -p "$HOME_DIR/Downloads"
STUB="$(make_stub_dir)"; make_yt_dlp_stub "$STUB" 1 'HTTP Error 403: Forbidden' 0
rc=0
out=$(PATH="$STUB:$PATH" HOME="$HOME_DIR" "$SCRIPT" "$URL" 2>&1) || rc=$?
assert_exit_code "$rc" 7 "exit 7 with 403"
assert_contains "$out" "Hint: this Reel may require login" "cookies hint"
rm -rf "$HOME_DIR" "$STUB"

# hint: Unsupported URL -> extractor hint
HOME_DIR="$(mktemp -d -t reel-to-wav-home.XXXXXX)"; mkdir -p "$HOME_DIR/Downloads"
STUB="$(make_stub_dir)"; make_yt_dlp_stub "$STUB" 1 'ERROR: Unsupported URL: ...' 0
rc=0
out=$(PATH="$STUB:$PATH" HOME="$HOME_DIR" "$SCRIPT" "$URL" 2>&1) || rc=$?
assert_exit_code "$rc" 7 "exit 7 with Unsupported URL"
assert_contains "$out" "extractor may be out of date" "extractor hint"
rm -rf "$HOME_DIR" "$STUB"

# hint: 404 -> private/deleted hint
HOME_DIR="$(mktemp -d -t reel-to-wav-home.XXXXXX)"; mkdir -p "$HOME_DIR/Downloads"
STUB="$(make_stub_dir)"; make_yt_dlp_stub "$STUB" 1 'HTTP Error 404: Not Found' 0
rc=0
out=$(PATH="$STUB:$PATH" HOME="$HOME_DIR" "$SCRIPT" "$URL" 2>&1) || rc=$?
assert_exit_code "$rc" 7 "exit 7 with 404"
assert_contains "$out" "may be private, deleted, or geo-restricted" "private hint"
rm -rf "$HOME_DIR" "$STUB"

# SIGINT mid-download: stub sleeps so we can kill it
HOME_DIR="$(mktemp -d -t reel-to-wav-home.XXXXXX)"; mkdir -p "$HOME_DIR/Downloads"
STUB="$(mktemp -d -t reel-to-wav-stub.XXXXXX)"
cat >"$STUB/yt-dlp" <<'YT'
#!/usr/bin/env bash
trap 'exit 130' INT
sleep 1
YT
chmod +x "$STUB/yt-dlp"
cat >"$STUB/ffmpeg" <<'FF'
#!/usr/bin/env bash
exit 0
FF
chmod +x "$STUB/ffmpeg"

PATH="$STUB:$PATH" HOME="$HOME_DIR" "$SCRIPT" "$URL" >/dev/null 2>&1 &
PID=$!
sleep 0.3
kill -INT "$PID" 2>/dev/null || true
wait "$PID" 2>/dev/null
rc=$?
assert_exit_code "$rc" 130 "SIGINT exit 130"
assert_file_absent "$HOME_DIR/Downloads/reel-Cxyz123.wav" "no leftover after SIGINT"
rm -rf "$HOME_DIR" "$STUB"
```

- [ ] **Step 2: Run; expect failures (no hint logic yet)**

```bash
bash tests/test_integration.sh
```

- [ ] **Step 3: Implement `emit_hint` and wire it into `download`**

Add to the script:

```bash
emit_hint() {
  [[ -z "${YTDLP_STDERR:-}" || ! -r "${YTDLP_STDERR:-/dev/null}" ]] && return 0
  if grep -E -i -m 1 'login required|rate.?limit|HTTP Error (401|403)' "$YTDLP_STDERR" >/dev/null; then
    err 'Hint: this Reel may require login. Try --cookies <path> or set $REEL_TO_WAV_COOKIES.'
  elif grep -E -i -m 1 'Unsupported URL|Unable to extract' "$YTDLP_STDERR" >/dev/null; then
    err "Hint: yt-dlp's Instagram extractor may be out of date. Try: brew upgrade yt-dlp"
  elif grep -E -i -m 1 'HTTP Error 404|does not exist' "$YTDLP_STDERR" >/dev/null; then
    err "Hint: the Reel may be private, deleted, or geo-restricted."
  fi
  return 0
}
```

Update `download` so the failure branch calls `emit_hint` before exiting:

```bash
  if [[ "$yt_exit" -ne 0 ]]; then
    err "download failed (yt-dlp exit $yt_exit). Re-run with --verbose for details."
    emit_hint
    exit 7
  fi
```

- [ ] **Step 4: Run all tests**

```bash
bash tests/run_all.sh
```
**Expected:** all green.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat: stderr hint on yt-dlp failure and SIGINT cleanup"
```

---

## Task 10: Manual Checklist

**Files:**
- Create: `tests/manual.md`

- [ ] **Step 1: Write `tests/manual.md`** (copy from spec §8.2, expand each row with the exact command)

```markdown
# reel-to-wav manual test checklist

Run this on a fresh checkout, on every `yt-dlp` upgrade, and before tagging a release.
Tick each box after observing the documented behavior.

Pre-reqs: `brew install yt-dlp ffmpeg shellcheck`. Identify one **public** Reel URL you have
rights to (your own account, ideally) for the live test.

## Live network rows

- [ ] **1. Happy path (exit 0).** Run:
  ```
  reel-to-wav '<public-reel-url>'
  ```
  Expect a single `Saved: …` line on stdout and a non-zero `.wav` in `~/Downloads`.

- [ ] **10. --cookies works (exit 0).** Export a Netscape cookies file from your browser, then:
  ```
  reel-to-wav --verbose --cookies ~/instagram-cookies.txt '<reel-url>'
  ```
  Expect the verbose output to include `--cookies` in the yt-dlp invocation.

- [ ] **11. --verbose (exit 0).** Run the happy path with `--verbose`; confirm yt-dlp progress is visible.

## Offline rows

- [ ] **2. Unexpected error (exit 1).** Force `mktemp` inside the script to fail by pointing `TMPDIR` at an unwritable path, e.g.:
  ```
  mkdir -p /tmp/reel-noperm && chmod 000 /tmp/reel-noperm
  TMPDIR=/tmp/reel-noperm reel-to-wav '<public-reel-url>'
  ```
  Expect `reel-to-wav: unexpected error at line <N>` on stderr and exit 1. Restore: `chmod 755 /tmp/reel-noperm && rm -rf /tmp/reel-noperm`.
  Note: this exit is best-effort; the exact code can vary by macOS bash patchlevel. If you observe a different code, document it in the sign-off section below.

- [ ] **3a. No args (exit 2).** `reel-to-wav` → `reel-to-wav: expected exactly one Instagram Reel URL`.
- [ ] **3b. Unknown flag (exit 2).** `reel-to-wav --foo '<url>'` → `reel-to-wav: unknown flag: --foo`.
- [ ] **3c. Flag after URL (exit 2).** `reel-to-wav '<url>' --verbose` → `reel-to-wav: unexpected argument after URL: --verbose`.
- [ ] **3d. Two URLs (exit 2).** `reel-to-wav '<url-a>' '<url-b>'` → expected-exactly-one message.
- [ ] **3e. Bad cookies path (exit 2).** `reel-to-wav --cookies /no/such/file '<url>'` → not-found message.

- [ ] **4. Missing dependency (exit 3).** `PATH=/usr/bin:/bin reel-to-wav '<url>'` → `missing dependency 'yt-dlp'. Install with: brew install yt-dlp ffmpeg`.

- [ ] **5. Bad URL (exit 4).** `reel-to-wav 'https://example.com'` → `not an Instagram Reel URL: …`.

- [ ] **6. Collision overflow (exit 5).** In a clean `~/Downloads`, pre-create `reel-COLLIDE.wav` and `reel-COLLIDE (2).wav` … through `reel-COLLIDE (99).wav`, then run against a URL whose shortcode is `COLLIDE`. (Easiest: use a fake yt-dlp stub on PATH that succeeds + writes a file, with a contrived URL.) Expect the too-many-files message and exit 5.

- [ ] **7. No file produced (exit 6).** Create a stub `~/bin/yt-dlp` that prints nothing, writes no file, exits 0. Prepend `~/bin` to PATH and run. Expect `yt-dlp reported success but no WAV was written…`. Confirm no leftover file in `~/Downloads`.

- [ ] **8. yt-dlp fails (exit 7).** Use a known-bad Reel URL (private/deleted) or a stub that exits 1 with `HTTP Error 403`. Expect the generic failure line + cookies hint. With `--verbose`, expect yt-dlp's full output.

- [ ] **9. Ctrl-C mid-download (exit 130).** Start `reel-to-wav --verbose '<large-reel-url>'`, press Ctrl-C while yt-dlp is downloading. Expect `reel-to-wav: interrupted`, exit code 130, and no leftover `.wav`.

## Sign-off

- Tester:
- Date:
- yt-dlp version (`yt-dlp --version`):
- ffmpeg version (`ffmpeg -version | head -1`):
```

- [ ] **Step 2: Commit**

```bash
git add tests/manual.md
git commit -m "docs: add manual test checklist covering all exit codes"
```

---

## Task 11: README

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write `README.md`**

```markdown
# reel-to-wav

A tiny bash CLI: paste an Instagram Reel URL, get a `.wav` in `~/Downloads`.

## Install

```
brew install yt-dlp ffmpeg
git clone https://github.com/thisisunkno3n/reel-to-wav.git
ln -s "$PWD/reel-to-wav/reel-to-wav" /usr/local/bin/reel-to-wav   # or add the directory to your PATH
```

`reel-to-wav` requires bash 3.2+ (macOS default), `yt-dlp`, and `ffmpeg`.

## Usage

```
reel-to-wav 'https://www.instagram.com/reel/Cxyz123/'
# → Saved: /Users/you/Downloads/reel-Cxyz123.wav
```

### Flags

- `--cookies <path>` — Netscape-format cookies file for non-public Reels.
- `--verbose` — show full `yt-dlp` / `ffmpeg` output.
- `-h, --help` — usage.
- `-V, --version` — version.

### Cookies (for private / login-gated Reels)

1. Install a browser extension that exports cookies in Netscape format (e.g. "Get cookies.txt").
2. Log in to Instagram, export cookies for `instagram.com` to a file.
3. Pass it explicitly:

   ```
   reel-to-wav --cookies ~/instagram-cookies.txt '<url>'
   ```

   Or set the default once:

   ```
   export REEL_TO_WAV_COOKIES=~/instagram-cookies.txt
   ```

   `--cookies` always overrides the env var.

## Output

- Filename: `reel-<shortcode>.wav` in `~/Downloads`.
- Collisions append ` (2)`, ` (3)`, … up to ` (99)`.
- Audio format follows whatever `yt-dlp -x --audio-format wav` produces (typically 16-bit PCM at the source rate).

## Troubleshooting

| Symptom | Most likely cause | Fix |
| --- | --- | --- |
| `missing dependency 'yt-dlp'` | not installed / not on PATH | `brew install yt-dlp ffmpeg` |
| `not an Instagram Reel URL: …` | wrong site, missing shortcode | use a URL like `https://www.instagram.com/reel/…/` |
| `download failed (yt-dlp exit N)` + `Hint: …may require login` | private/age-gated/rate-limited | set `--cookies` |
| `download failed` + `extractor may be out of date` | yt-dlp's IG extractor is broken | `brew upgrade yt-dlp` |
| `download failed` + `may be private, deleted, or geo-restricted` | the Reel is gone | nothing to do |
| `yt-dlp reported success but no WAV was written` | yt-dlp regression | run with `--verbose` and file a bug |

Re-run with `--verbose` to see the raw `yt-dlp` output.

## Exit codes

`0` success · `1` unexpected · `2` bad usage · `3` missing dep · `4` not an IG Reel URL · `5` collision overflow · `6` no file written · `7` yt-dlp failed · `130` interrupted.

## Scope

v1 is macOS + bash + IG Reels only. See [`docs/superpowers/specs/2026-05-13-reel-to-wav-design.md`](docs/superpowers/specs/2026-05-13-reel-to-wav-design.md) for the full spec.

## Tests

Automated (no network): `bash tests/run_all.sh`.

Manual (one-time / per `yt-dlp` upgrade): walk through [`tests/manual.md`](tests/manual.md).

## License

MIT (or whichever — set before publishing).
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: README with install, usage, cookies, troubleshooting"
```

---

## Task 12: ShellCheck Pass & Final Acceptance

**Files:**
- Modify: `reel-to-wav` (annotate or fix any warnings)

- [ ] **Step 1: Run shellcheck on the script and the test files**

```bash
shellcheck -s bash reel-to-wav tests/test_*.sh tests/run_all.sh tests/lib/*.sh
```

- [ ] **Step 2: For each warning, decide: fix the code, or add an inline disable**

Fix where reasonable. For any remaining warning, add a comment line *above* the offending statement:

```bash
# shellcheck disable=SC2086  # <one-sentence rationale>
```

Common expected warnings and the right call:
- `SC2155` (declare and assign separately) — fix by splitting.
- `SC1090/SC1091` (can't follow source) — already disabled inline in tests.
- `SC2034` (variable assigned but unused) — fix; the script should have no dead globals.

- [ ] **Step 3: Re-run shellcheck until clean (or all warnings annotated)**

```bash
shellcheck -s bash reel-to-wav
```
**Expected:** no output.

- [ ] **Step 4: Run the full test suite one last time**

```bash
bash tests/run_all.sh
```
**Expected:** every test file green; total assertions ≥ ~40.

- [ ] **Step 5: Verify acceptance criteria from spec §11 (offline portion)**

- [ ] §11.2: every exit code in §5.5 is exercised by `tests/test_*.sh` (smoke=2, integration=0/6/7/130, preflight=3, arg_parsing=2, url_validation=4, output_path=5; exit 1 is only triggered by the ERR trap path covered by `tests/manual.md` row 2).
- [ ] §11.3: `bash tests/test_url_validation.sh` passes with no network access.
- [ ] §11.4: `README.md` exists and covers install, usage, env var, cookies workflow, troubleshooting.
- [ ] §11.5: `shellcheck -s bash reel-to-wav` is clean or warnings are documented inline.

- [ ] **Step 6: Run the live happy-path row from `tests/manual.md`** (row 1) to confirm §11.1.

- [ ] **Step 7: Commit final fixes and push**

```bash
git add -A
git commit -m "chore: shellcheck pass and final acceptance run"
git push origin main
```

---

## Done When

- All 12 tasks are complete and committed.
- `bash tests/run_all.sh` is green on a fresh clone.
- `tests/manual.md` row 1 is verified by a human with a real public Reel.
- `https://github.com/thisisunkno3n/reel-to-wav` has the final commit on `main`.
