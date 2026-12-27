![SnopShot — Engineer · Electrician, Mechanic and Programmer](docs/snopshot-engineer.gif)

# SnopShot · Engineer

**Electrician, mechanic and programmer.** I build tools for the moment a measurement stops making sense. Start with your own current trace, CAD part or Python script.

| On the bench | Try it on your own work |
| --- | --- |
| [![Current traces from two firmware builds](https://raw.githubusercontent.com/snopshot26/coulombtrail/main/assets/current.gif)](https://snopshot26.github.io/coulombtrail/) | **[CoulombTrail](https://snopshot26.github.io/coulombtrail/) · Electronics**<br>Was the operation more expensive, or did it run more often? Compare two traces by GPIO marker. [Independent check on 7.96 million current samples](https://github.com/snopshot26/coulombtrail/blob/main/FIELD-CHECK.md).<br>[Download the CLI](https://github.com/snopshot26/coulombtrail/releases/latest) · [Go and WebAssembly](https://github.com/snopshot26/coulombtrail) |
| [![Original bracket and a cutout with the same rib and bore](https://raw.githubusercontent.com/snopshot26/ribcut/main/assets/coupon.gif)](https://snopshot26.github.io/ribcut/) | **[RibCut](https://snopshot26.github.io/ribcut/) · Mechanics**<br>Test the insert hole with its actual rib and base. [Open three bore sizes in one 3MF](https://github.com/snopshot26/ribcut/releases/download/v0.2.0/bracket.3mf). The layout passed a PrusaSlicer round trip. Physical fit is untested.<br>[Get the FreeCAD macro](https://github.com/snopshot26/ribcut/releases/latest) · [Geometry tests](https://github.com/snopshot26/ribcut) |
| [![Recorded probe delay with a task burst and with four workers](https://raw.githubusercontent.com/snopshot26/wakeframe/main/assets/queue.gif)](https://snopshot26.github.io/wakeframe/) | **[Wakeframe](https://snopshot26.github.io/wakeframe/) · Programming**<br>During one SQLite query, event-loop delay peaked at 333 ms while p99 stayed near 2 ms. [Reproduce the experiment](https://github.com/snopshot26/wakeframe#when-p99-misses-the-freeze) and catch similar pauses in CI.<br>[Get the Python wheel](https://github.com/snopshot26/wakeframe/releases/latest) · [CPython profiler](https://github.com/snopshot26/wakeframe) |

**Tried one on your own data?** Tell me what you expected, what happened and which step took the most effort. Leave private data out of public issues. [CoulombTrail](https://github.com/snopshot26/coulombtrail/issues/new) · [RibCut](https://github.com/snopshot26/ribcut/issues/new) · [Wakeframe](https://github.com/snopshot26/wakeframe/issues/new)

<details>
<summary><strong>How I’d track down two missing millimetres of travel</strong></summary>

A motor turns, the encoder counts, the controller reports success. So why is the carriage two millimetres short?

- **At the terminals** I check the supply under load and follow the encoder pulses all the way to the controller. A steady reading at idle tells me little about the instant the motor starts.
- **At the carriage** I approach the same mark from opposite directions. If the shaft turns before the carriage moves, I look for play in the drive.
- **In the code** I compare the commanded distance, the recorded counts and the measured travel. An error that grows with distance sends me back to the conversion from pulses to millimetres.

</details>

## Two bugs you can trace in a browser

<table>
<tr>
<th width="50%"><a href="https://snopshot26.github.io/commitgap/">CommitGap</a></th>
<th width="50%"><a href="https://snopshot26.github.io/rowproof/">RowProof</a></th>
</tr>
<tr>
<td><a href="https://snopshot26.github.io/commitgap/"><img src="https://raw.githubusercontent.com/snopshot26/commitgap/main/assets/commitgap.gif" width="100%" alt="Row 42 becomes visible first and the reader skips row 41"></a></td>
<td><a href="https://snopshot26.github.io/rowproof/"><img src="https://raw.githubusercontent.com/snopshot26/rowproof/main/assets/rowproof.gif" width="100%" alt="Filtering moves B006 to the top and saving it changes A001"></a></td>
</tr>
<tr>
<td valign="top"><strong>Where did record 41 go?</strong><br><br>The transaction that inserted 42 committed first. I tested three PostgreSQL readers with and without a restart. In <strong>3 of the 6 runs</strong> where 41 committed, the reader missed it after two polls. Switch from Memory to Ledger in the replay to see what survives a restart.</td>
<td valign="top"><strong>Why did editing B006 change A001?</strong><br><br>The table saved by screen position. I used Playwright to reload the page and check every row. Saving by position changed the wrong row in <strong>3 of 4 cases</strong>. Saving by ID passed all four. Try removing actions until only the filter remains.</td>
</tr>
<tr>
<td><a href="https://snopshot26.github.io/commitgap/"><strong>Replay the race ↗</strong></a> · <a href="https://github.com/snopshot26/commitgap">Run the lab</a></td>
<td><a href="https://snopshot26.github.io/rowproof/"><strong>Try the table ↗</strong></a> · <a href="https://github.com/snopshot26/rowproof">Run the tests</a></td>
</tr>
</table>

## Planning cuts and build times

<table>
<tr>
<th width="50%"><a href="https://snopshot26.github.io/sheetshift/">SheetShift</a></th>
<th width="50%"><a href="https://snopshot26.github.io/ci-time-machine/">CI Time Machine</a></th>
</tr>
<tr>
<td valign="middle"><a href="https://snopshot26.github.io/sheetshift/"><img src="https://raw.githubusercontent.com/snopshot26/sheetshift/main/assets/sheetshift.gif" alt="120 signs rearrange onto ten sheets instead of fifteen" width="100%"></a></td>
<td valign="middle"><a href="https://snopshot26.github.io/ci-time-machine/"><img src="https://raw.githubusercontent.com/snopshot26/ci-time-machine/main/assets/timeline.gif" alt="The workflow takes ten minutes even when unit tests finish four minutes earlier" width="100%"></a></td>
</tr>
<tr>
<td valign="top"><strong>Can 2 mm save five sheets?</strong><br><br>In the sample order, trimming one sign design from 603 to 601 mm gets all 120 signs onto <strong>10 sheets instead of 15</strong>. I combined exact row packing with binary search to find the smallest allowed change.</td>
<td valign="top"><strong>Why does halving an eight-minute test save zero time?</strong><br><br>A longer branch still takes ten minutes. I built a planner that works backwards from a deadline, searching up to <strong>65,536 combinations</strong> to find the lowest-effort set of upgrades.</td>
</tr>
<tr>
<td><a href="https://snopshot26.github.io/sheetshift/"><strong>Move the slider ↗</strong></a> · <a href="https://github.com/snopshot26/sheetshift/blob/main/src/solver.mjs">Packing algorithm</a></td>
<td><a href="https://snopshot26.github.io/ci-time-machine/"><strong>Drag the timeline ↗</strong></a> · <a href="https://github.com/snopshot26/ci-time-machine/blob/main/src/engine.mjs">Graph solver</a></td>
</tr>
</table>

Both run offline in a single HTML file. To check the shortcuts in the algorithms, I compare them with exhaustive searches on [250 small orders](https://github.com/snopshot26/sheetshift/blob/main/test/solver.test.mjs) and [20 dependency graphs](https://github.com/snopshot26/ci-time-machine/blob/main/test/solver.test.mjs).

## Navigation and game programming

| [GNSS Engine](https://github.com/snopshot26/GNSS-Triangulation-Engine) | [DatsJingleBang](https://github.com/snopshot26/hakaton) |
| --- | --- |
| [![Satellite geometry changes the position estimate](https://raw.githubusercontent.com/snopshot26/GNSS-Triangulation-Engine/main/docs/cover.gif)](https://github.com/snopshot26/GNSS-Triangulation-Engine#why-geometry-matters) | [![A bot plots an escape around two obstacles](https://raw.githubusercontent.com/snopshot26/hakaton/main/docs/cover.gif)](https://github.com/snopshot26/hakaton#replay-one-turn) |
| **How can a receiver be 58 metres off when its RMS residual is under a metre?** I brought three numerical solvers into a 3D workspace. After 20 iterations in one simulation, the RMS residual was 0.60 m and the position was still 58.28 m off. The solver hadn’t converged. | **Can a bot reach two targets and still escape?** I use breadth-first search to find a way out, then reserve moves so teammates can plan around each other. Run the offline replay with <code>--map</code> to follow the two-step escape. |
| Python · TypeScript · Three.js<br>[Inspect the experiment](https://github.com/snopshot26/GNSS-Triangulation-Engine/blob/main/backend/experiments/RESULTS.md) | Python · Pathfinding · Team coordination<br>[Read the planner](https://github.com/snopshot26/hakaton/blob/main/src/planner.py) |

## Small tools with reproducible experiments

**[Routebench](https://github.com/snopshot26/routebench#run-the-benchmark) · Online learning**  
I gave four policies the same 3,000 synthetic requests and tracked every decision. On the included seed, learning separately by task type raised success from **66.43% to 89.83%** over one global ranking. [Break it down by task](https://github.com/snopshot26/routebench#find-costly-mistakes-by-task) to see where the difference comes from.

**[Shiftwatch](https://github.com/snopshot26/shiftwatch#reproduce-a-drift-alert) · Data quality**  
In the sample, the mix of known channels barely changes. The share of missing values jumps from **0% to 33.75%**. My offline report checks both so a healthy-looking distribution can’t hide a broken feed.

**[Veilpipe](https://github.com/snopshot26/veilpipe#try-it-with-two-events) · Go · Streaming**  
A command-line tool for keeping a stable output schema as JSON logs evolve. Pipe in events, select the fields you need and [require every selected key](https://github.com/snopshot26/veilpipe#require-every-selected-field) when completeness matters. [See what happens to malformed input](https://github.com/snopshot26/veilpipe/blob/main/main_test.go).
