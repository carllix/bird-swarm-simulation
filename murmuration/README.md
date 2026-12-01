<div align="center">
    <h1>Murmuration</h1>
    <p><em>A NetLogo model of a starling murmuration at dusk</em></p>
    <p>
        <img src="https://img.shields.io/badge/NetLogo-7.0.4-8A2BE2" alt="NetLogo 7.0.4"/>
    </p>
    <img src="docs/preview.png" width="1000" alt="Murmuration model"/>
</div>

---

## Description

Murmuration simulates the flock in a video of starlings flying above their roost at sunset. The flock keeps changing shape, packs into a ball, stretches into a ribbon, splits in two and joins back together. None of this is scripted. Every bird follows a few local rules and the shape of the flock comes out of them.

The world is a 2D side view, like the camera in the video. The x axis is horizontal position, the y axis is height, and the world does not wrap.

---

## Features

Every bird follows its `k-neighbors` nearest flockmates, whatever their distance, and turns according to these rules:

| Rule | Description |
| --- | --- |
| Separation | Turn away from a neighbor closer than `minimum-separation`. Takes priority over alignment and cohesion |
| Alignment | Turn toward the average heading of the neighbors |
| Cohesion | Turn toward the center of the neighbors |
| Roost | Turn back when too far from the roost trees |
| Ground | Turn away from the ground and the edges of the world |

Each of the first three rules has its own maximum turn per tick (`max-align-turn`, `max-cohere-turn`, `max-separate-turn`) so the movement stays smooth. The plot shows the polarization of the flock, from 0 (random headings) to 1 (all birds flying the same way).

---

## Project Structure

```
.
├── murmuration.nlogox          # model code, interface and info tab
├── banking-starlings.nlogox3d  # optional 3D banking model
├── experiments/              # BehaviorSpace output for the 2D model
├── docs/                     # PDF report, LaTeX source, and figures
└── reference/                # local source video and screenshot, if available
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

3. Set the sliders or keep the defaults, then click **setup** and **go**.

Open [the PDF report](docs/main.pdf) for the design and experiments. Its LaTeX source is in [docs/main.tex](docs/main.tex). Run `latexmk -pdf -cd docs/main.tex` from this folder to rebuild it.

The original 2D model uses an elliptical steering zone near the roost. This zone is a modeling assumption. The optional [banking model](banking-starlings.nlogox3d) opens in NetLogo 3D 7.0.4. The report and CSVs cover the 2D model.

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
