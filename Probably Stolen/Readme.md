# Autosplitter for Probably Stolen

- Starts when you dismiss the opening tutorial with **Close Overlay**.
- Finishes when the buyout ending starts, whether you pay cash or pay off the mortgage.

## Installation

Set up one split for the ending. Start a new game with the tutorial enabled so the opening overlay appears.

### SplitScript (WebAssembly)

Load `ProbablyStolen.wasm` in a timer with an Auto Splitting Runtime that supports WebAssembly GC. The module targets the Windows x64 Mono build of the game.

#### Download a branch build

In [GitHub Actions](https://github.com/bill876/autosplitters/actions/workflows/probably-stolen.yml), select a successful **Build Probably Stolen** run for your branch and commit. Download the **ProbablyStolen** artifact while signed in, extract the ZIP, and load `ProbablyStolen.wasm` in your timer.

Pushes to any branch that change a `.split` file in this directory or the [workflow](../.github/workflows/probably-stolen.yml) trigger a build. Once the workflow is on the default branch, you can also select **Run workflow** and choose a branch. Builds upload artifacts only.

#### Rebuilding locally

Install a current stable Rust toolchain with [rustup](https://rustup.rs/). From this directory, run the following commands in PowerShell. The temporary install directory keeps your existing `splitc` on PATH unchanged.

```powershell
$tools = Join-Path $env:TEMP 'probably-stolen-tools'
cargo +stable install --root $tools --git https://github.com/bill876/SplitScript.git --rev 44bb4920db39650a597f56414341760996be3cb6 --locked --bin splitc splitscript
& "$tools\bin\splitc.exe" ProbablyStolen.split --profile release -o ProbablyStolen.wasm
```

To recompile automatically as you edit, run the following in the same session.

```powershell
& "$tools\bin\splitc.exe" watch ProbablyStolen.split --profile release -o ProbablyStolen.wasm
```

The [pinned fork](https://github.com/bill876/SplitScript/commit/44bb4920db39650a597f56414341760996be3cb6) retries Mono class lookup during startup. Its output needs no binary patch. See the [Mono startup notes](SplitScript-Mono-startup.md) for reproduction steps and regression tests.
