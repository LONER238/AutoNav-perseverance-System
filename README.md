# Perseverance AutoNav

A Python simulation of a rover navigating a 15 × 20 grid. How much farther should it travel to avoid rough ground? A* search compares the cost of each route using Manhattan distance and four-directional movement.

![Original and replanned routes after a new obstacle appears](routes.png)

## Results

A normal step costs one unit. Obstacles are impassable.

| Rough cell cost | Steps | Rough cells crossed | Nodes expanded |
|---:|---:|---:|---:|
| 1 | 29 | 4 | 194 |
| 4 | 31 | 0 | 160 |
| 10 | 31 | 0 | 160 |

Two extra steps let the rover avoid four rough cells. When a new obstacle appeared at (9, 14), the rover replanned from (7, 11) and reached the goal in 15 more steps. Five checks verified the start, destination, avoidance of the new obstacle, adjacency of moves and absence of blocked cells on the path.

## Run locally

From the repository folder in a Python environment, run

```bash
python -m pip install -r requirements.txt
python -m jupyter lab Perseverance_AutoNav.ipynb
```

Run the notebook cells in order to reproduce the maps, animations, terrain experiments and route checks.

## Scope

The agent knows the initial map. A scripted change triggers a fresh A* search. The model omits camera perception, localisation uncertainty and rover dynamics. This is a student simulation inspired by NASA’s Perseverance rover.

## Project materials

[Notebook](Perseverance_AutoNav.ipynb) · [Report](Report.pdf) · [Poster](Poster.pdf) · [Word source](Report.docx) · [PowerPoint source](Poster.pptx)

## Team

LUT University · Foundations of Artificial Intelligence and Machine Learning · 2026

- Israt Farabi Orpi — introduction, methods, conclusions and document layout
- Samsun Naher Sumeya — testing, applications and results
