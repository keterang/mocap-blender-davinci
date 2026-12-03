# Mocap to Blender to DaVinci Resolve

![Status: work in progress](https://img.shields.io/badge/status-work%20in%20progress-yellow)
![Stage: capture](https://img.shields.io/badge/stage-1%20of%203%3A%20capture-orange)
![Suit: Rokoko Smartsuit Pro II](https://img.shields.io/badge/suit-Smartsuit%20Pro%20II-blue)

A log of figuring out the Rokoko motion capture suit and gloves, bringing the animation into Blender, and finishing in DaVinci Resolve.

[Timeline](docs/timeline.md) · [Thought process](docs/thought-process.md) · [1. Capture](docs/01-capture.md) · [2. Blender](docs/02-blender.md) · [3. DaVinci Resolve](docs/03-davinci.md) · [Log](log/2026-12-03.md) · [Sources](docs/sources.md)

| Suit | Gloves |
|---|---|
| ![Suited up](media/2026-12-03_123332_suited-up.jpg) | ![Glove powered](media/2026-12-03_121949_glove-powered-green.jpg) |

## Table of contents

- [The pipeline](#the-pipeline)
- [How to read this repository](#how-to-read-this-repository)
- [Where it stands](#where-it-stands)
- [Equipment](#equipment)
- [Roadmap](#roadmap)
- [Open questions](#open-questions)
- [Repository layout](#repository-layout)
- [License](#license)

## The pipeline

```mermaid
flowchart LR
    A[Smartsuit Pro II] --> C[Rokoko Studio]
    B[Smartgloves] --> C
    C --> D[Blender]
    D --> E[DaVinci Resolve]
```

DaVinci Resolve does the post effects work, the job people often use After Effects for. After Effects itself is not part of this pipeline. (**Told**)

## How to read this repository

| Tag | Meaning |
|---|---|
| **Told** | From my own description of the project |
| **Photo** | Visible in a photo in [`media/`](media/README.md) |
| **Source** | From a page listed in [`docs/sources.md`](docs/sources.md) |
| **Inferred** | A reasonable reading of the evidence that I have not confirmed |
| **Plan** | Not done yet |

## Where it stands

| Stage | State |
|---|---|
| Suit and gloves in hand | Done (**Photo**) |
| Glove powered, light green | Done (**Photo**) |
| Suit worn, straps fastened | Done (**Photo**) |
| Rokoko Studio connected | Not documented |
| First take recorded | Not documented |
| Blender | Not documented |
| DaVinci Resolve | Not reached (**Told**) |

## Equipment

| Item | Detail | Tag |
|---|---|---|
| Suit | Rokoko Smartsuit Pro II | Photo |
| Gloves | Rokoko Smartgloves; generation not confirmed | Photo |
| Cable | Red USB cable with a right-angle plug at the glove | Photo |
| Base layer | Close-fitting Avalanche top and bottoms | Photo |
| Software | Rokoko Studio, Blender, DaVinci Resolve; versions not recorded | Told |

## Roadmap

**Stage 1: capture**
- [x] Unbox
- [x] Try on gloves and suit
- [ ] Measure and create an actor profile
- [ ] Set up Wi-Fi and power
- [ ] Calibrate
- [ ] Record a range-of-motion take

**Stage 2: Blender**
- [ ] Export a take
- [ ] Import and check scale and frame rate
- [ ] Retarget to a character
- [ ] Clean up

**Stage 3: DaVinci Resolve**
- [ ] Render an image sequence
- [ ] Composite and grade
- [ ] Deliver a finished shot

## Open questions

- [ ] Smartgloves or Smartgloves II?
- [ ] When did the gear arrive, and had I captured anything before Dec 3, 2026?
- [ ] Which character will I retarget to?
- [ ] Software versions and computer.

## Repository layout

```text
mocap-blender-davinci/
├── README.md
├── docs/
│   ├── timeline.md
│   ├── thought-process.md
│   ├── 01-capture.md
│   ├── 02-blender.md
│   ├── 03-davinci.md
│   └── sources.md
├── log/
│   ├── TEMPLATE.md
│   └── 2026-12-03.md
└── media/         (12 photos, indexed)
```

## License

No license chosen yet. Not affiliated with Rokoko, the Blender Foundation or Blackmagic Design.
