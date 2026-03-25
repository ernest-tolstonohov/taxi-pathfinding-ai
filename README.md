# Rational Taxi Agent — Grid Pathfinding

Coursework comparing two pathfinding algorithms on a grid-based taxi scenario.
A taxi agent navigates a grid map, picks up passengers, and delivers them — using either **A\*** or **Temperature Field (BFS)** navigation.

## Visualisation

**map_01** — same number of steps (32), but A* scored 4 points higher by avoiding traffic cells.
![A* map_01 passenger 2](assets/astar_map01_p2.png)
![Temperature Field map_01 passenger 2](assets/tf_map01_p2.png)

**map_04** — the starkest result: A* scored +4 in 36 steps, Temperature Field scored -6 in 30 steps. Fewer steps, worse score.
![A* map_04 passenger 1](assets/astar_map04_p1.png)
![Temperature Field map_04 passenger 1](assets/tf_map04_p1.png)

## Algorithms

### A* Search
Finds the optimal path using Manhattan distance as the heuristic. Combines actual cost from start (`g`) and estimated cost to goal (`h = Manhattan distance`). Guaranteed to find the lowest-cost path.

- Free cell cost: `1.0`
- Traffic cell cost: `5.0`
- Walls: impassable

### Temperature Field (BFS Distance Field)
An alternative approach — floods the entire grid outward from the goal using BFS, assigning each cell a "temperature" equal to its hop-distance to the goal. The agent then greedily follows the coolest neighbour.

- Phase 1: BFS from goal fills the entire grid
- Phase 2: Agent follows steepest descent (lowest temperature neighbour)

## Results

Both algorithms run on all 5 maps. A* consistently scores higher by avoiding traffic cells; Temperature Field explores 2–3× more nodes but could scale better with many agents sharing one field.

| Map | Algorithm | Score | Steps | Nodes Expanded | Delivered |
|---|---|---|---|---|---|
| map_01 | A* | +4 | 32 | 54 | 2/2 |
| map_01 | Temp Field | +0 | 32 | 144 | 2/2 |
| map_02 | A* | +0 | 0 | 6 | 0/2 |
| map_02 | Temp Field | +0 | 0 | 34 | 0/2 |
| map_03 | A* | +11 | 29 | 52 | 2/2 |
| map_03 | Temp Field | +7 | 29 | 176 | 2/2 |
| map_04 | A* | +4 | 36 | 78 | 2/2 |
| map_04 | Temp Field | **-6** | 30 | 156 | 2/2 |
| map_05 | A* | +15 | 37 | 77 | 3/3 |
| map_05 | Temp Field | +13 | 35 | 276 | 3/3 |

**Key finding:** map_04 shows the clearest tradeoff — Temperature Field took 6 fewer steps but scored 10 points lower by passing through traffic cells. A* took the longer detour and won on score.

**map_02** (isolated start): both algorithms correctly returned 0 deliveries — confirms proper unreachability handling.

## Scoring

| Event | Points |
|---|---|
| Move to free cell | −1 |
| Move to traffic cell | −5 |
| Passenger delivered | +20 |

## Maps

| Map | Size | Type | Description |
|---|---|---|---|
| `map_01` | 7×7 | Hand-crafted | Two narrow corridors |
| `map_02` | 7×7 | Hand-crafted | Ring-road with isolated start |
| `map_03` | 8×8 | Hand-crafted | Open map, multiple valid routes |
| `map_04` | 7×7 | Random seed=42 | Moderate density |
| `map_05` | 8×8 | Random seed=99 | High density, 3 passengers |

## Scalability

A* runs independently for every agent — 1,000 taxis going to the same airport means 1,000 separate pathfinding calculations. Temperature Field solves this differently: the field is built **once** for a destination and reused by all agents simultaneously. For high-demand destinations (airports, train stations, business districts) this is far more efficient.

However, A* still wins on route quality because it accounts for traffic costs. Temperature Field only counts hops, so it can choose a shorter path that passes through expensive traffic cells.

## Hybrid Approach

The two algorithms are not competitors — they complement each other. An optimal dispatch system would use both:

- **Temperature Field** for rough navigation when many agents share the same destination — build once, serve thousands
- **A\*** for individual or urgent trips where precise cost optimisation matters, or for final route refinement near the destination

Neither algorithm is universally better. The right choice depends on the number of agents, uniqueness of the route, and whether traffic avoidance is critical.

## Setup

```bash
pip install numpy matplotlib
jupyter notebook main.ipynb
```

## Project Structure

```
├── main.ipynb       # All algorithm implementations and scenario runs
├── maps/            # JSON map files (grid, passengers, start position)
└── requirements.txt
```

## Author

Ernest Tolstonohov — BSc Computer Science