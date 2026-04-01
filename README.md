# Reaction Time Dataset

A self-collected dataset of human pointing reaction times, created for an AI course project.

## Research Question

Can we predict a person's reaction time based on the visual properties of a target (distance, size, shape, and color)?

## Dataset Description

- **Total samples:** 500
- **Collection method:** Custom pygame-based reaction time game
- **Participant:** Single participant, one session
- **File:** `reaction_data.csv`

## Features

| Feature | Type | Description | Range |
|---------|------|-------------|-------|
| `distance` | Continuous | Euclidean distance (px) from cursor to target center at target appearance | 21.4 – 791.7 |
| `area` | Continuous | Pixel area of the target (px²) | 811.9 – 16900.0 |
| `shape` | Categorical | Target shape: Circle, Square, or Triangle | 3 categories |
| `color` | Categorical | Target color: Red, Blue, Green, or Yellow | 4 categories |
| `reaction_time_ms` | Continuous (target) | Time from target appearance to successful click (ms) | 256.7 – 1345.1 |

## Area Calculation by Shape

- **Circle:** π × r²
- **Square:** (2 × half_side)²
- **Triangle (equilateral):** (3√3 / 4) × r² (where r = circumradius)

## Collection Conditions

- **Hardware:** MacBook (macOS, ARM64), trackpad input
- **Software:** Python 3.11 + pygame 2.6.1
- **Screen:** 1280 × 800 pixels, black background
- **Procedure:** Targets appear one at a time with 500 ms inter-trial delay. Participant clicks each target as fast as possible.
- **Timing:** `time.perf_counter()` for high-resolution measurement
- **Frame rate:** 120 FPS

