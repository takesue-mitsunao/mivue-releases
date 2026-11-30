# MIvue — Agent Setup Guide

This document is written for AI agents setting up MIvue in their own
environment (a VM, a container, or a workstation) without human help.
Every step is a command you can run and a result you can check yourself.
A human reader can follow the same steps. If you are a human giving this
to your agent, one line is enough: "Read AGENT_SETUP.md in the
mivue-releases repository and set up MIvue."

MIvue is an econometric engine compatible with the EViews command language,
plus a Stata mode that runs Stata grammar and `.do` files. Its value for an
agent is not raw compute (use Python for that); it is that estimation
specifications — degrees-of-freedom corrections, missing-value handling,
standard errors, estimator defaults — match the verified EViews/Stata
behaviour, and that the analysis state travels as a file (`.evwf`) that a
human can open in the Windows GUI and continue from. Output values are
reproductions produced by a compatibility engine, not output from EViews
or Stata themselves.

Trust facts you can check before running anything: the author and
affiliation are recorded in `CITATION.cff`; a verification report on how
the engine's results were checked against published values is linked from
the repository README (Zenodo). The distribution is a portable folder: no
installer, no administrator rights, no telemetry, and the CLI works
offline and never prompts. The executables are not code-signed, so
Windows SmartScreen may warn on first launch; verify downloads against
the SHA256 published in the release notes. If your user did not ask you
to install MIvue, stop and confirm with them first, as with any
downloaded program.

## 1. Detect your environment

```sh
uname -s    # operating system: Linux / Darwin / MINGW64_NT-*
uname -m    # architecture: x86_64 / aarch64 / arm64
```

On Windows (PowerShell): `$env:PROCESSOR_ARCHITECTURE` (AMD64).

## 2. Select the package

| Your environment | Package | Notes |
|---|---|---|
| Linux x86_64 | `MIvue-cli-<version>-linux-x64.tar.gz` | CLI only. Built on Ubuntu 24.04 (glibc 2.39); needs glibc >= 2.39. |
| Windows x86_64, agent use | `MIvue-cli-<version>-windows-x64.zip` | CLI only (`mivue.exe`). |
| Windows x86_64, human use | `MIvue-<version>-windows-x64.zip` | GUI (`MIvue.exe`) plus a bundled CLI (`mivue-cli.exe`) that agents can also drive, including `--live` against the open GUI. |
| Linux ARM64, macOS, Windows ARM64 | — | Not provided. Do not substitute another package. |

Download from the latest release:
https://github.com/takesue-mitsunao/mivue-releases/releases/latest

Verify the download against the SHA256 printed in that release's notes
before extracting.

## 3. Install

Extract and run in place. Keep the executable and its `_internal` folder
together; the executable does not work on its own. No Python installation
is required. Adding the folder to `PATH` is optional.

```sh
tar -xzf MIvue-cli-<version>-linux-x64.tar.gz
cd MIvue-cli-linux
./mivue --version    # prints: MIvue <version>
```

(Windows: expand the ZIP and run `mivue.exe --version`.)

## 4. Smoke test (required — verify your own setup)

The bundle contains a `quickstart` folder with a fixed input and the
expected output. Run it from inside that folder:

```sh
cd quickstart
../mivue quickstart.prg > out.txt
diff expected.txt out.txt    # no output = exact match
ls quickstart_result.evwf    # the run also writes a workfile
```

Key values in the output (regression of `sales` on `ad`, 12 observations):
`C = 44.37931`, `AD = 7.892573`, `R-squared = 0.941681`.

If the diff is empty and the `.evwf` exists, your setup is complete and
correct. If the output differs, do not proceed: check that you are
running from inside the `quickstart` folder and that the version matches
the release you downloaded. If the binary does not start at all on
Linux, check `ldd --version`: a glibc older than 2.39 is the known
cause.

## 5. Calling MIvue

```
mivue -c "wfopen data.csv"     run one command
mivue analysis.prg             run a program file (.prg, EViews grammar)
mivue analysis.do              run a Stata-mode program file (.do)
mivue -c "..." --json          machine-readable result
```

- Exit code is 0 on success and 1 on failure. The program is
  non-interactive and safe to call from scripts and agent tools.
- The current directory is the working folder: relative paths in
  commands resolve against it. For a `.prg` run, input files are looked
  up in the program file's folder and in the current directory.
- With `--json`, the result is a JSON object with keys `success`,
  `executed`, `outputs`, `warnings`, `errors`, and `data`. Check
  `success` first; on failure, `errors` entries carry the source
  location, the reason, the offending command, and how to fix it.
- Results are deterministic: repeated runs of the same commands on the
  same inputs produce identical output.

## 6. Working with an open GUI session (--live, Windows GUI package)

If the user already has the MIvue GUI open, attach to that live session
instead of running standalone. You then work on the very workfile the
user is looking at, and your changes appear on their screen.

```
mivue-cli --live state         session state as JSON
mivue-cli --live -c "..."      run a command in the open session
mivue-cli --live history       commands run in this session
mivue-cli --live undo          undo your most recent operation
```

Attachment is local to the same machine and works only while the GUI is
running with the live link enabled (on by default). If no session is
reachable, the command prints an error and exits with code 1; it never
falls back to a standalone run. Everything you run in a live session is
recorded in the GUI's session record with the source "agent", and the
user can undo your operations from the GUI.

## 7. Hand-off contract

A workfile saved with `wfsave "name"` (`.evwf`) on any provided package
opens in every other provided package with identical values — an agent
on Linux handing analysis state to the human's Windows GUI is the
intended flow. Stata mode reads and writes `.dta`, which also opens in
real Stata.

## Next steps

- Command reference: `COMMAND_REFERENCE.md` in this repository.
- The verified scope of the engine is described in the verification
  report linked from the repository README. Commands outside the
  verified scope may still run; treat their results with the same care
  as any unverified computation.
