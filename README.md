![SnopShot — satellite navigation, GNSS, telemetry and privacy](docs/snopshot-orbit.gif)

<p align="center">
  <a href="https://github.com/snopshot26/GNSS-Triangulation-Engine"><b>Positioning lab</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/snopshot26/GNSS-Triangulation-Engine#why-geometry-matters"><b>Solver replay</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/snopshot26/veilpipe"><b>Log privacy</b></a>
</p>

## A 60 cm residual. A 58 m position error.

I’m **SnopShot**. I build tools to find out when measurements are misleading.

In my [satellite navigation simulator](https://github.com/snopshot26/GNSS-Triangulation-Engine), I know where the receiver really is. That lets me measure something a receiver in the field usually can't — the distance between its estimate and the truth.

| Eight simulated satellites | Range residual RMS | Position error |
| --- | ---: | ---: |
| Spread across the sky | 1.60 m | **2.17 m** |
| Clustered together | 0.60 m | **58.28 m** |

The second estimate fits the ranges more closely, yet lands much farther away. [Watch the first eight solver updates](https://github.com/snopshot26/GNSS-Triangulation-Engine#why-geometry-matters) to see why. These are intermediate estimates from two seeded experiments with different noise and geometry.

## Other things I measure

- **[Shiftwatch](https://github.com/snopshot26/shiftwatch)** — Can a third of a column disappear while its category mix stays almost unchanged?
- **[Veilpipe](https://github.com/snopshot26/veilpipe)** — How little of a request log do I need to keep to measure latency?
- **[Routebench](https://github.com/snopshot26/routebench)** — When does a more expensive tool earn its cost across 3,000 simulated requests?
- **[DatsJingleBang](https://github.com/snopshot26/hakaton)** — Can a player clear two obstacles and still get out in two steps?
