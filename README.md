# Matrix-Falling-Letters

A terminal-independent visual simulation that renders falling character streams and fading trails into PNG frames using Go.

## Overview

The program maintains a collection of animated character particles. Each frame updates particle positions and opacity, draws the characters and their trails onto an image context, and saves the resulting frame as a PNG file.

The current implementation uses a fixed-size canvas and a bounded frame loop. It can also be stopped early by pressing Enter in the terminal.

## Features

- 800 × 600 rendering canvas.
- 100 independently moving character particles.
- Randomized character selection and fall speeds.
- Fading particle trails.
- PNG frame output.
- Configurable simulation constants in `main.go`.

## Technology

- **Language:** Go
- **Graphics:** [gg](https://github.com/fogleman/gg)
- **Output:** PNG image sequence
- **Optional video assembly:** [FFmpeg](https://ffmpeg.org/)

## Repository structure

```text
Matrix-Falling-Letters/
├── main.go
├── matrix.mp4
├── README.md
└── LICENSE
```

The generated `output/` directory is created locally when running the simulation; it is not included in the repository.

## Prerequisites

- Go installed and available on your `PATH`.
- Git.
- FFmpeg only if you want to assemble the generated frames into a video.

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/LousyCake/Matrix-Falling-Letters.git
   cd Matrix-Falling-Letters
   ```

2. Initialize a Go module:

   ```bash
   go mod init github.com/LousyCake/Matrix-Falling-Letters
   ```

3. Install the graphics dependency:

   ```bash
   go get github.com/fogleman/gg
   ```

4. Create the frame output directory:

   ```bash
   mkdir -p output
   ```

## Run

```bash
go run main.go
```

The program writes numbered PNG frames to `output/`. The simulation is configured for a maximum of 200 frames and targets approximately 30 frames per second. Press Enter in the terminal to stop it early.

## Configuration

The simulation parameters are constants near the top of `main.go`.

| Parameter | Purpose |
|---|---|
| `width`, `height` | Output canvas dimensions |
| `maxFrames` | Maximum number of frames |
| `numParticles` | Number of falling characters |
| `minFallSpeed`, `maxFallSpeed` | Particle speed range |
| `fadeRate` | Particle opacity reduction |
| `trailLength` | Maximum stored trail points |
| `outputDir` | Directory used for generated frames |

## Assemble frames into a video

With FFmpeg installed, run the following command from the repository root:

```bash
ffmpeg -framerate 30 -i output/frame_%03d.png -c:v libx264 -pix_fmt yuv420p matrix_animation.mp4
```

Ensure the output directory contains the expected numbered frames before running the command.

## License

See [LICENSE](./LICENSE) for license terms.
