# ITRTG Generator Event Non-Linear Optimization

A highly optimized C++ tool to calculate and simulate the optimal upgrade path for **Idling to Rule the Gods (ITRTG)** generator events. 

This script uses non-linear optimization techniques to find the best upgrade strategy based on your game variables, saving you time and maximizing your event rewards.

---

## Quick Start (Online Compiler)

Don't want to mess with local environments? You can run the optimizer directly in your browser!

1. **Open an Online Compiler**: Use [C++ Shell](https://cpp.sh/) (or any other C++ compiler supporting **C++23** or newer).
   (Note: some online compilers, such as [Programiz C++ Compiler](https://www.programiz.com/cpp-programming/online-compiler/), do not allow you to choose your compiler version. These will not work for this code.)
3. **Copy the Script**: Paste the code from `EVENT_NAME_YEAR.cpp` into the compiler.
4. **Update `#USER SETTINGS`**:
   - `unlockedPets`: Number of unlocked pets.
   - `DLs`: Number of Dungeon Levels per your stats page.
   - `AL` : Adventure Mode Level per your Adventure Mode stats page (Not Class Levels!)
   - `timeUntilEnd`: Time remaining until the event ends.
   *(Make sure to update these as needed throughout the event!)*
5. **Run the Code**: The first run will time itself out or stop when the score no longer changes drastically. Each block of output shows your **upgrade path** (a long list of comma-separated values) and the **projected score** underneath.
6. **Resume Optimization**: If you want to optimize further, copy the comma-separated values into the `upgradePath` variable (around line 59) in the script. The sim will resume from where it left off.
7. **Get Your Path**: The sim will naturally finish after 10,000 consecutive failed improvements and print a plain, readable upgrade plan. 
   - *Skipping the wait:* If you are happy with a path early, paste the CSV back into `upgradePath` (line 59), set the appropriate flag to `false` (line 62), and run it again to instantly get a readable plan.

> **Note:** The time values printed for each step are relative to the *start* of the script. If you see `28min` followed by `38min`, you wait 10 minutes between purchasing those upgrades.

---

## Running Locally

For maximum performance or endless overnight optimization, run the script locally.

1. **Prerequisites**: Ensure you have an up-to-date compiler supporting **C++23**. Older standards may throw errors. You can use standard tools like `g++`, `clang`, MSVC, or build using the provided `CMakeLists.txt`.
2. **Endless Mode**: Toggle the endless option (around line 63) if you want the program to run for hours finding the absolute best possible path. Otherwise, it ends after 10,000 consecutive failures to improve.
3. **Retrieving Results**: If you manually stop the sim before it finishes naturally, take the best path printed, paste it into `upgradePath` (line 59), recompile, and run again. It will instantly print the readable upgrade guide.

---

## Advanced Settings

Configure these settings inside the script to fine-tune the sim's behavior:

- **Output Interval**: Printing results to the console is slow. Adjust the output interval to reduce console clutter and speed up the sim's execution. Recommended: `3000ms - 5000ms` (3-5 seconds). Very small values will make the program sluggish.
- **Weights**: Prioritize certain event resources over others. Change the weights to score specific outputs more heavily. 
  - *Keep event currency decently higher than other weights, or the sim might ignore it.* Higher relative weights force the sim to produce more of that specific resource.

---

## Scheduling "Busy Times"

The optimizer can account for work meetings, sleeping, or anytime you are away from the game! Pre-schedule your unavailability so the sim can optimize *around* your schedule.

Like output times, these arrays are **relative to the start of your simulation** (in hours).

### Example: Sleeping
If you are starting the simulation at exactly **12:00 PM (Noon)** and plan to sleep from **10:00 PM to 6:00 AM (22:00 - 06:00)**:

```cpp
busyTimesStart = {10, 34, 58, 82};
busyTimesEnd   = {18, 42, 66, 90};
```
* **Explanation:** You are telling the optimizer you'll step away starting in `10` hours (10:00 PM), and you'll be back in `18` hours (6:00 AM). Simply add `24` to each value to repeat it for subsequent days.

---

## OCR Auto-Sync (Local Python Script)

The optional Windows 10/11 companion script reads the fixed 3-by-4 generator
grid even when seasonal item art and backgrounds change. It extracts:

- item names, production levels, speed levels, and resource counts;
- displayed suffixes such as `4.082 million` (stored as `4082000`); and
- the event time remaining.

It updates `currentLevels`, `resourceCounts`, and the four
`EVENT_DURATION_*` constants. Before writing, it checks the first six item names
against the target optimizer so an Easter screenshot cannot accidentally update
a Summer file.

1. **Use 64-bit Python 3.14**: The extractor and native WinRT OCR packages are
   tested with Python 3.14.4.
2. **Install dependencies**:

   ```powershell
   py -m pip install -r requirements-ocr.txt
   ```

3. **Preview a screenshot without changing anything**:

   ```powershell
   py update_from_screenshot.py --dry-run "C:\path\to\screenshot.jpg"
   ```

4. **Update the current-year optimizer** (automatically selected when there is
   exactly one `*_YEAR.cpp` file):

   ```powershell
   py update_from_screenshot.py "C:\path\to\screenshot.jpg"
   ```

   Or select it explicitly:

   ```powershell
   py update_from_screenshot.py --cpp Summer_2026.cpp "C:\path\to\screenshot.jpg"
   ```

Use `--show-ocr` for diagnostic text. `--force` bypasses event-name validation
and should only be used when the target's item names intentionally differ.

---

## Performance and correctness changes (this fork)

`Summer_2026.cpp` carries five changes on top of upstream. Each one is independent,
so any of them can be reverted without affecting the others.

`Christmas_2026.cpp` is the same code with the Christmas item set (Glove, Sock, Hat,
Mantle, Flower, Sphere, Free Exp, Dress, Pet Stones, Research Points, Present, Growth),
the weights used for that event, and the same five changes. The OCR companion script
reads the item names from the target `.cpp`, so it validates a Christmas screenshot
against `Christmas_2026.cpp` correctly.

### 1. Busy-time jump is clamped to the remaining event time (bug fix)

`performUpgrade()` computed the purchase time, then added the rest of the current
busy window. That addition was not clamped to `remainingTime`, so a purchase that
finished inside a rest window credited production for the *whole* remaining window —
including time past the end of the event. Any path whose last upgrade landed on a
busy hour was silently over-scored.

```cpp
// before
timeNeeded = min(timeNeeded, remainingTime);
timeNeeded += timeNeededSeconds[busyLookupIndex];

// after
timeNeeded = min(timeNeeded, remainingTime);
timeNeeded = min(timeNeeded + busyRemainingAt(timeElapsed + timeNeeded), remainingTime);
```

### 2. Busy windows are intervals, not a per-second array

Upstream filled `array<double, TOTAL_SECONDS + 1>` (about 9.3 MB for a 13-day event)
with "seconds until this window ends" for every second inside every window. That is
replaced by a sorted, merged `vector<BusyWindow>` plus `busyRemainingAt()`, which
binary-searches once and then advances a thread-local hint as simulated time moves
forward, so the common case is a single comparison.

Two side effects worth knowing:

- **Windows are now half-open `[start, end)`.** The old loop was `for (s = start; s <= end; ++s)`,
  so a `{12 → 20}` window actually blocked 8 h + 1 s. It now blocks exactly 8 h.
- **Overlapping windows merge** instead of the later window overwriting the earlier one.

### 3. Snapshots are rebuilt from the touched index, not from scratch

Every accepted move used to set `snapshotsValid = false`, discarding all snapshots and
rebuilding the entire path on the next evaluation. `snapshotsValidTo` now records how
far the snapshots are current, and `invalidateSnapshotsFrom(index)` drops only the tail:

```cpp
void invalidateSnapshotsFrom(OptimizationPackage& package, int index) {
    if (index < package.snapshotsValidTo) package.snapshotsValidTo = index;
}
```

A swap at index 200 of a 324-step path now rebuilds 124 steps instead of 324, and moves
near the start are almost free. This is behaviour-preserving: it only avoids recomputation.

### 4. Paths that exceed the speed-level cap score as invalid

Upstream ended the simulation early when a speed upgrade was attempted past level 10,
then scored whatever resources had accumulated — so a path that "cheats" past the cap
could be preferred over a legal one. Such paths now return `-INFINITY_VALUE` from
`evaluatePath()` / `evaluatePathFromSnapshot()` and can never be accepted.

This does change the search landscape: candidates that were previously credited
(and could be accepted) are now rejected, so the optimizer explores a different
trajectory. Final scores stay within ~0.2% of upstream in either direction.

### 5. Undefined behaviour guards on short paths

`tryRemoveUpgrade()`, `tryRotateSubsequences()` and `exhaustRotateSubsequences()`
constructed `uniform_int_distribution` with a negative upper bound when the path was
short (for example `uniform_int_distribution<>(0, pathLength - 2)` with `pathLength < 2`).
Each now sets its `dead*` flag and returns instead.

### Measured results

Built with `g++ -std=c++23 -O2 -pthread` (GCC 16.2, MinGW-w64). Both binaries run with
the same RNG seed and a 3,000-iteration no-improvement budget, so the numbers are
deterministic and repeatable:

| Scenario | Build | Wall | Iterations | Final score |
|---|---|---:|---:|---:|
| Busy windows set (12 h start / 8 h rest) | upstream | 33.0 s | 10,379 | 108.093 |
| Busy windows set | this fork | 51.8 s | 18,959 | **108.230** |
| No busy windows (control) | upstream | 38.8 s | 9,553 | 109.713 |
| No busy windows (control) | this fork | **18.0 s** | 10,699 | 109.526 |

Cost per iteration, which is the figure that matters for a long overnight run:

| Scenario | Upstream | This fork | Change |
|---|---:|---:|---:|
| Busy windows set | 3.18 ms | 2.73 ms | **−14%** |
| No busy windows | 4.07 ms | 1.68 ms | **−59%** |

Wall-clock time depends on how many improvements the search keeps finding — the fork
often runs longer because it is finding better paths, not because it is slower.

### Applying the same changes to other event files

`Summer_2025_MultiThreading.cpp` has the same structure and can take the same five
changes; they were left out of this fork to keep the diff reviewable.
