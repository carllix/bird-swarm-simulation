<div align="center">
    <h1>Murmuration</h1>
    <p><em>A NetLogo model of a starling murmuration at dusk, with topological flocking, falcon attacks and waves of agitation</em></p>
    <p>
        <img src="https://img.shields.io/badge/NetLogo-7.0.4-8A2BE2" alt="NetLogo 7.0.4"/>
        <img src="https://img.shields.io/badge/BehaviorSpace-experiments-blue" alt="BehaviorSpace"/>
    </p>
    <img src="docs/preview.png" width="1000" alt="Murmuration model"/>
</div>

---

## Description

Murmuration simulates the flock in a video of starlings flying above their roost at sunset. The flock keeps changing shape, packs into a ball, stretches into a ribbon, splits in two and joins back together. None of this is scripted. Every bird follows a few local rules and the shape of the flock comes out of them.

The world is a 2D side view, like the camera in the video. The x axis is horizontal position, the y axis is height, and the world does not wrap.

---

## Features

**Starlings**

| Rule | Description |
| --- | --- |
| Separation | Turn away from a neighbor closer than `minimum-separation`. Takes priority over alignment and cohesion |
| Alignment | Turn toward the average heading of the neighbors |
| Cohesion | Turn toward the center of the neighbors |
| Roost attraction | Turn back when farther than `roost-radius` from the roost |
| Boundaries | Turn away from the ground and the edges of the world |

Each rule has its own maximum turn per tick (`max-align-turn`, `max-cohere-turn`, `max-separate-turn`) so the movement stays smooth.

**Neighbors**

| Mode | Neighbors |
| --- | --- |
| Topological (default) | The `k-neighbors` nearest birds, whatever their distance |
| Metric | Every bird within `vision-radius` |

**Falcons and waves of agitation**

Falcons circle the flock and go after birds on the edge. A starling that sees a falcon within `predator-vision` turns away and panics. Panic spreads to its neighbors and fades by `panic-decay` every tick. Panicked birds are drawn darker, so a dark band runs through the flock away from the falcon, like in the video. **attack!** sends the falcons in manually.

**Plots**

| Measure | Meaning |
| --- | --- |
| Polarization | How aligned the flock is, from 0 (random headings) to 1 (same heading) |
| Cluster count | Number of separate groups |
| Mean nearest-neighbor distance | How tightly packed the flock is |
| Starlings caught | Total birds taken by falcons |

---

## Project Structure

```
.
├── murmuration.nlogox   # model code, interface and info tab
├── experiments/         # BehaviorSpace output
└── docs/                # report and screenshots
```

---

## Dependencies

- NetLogo 7.0.4 or newer (NetLogo 6 cannot open `.nlogox` files)

---

## How to Run

1. Clone the repository

   ```bash
   git clone https://github.com/carllix/bird-swarm-simulation.git
   cd bird-swarm-simulation
   ```

2. Open `murmuration.nlogox` in NetLogo.

3. In the interface:
   1. Set the sliders, or keep the defaults.
   2. Click **setup**, then **go**.
   3. Click **attack!** to send the falcons in.

### Experiments

Open **Tools > BehaviorSpace** and run one of the experiments. Results are saved to `experiments/`.

| Experiment | Varied | Measured |
| --- | --- | --- |
| Topological vs. metric | `topological?`, with falcons | Cluster count, polarization |
| Number of neighbors | `k-neighbors` = 1, 3, 7, 15 | Polarization, mean nearest-neighbor distance |
| Number of falcons | `num-falcons` = 0, 1, 2 | Cluster count, starlings caught |

---

## Authors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/rizalkhairan">
        <img src="https://avatars.githubusercontent.com/rizalkhairan" width="100" style="border-radius: 50%;" /><br />
        <span><b>Syahrizal Bani Khairan</b></span><br/>
        <p>13523063</p>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/carllix">
        <img src="https://avatars.githubusercontent.com/carllix" width="100" style="border-radius: 50%;" /><br />
        <span><b>Carlo Angkisan</b></span><br/>
        <p>13523091</p>
      </a>
    </td>
  </tr>
</table>
