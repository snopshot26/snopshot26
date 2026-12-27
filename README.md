![SnopShot — Engineer · Electrician, Mechanic and Programmer](docs/snopshot-engineer.gif)

**I’m SnopShot, an engineer. I work with electrical systems, mechanical assemblies and code.**

Put a circuit, a mechanism or a program in front of me and I want to see exactly where the signal, motion or data goes. On GitHub I build tools that make those paths visible, from the geometry of a satellite fix to the route a game character takes across a map.

**At the keyboard** · Python · Go · TypeScript · JavaScript · C#

[**Try SheetShift**](https://snopshot26.github.io/sheetshift/) · [**Run CI Time Machine**](https://snopshot26.github.io/ci-time-machine/) · [Explore GNSS in 3D](https://github.com/snopshot26/GNSS-Triangulation-Engine#run-the-demo) · [Replay a tournament turn](https://github.com/snopshot26/hakaton#replay-one-turn)

## Two experiments you can run in your browser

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
