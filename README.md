![SnopShot — Engineer · Electrician, Mechanic and Programmer](docs/snopshot-engineer.gif)

**I’m SnopShot, an engineer. I work with electrical systems, mechanical assemblies and code.**

Put a circuit, a mechanism or a program in front of me and I want to see exactly where the signal, motion or data goes. On GitHub I build tools that make those paths visible, from the geometry of a satellite fix to the route a game character takes across a map.

**At the keyboard** · Python · Go · TypeScript · JavaScript · C#

[**Run CI Time Machine**](https://snopshot26.github.io/ci-time-machine/) · [Explore the 3D simulator](https://github.com/snopshot26/GNSS-Triangulation-Engine#run-the-demo) · [Replay a tournament turn](https://github.com/snopshot26/hakaton#replay-one-turn)

## Why does halving an eight-minute test save zero time?

[![CI Time Machine shows why cutting four minutes of parallel work saves zero wall time until the build also gets faster.](https://raw.githubusercontent.com/snopshot26/ci-time-machine/main/assets/timeline.gif)](https://snopshot26.github.io/ci-time-machine/)

**[CI Time Machine](https://github.com/snopshot26/ci-time-machine) · JavaScript · Graph algorithms**

Sometimes you still wait exactly ten minutes. I built a timeline that shows which jobs control the finish time. Give it a seven-minute deadline and it works backwards, identifying the upgrades you cannot skip and the cheapest combination that meets your target.

The planner considers up to **65,536 combinations** of upgrades. I check it against an independent exhaustive search on small graphs. The whole app runs in a single offline HTML file.

[Drag the timeline](https://snopshot26.github.io/ci-time-machine/) · [Read the solver](https://github.com/snopshot26/ci-time-machine/blob/main/src/engine.mjs) · [Check the tests](https://github.com/snopshot26/ci-time-machine/blob/main/test/solver.test.mjs)

## Two more problems I like

| [GNSS Engine](https://github.com/snopshot26/GNSS-Triangulation-Engine) | [DatsJingleBang](https://github.com/snopshot26/hakaton) |
| --- | --- |
| [![Satellite geometry changes the position estimate](https://raw.githubusercontent.com/snopshot26/GNSS-Triangulation-Engine/main/docs/cover.gif)](https://github.com/snopshot26/GNSS-Triangulation-Engine#why-geometry-matters) | [![A bot plots an escape around two obstacles](https://raw.githubusercontent.com/snopshot26/hakaton/main/docs/cover.gif)](https://github.com/snopshot26/hakaton#replay-one-turn) |
| **How can a receiver be 58 metres off when its measurements fit within a metre?** I brought three numerical solvers into a 3D workspace. After 20 iterations in one simulation, the RMS residual was 0.60 m and the position was still 58.28 m off. The solver hadn’t converged. | **Can a bot reach two targets and still escape?** I use breadth-first search to find a way out, then reserve moves so teammates can plan around each other. In the replay the bot needs exactly two steps. |
| Python · TypeScript · Three.js<br>[Inspect the experiment](https://github.com/snopshot26/GNSS-Triangulation-Engine/blob/main/backend/experiments/RESULTS.md) | Python · Pathfinding · Team coordination<br>[Read the planner](https://github.com/snopshot26/hakaton/blob/main/src/planner.py) |

## Small tools with reproducible experiments

**[Routebench](https://github.com/snopshot26/routebench#run-the-benchmark) · Online learning**  
I gave four policies the same 3,000 synthetic requests and tracked every decision. On the included seed, learning separately by task type raised success from **66.43% to 89.83%** over one global ranking. [Change the assumptions](https://github.com/snopshot26/routebench/blob/main/examples/support.json) and see when the advantage disappears.

**[Shiftwatch](https://github.com/snopshot26/shiftwatch#reproduce-a-drift-alert) · Data quality**  
One column in the sample barely changes its distribution, yet a third of its values go missing. I measure missingness separately from distribution drift and turn the comparison into a standalone HTML report.

**[Veilpipe](https://github.com/snopshot26/veilpipe#try-it-with-two-events) · Go · Streaming**  
A command-line tool for keeping a stable output schema as JSON logs evolve. Pipe in events, select the fields you want and send the result straight into the next process. [See what happens to malformed input](https://github.com/snopshot26/veilpipe/blob/main/main_test.go).
