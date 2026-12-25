# ClashAI-VideoDataset

## Project Overview

ClashAI-VideoDataset is a computer vision and data extraction pipeline designed to convert Clash Royale gameplay footage into structured game-state and action datasets for machine learning research.

The long-term objective is to generate human gameplay demonstrations that can support imitation learning, reinforcement learning, and computer vision evaluation for the ClashAI project.

## Dataset v1

[Download the dataset](./ClashAI_Dataset_v1.zip)

The first dataset was generated from three matches played by Riley.

| Metric | Count |
|---|---:|
| Matches processed | 3 |
| Game-state frames | 3,123 |
| Sampling frequency | 5 FPS |
| Candidate card plays | 73 |
| Visually referenced card plays | 18 |
| Manually marked placements | 17 |
| Reconstructed complete hands with next card | 1,622 |

## Dataset Features

The pipeline extracts the following information where available:

- Match ID and video timestamp
- Remaining game time
- Player elixir
- Four-card hand
- Next card in rotation
- Tower health fractions
- Battlefield unit detections
- Candidate troop identities and team affiliations
- Candidate battlefield coordinates
- Card play candidates
- Mirror card identification

Missing or uncertain values are retained with appropriate provenance or availability indicators.

## Data Processing Pipeline

```text
Raw Gameplay Video
        |
        v
Frame Extraction (5 FPS)
        |
        v
Computer Vision + OCR
        |
        v
Game State Extraction
        |
        +-- Timer and Elixir
        +-- Card Recognition
        +-- Tower HP
        +-- Battlefield Unit Detection
        |
        v
Action Detection and Evidence Fusion
        |
        v
Hand Rotation Reconstruction
        |
        v
Arena Coordinate Mapping
        |
        v
Structured Dataset + Quality Reports
```

## Technical Improvements

### 1. Frame Selection

Evaluated image blur, perceptual hashing, SSIM,
and regional frame differences.

Global image similarity was found to potentially
discard important gameplay changes, including
new troop deployments and changes in elixir.

### 2. Timer Recognition

Identified incorrect timer crop regions and
implemented targeted OCR recovery.

For Match 3, timer coverage increased from
1 to 983 out of 1,021 frames (96.3%).

### 3. Card Recognition

Corrected hand and next-card crop regions without
retraining the existing card recognition model.

In Match 3, low-confidence hand predictions
decreased from 2,058 to 786 after crop correction.

### 4. Action Detection

Combined multiple sources of evidence:

- Elixir expenditure
- OCR card names
- Hand slot changes
- Next-card transitions
- Card rotation consistency

This helps identify potential card deployments
and distinguish them from canceled previews.

### 5. Hand Rotation Reconstruction

Implemented beam search using known deck
identities and card rotation constraints.

This helps recover missing or uncertain card
identities, including cases involving Mirror.

The reconstruction uses full-match observations
and is intended for offline annotation.

### 6. Tower Health Extraction

Improved tower health tracking and introduced
provenance indicators distinguishing measured,
estimated, conditional, and unknown values.

Added safeguards against incorrect king tower
health readings.

### 7. Arena Coordinate Mapping

Implemented arena calibration to transform
pixel coordinates into provisional coordinates
on an 18 x 32 arena grid.

Exact simulator tile correspondence still
requires validation.

## Dataset Structure

```text
ClashAI_Dataset_v1/
├── states.jsonl
├── actions.jsonl
├── actions.csv
├── placements.csv
├── quality.json
├── loader.py
├── export_frames.py
├── README.txt
└── source/
```

| File | Description |
|---|---|
| states.jsonl | Consolidated game-state observations |
| actions.jsonl | Structured candidate action labels |
| actions.csv | Tabular candidate action labels |
| placements.csv | Manually marked placement evidence |
| quality.json | Per-match quality reports |
| loader.py | Python dataset loader |
| export_frames.py | Optional evidence frame extraction |
| source/ | Pipeline code and supporting reports |

## Getting Started

Download and extract `ClashAI_Dataset_v1.zip`.

Open a terminal inside the extracted directory
and run:

```bash
python loader.py
```

The loader checks dataset record counts,
unique action identifiers, and timestamp
alignment.

Example usage:

```python
from loader import rows

states = list(rows("states"))
actions = list(rows("actions"))

print(states[0])
print(actions[0])
```

Reprocessing gameplay requires the source video,
clashvision dependencies, and model weights.

## Current Limitations

Dataset v1 is a provisional dataset intended for
research, evaluation, and integration testing.

- Candidate labels have not been independently
  validated for accuracy or recall.
- Opponent troop recognition remains incomplete.
- Opponent elixir and hidden card information
  are unknown.
- Individual troop HP is currently masked.
- Deployment times and exact simulator tile
  coordinates remain unresolved.
- Missing action labels must not be interpreted
  as confirmed wait actions.
- Offline hand reconstruction uses future
  observations and must not be used directly
  as a causal policy input.
- All three matches come from the same recording.

All records retain their provisional status.
The dataset is not yet verified for direct
policy training.

## Hog 2.6 Compatibility

Dataset v1 was developed using Riley's Mega
Knight–Mirror deck.

The current ClashAI training policy focuses on
Hog 2.6. Consequently, Riley's action labels
cannot be used directly as demonstrations for
the fixed Hog 2.6 action space.

The extraction pipeline will be adapted to
professional Hog 2.6 gameplay to generate
compatible state-action demonstrations.

## Roadmap

- [x] Gameplay frame extraction
- [x] Game-state extraction
- [x] Timer OCR recovery
- [x] Card crop calibration
- [x] Action candidate detection
- [x] Hand rotation reconstruction
- [x] Arena coordinate mapping
- [x] Consolidated dataset v1
- [ ] Adapt the pipeline to Hog 2.6 gameplay
- [ ] Evaluate against an independent CV benchmark
- [ ] Improve opponent troop recognition
- [ ] Validate deployment timing and placement
- [ ] Integrate with the team's training schema
- [ ] Scale dataset generation across more matches

## Project Status

**Dataset version:** v1.0 — Provisional

**Training ready:** No

**Primary focus:** Automated gameplay annotation,
computer vision evaluation, and structured
data generation for ClashAI.
