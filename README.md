# Objectville

A tick-based city simulation written in Java. Objectville reads a grid map from a text file, then simulates utilities (electricity, water, internet), public services (police, hospital, school) and the resource exchange between housing, commercial and industrial zones. Every tick is logged to the console.

The project is built around an object-oriented design: an abstract `Cell` hierarchy, polymorphic zone behavior and separate distributor classes for each simulation phase.

## Features

- Text-based map loading (`E`, `R`, `H`, `I`, `C`, `P`, `W`, `T`, `F`, `D`, `S`)
- Utility distribution over the road network using BFS (capacity of 100 per provider)
- Radius-based service coverage (Euclidean distance)
- Zone levels (0–3) that go up or down depending on utilities, services and resources
- Resource cycle between zones: population → goods → lifestyle
- Per-tick console log of services, utilities, resources, production and level changes

## Requirements

- JDK 11 or newer (no external libraries, no build tool)

## Build and run

From the repository root:

```bash
# Compile
mkdir -p bin
javac -d bin $(find objectville -name "*.java")

# Run: java -cp bin objectville.Main <map file> <number of ticks>
java -cp bin objectville.Main map00.txt 10
```

On Windows (PowerShell):

```powershell
mkdir bin -Force
javac -d bin (Get-ChildItem -Recurse -Filter *.java objectville | ForEach-Object FullName)
java -cp bin objectville.Main map00.txt 10
```

Both arguments are required. If fewer than two arguments are given, the program exits without output.

Redirect the log to a file if needed:

```bash
java -cp bin objectville.Main map00.txt 10 > output.txt
```

## Map format

A map is a plain text file. Each line is a row, each character is a cell, and all rows must have the same length. Any other character throws an `objectvilleException`.

| Symbol | Cell | Notes |
| ------ | ---- | ----- |
| `E` | Empty | Not connectable |
| `R` | Road | Connects zones and providers |
| `H` | Housing zone | Produces **population** |
| `I` | Industrial zone | Produces **goods** |
| `C` | Commercial zone | Produces **lifestyle** |
| `P` | Power plant | Electricity, capacity 100 |
| `W` | Water station | Water, capacity 100 |
| `T` | Internet hub | Internet, capacity 100 (industrial zones do not receive internet) |
| `F` | Police station | Security, radius 5 |
| `D` | Hospital | Health, radius 3 (housing only) |
| `S` | School | Education, radius 4 (housing only) |

Example map (`map00.txt`, 10 × 20):

```
EEEEEEEEEEEESRHHHHRE
EEETREEEEEEEFRHHHHRE
EEEWRCCCCIIIIRHHHHRE
EEEPRCCCCIIIIRHHHHRD
RRRRRRRRRRRRRRRRRRRR
EEESRCCHHRIIEERSHHRE
EEETRCCHHRIIEERFHHRE
EEEWRCCHHRIIEERDCCRE
EEEPRCCHHRIIEERHCCRE
RRRRRRRRRRRRRRRRRRRE
```

## How a tick works

For every tick, `Simulation` runs these phases in order:

1. **Reset:** every zone clears its received utilities and services.
2. **Services:** each police station, hospital and school covers all zones within its radius. Security applies to every zone type; health and education apply only to housing zones.
3. **Utilities:** each provider runs a BFS through connectable cells (roads and zones). Zones receive utilities up to their current demand until the provider's capacity runs out. Demand is `max(1, currentOutput)`.
4. **Resources** (from tick 2): outputs of the previous tick are pooled and split evenly.
   - Population from housing → industrial and commercial zones
   - Goods from industrial → commercial zones
   - Lifestyle from commercial → housing zones
5. **Level and output:** each zone recalculates its level, then its output, and logs both.

### Zone levels

A zone drops to level 0 when a required utility is missing (housing and commercial need electricity, water and internet; industrial needs electricity and water).

| Zone | Level 1 | Level 2 | Level 3 |
| ---- | ------- | ------- | ------- |
| Housing | Utilities available | + security, health and education | + lifestyle received |
| Commercial | Population and goods received | + security | Same conditions as level 2 |
| Industrial | Population received | + security | Same conditions as level 2 |

Commercial and industrial zones move one level per tick toward their target level. Output is `minUtility` at level 1, `2 × minUtility` at level 2 and `2 × minUtility` plus a resource bonus at level 3.

## Example output

```
Tick 1
House at (0,14) received education service
House at (0,15) received security service
...
Commercial at (3,5) received 1 electricity
House at (0,14) generated 1 population
House at (0,14) levels up from 0 to 1
...
Tick 2
...
Commercial at (2,5) received 1 goods
```

A full 10-tick log is available in [`sample_output.txt`](sample_output.txt).

## Project structure

```
objectville/
├── Main.java                  # Entry point (map file + tick count)
├── cell/
│   ├── Cell.java              # Abstract base class (row, col, symbol, connectable)
│   ├── EmptyCell.java
│   ├── RoadCell.java
│   ├── service/               # ServiceBuilding, PoliceStation, Hospital, School
│   ├── utility/               # UtilityProvider, PowerPlant, WaterStation, InternetHub
│   └── zone/                  # Zone, HousingZone, CommercialZone, IndustrialZone
├── exception/
│   └── objectvilleException.java
├── map/
│   ├── GameMap.java           # Grid, cell queries, neighbors
│   └── MapLoader.java         # Text file → GameMap
├── simulation/
│   ├── Simulation.java        # Tick loop
│   ├── ServiceDistributor.java
│   ├── UtilityDistributor.java
│   └── ResourceDistributor.java
└── output/
    └── SimulationLogger.java  # Console logging
```
