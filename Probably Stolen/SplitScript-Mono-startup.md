# Unity Mono: retry class lookup when the cache is only partially populated

**Affected build:** `splitc 0.1.0 (f2e39542faeb)`, release profile, Windows x64. Reproduced with Probably Stolen (Unity 2021.3.45f2, Mono). The same no-match branch was present on upstream `master` when checked on December 12, 2026.

## Reproduction

1. From this directory, run `splitc ProbablyStolen.split --profile release -o ProbablyStolen-stock.wasm`. Use a separate output name to preserve any local build.
2. Load the stock module in the timer with the game closed. Launch the game, start a new game with the tutorial enabled, and dismiss the opening overlay.
3. Repeat after quitting and relaunching the game without unloading the autosplitter. For comparison, load the same stock module after the game has reached the tutorial, before dismissing it.

**Expected:** Closing the overlay starts the timer regardless of launch order.

**Observed:** Attaching during startup can log `no Unity class matches metadata names TutorialUIManager`. The timer then fails to start for the rest of that process. Attaching after the class is available works.

## Cause

[`MonoModule.classAnyInImage` in `stdlib/standard.split`](https://github.com/LiveSplit/SplitScript/blob/f2e39542faebf84294f176f6cd088d6744817ae4/stdlib/standard.split#L13002-L13061) scans the image's class cache. It retries an empty cache, but if it visits even one unrelated class and finds no match, it logs the error and awaits `process.closed()`. A nonempty Mono cache does not mean every requested class has loaded.

The generated Unity provider binds the schema before `onAttach` and state polling. Neither a delay in `onAttach` nor error handling in a state read can recover this attachment.

## Proposed upstream fix

Remove the final no-match `else` in `MonoModule.classAnyInImage`. The existing `await nextTick()` at the bottom of the loop already yields before the next scan. The next iteration resets the selection and rereads the cache and bucket table. No new loop, fixed startup delay, or compiler change is needed.

```diff
                 } else if selectedClass != 0 {
                     return MonoClass {
                         address: selectedClass,
                         module: self,
                     }
-                } else {
-                    print(`no Unity class matches metadata names {String.join(names, ", ")}`)
-                    await process.closed()
                 }
             }
             await nextTick()
```

Keep ambiguity, invalid cache sizes, cycle detection, traversal limits, and periodic yields unchanged. Scope this change to Mono; this reproduction does not establish the same behavior for IL2CPP.

A misspelled name would also keep retrying. To preserve useful diagnostics, consider a one-time warning after repeated misses and a capped backoff for long waits. Neither should stop discovery or flood the log.

## Regression coverage

Extend [`tests/mono_metadata_cursor_runtime.mjs`](https://github.com/LiveSplit/SplitScript/blob/f2e39542faebf84294f176f6cd088d6744817ae4/tests/mono_metadata_cursor_runtime.mjs) with a delayed-class fixture:

1. Start with a **nonempty** cache containing only an unrelated class. Let a full scan finish; verify the update yields and the splitter remains pending.
2. Insert the target into an already scanned bucket without restarting the process. Verify binding completes and the fixture reads its expected value (`42`). An empty-cache-only test would pass even before the fix.
3. Close the process while lookup is pending, then attach to a new process. Verify the old scan is cancelled and the new process binds independently.
4. Keep existing work-budget and corrupt-cache checks. Verify two distinct matching classes still produce the ambiguity diagnostic rather than silently selecting one.

## Compiler used for branch builds

The [pinned SplitScript fork](https://github.com/bill876/SplitScript/commit/44bb4920db39650a597f56414341760996be3cb6) applies the change above and adds delayed-class and cancellation tests for both pointer widths. The [workflow](../.github/workflows/probably-stolen.yml) compiles the source directly. The previous local build used a binary patch to retry both generated Mono no-match paths.

Once an upstream release includes the fix, repeat the reproduction with that compiler. Verify both launch orders and restarts before updating the workflow and [local build instructions](Readme.md#rebuilding-locally).
