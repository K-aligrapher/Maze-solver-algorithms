<div align="center">

# Maze Solver Algorithms

### Watch DFS, BFS and A* find their way through a maze, step by step, right in your browser.

[![Live demo](https://img.shields.io/badge/Live_demo-maze--solver--algorithm--visualizer.vercel.app-14b8a6?style=for-the-badge)](https://maze-solver-algorithm-visualizer.vercel.app/)

![React](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06b6d4?logo=tailwindcss&logoColor=white)
![Lucide](https://img.shields.io/badge/Icons-Lucide-f56565)
![Vercel](https://img.shields.io/badge/Hosted_on-Vercel-000000?logo=vercel&logoColor=white)

<img src="docs/images/astar.png" alt="A* search on a 31x31 maze with the final path highlighted in purple" width="100%">

*A\* on a 31×31 maze: visited cells in blue, the final path in purple.*

</div>

<p align="center">
  <a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
  <a href="#algorithms">Algorithms</a> &nbsp;·&nbsp;
  <a href="#controls">Controls</a> &nbsp;·&nbsp;
  <a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
  <a href="#project-layout">Project layout</a>
</p>

---

## Highlights

- **Three search algorithms** to compare: Depth-First Search, Breadth-First Search and A*.
- **Random mazes** generated with recursive backtracking.
- **Step-by-step animation** of visited cells, frontier cells and the final path.
- **Live metrics:** nodes visited, path length and execution time.
- **Edit the maze:** click a cell to toggle it between wall and open before a run.
- **Adjustable speed** and four maze sizes, from 11×11 to 31×31.

## Gallery

<table>
<tr>
<td width="50%"><img src="docs/images/exploring.png" alt="BFS partway through exploring the maze"><br><sub><b>Exploring:</b> BFS partway through a search.</sub></td>
<td width="50%"><img src="docs/images/dfs.png" alt="Finished DFS run"><br><sub><b>DFS:</b> follows one branch as far as it goes.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/bfs.png" alt="Finished BFS run"><br><sub><b>BFS:</b> expands level by level.</sub></td>
<td width="50%"><img src="docs/images/astar.png" alt="Finished A* run"><br><sub><b>A*:</b> heads toward the goal using a heuristic.</sub></td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
    A([Generate maze]) --> B([Edit walls])
    B --> C([Pick algorithm])
    C --> D([Animate search])
    D --> E([Trace path])
    E --> F([Read metrics])
    F -. Reset .-> C
```

The maze is carved by **recursive backtracking**: start with solid walls, step to a random unvisited neighbour two cells away, knock down the wall in between, and back up at dead ends.

## Algorithms

<table>
<tr>
<th width="33%">Depth-First Search</th>
<th width="33%">Breadth-First Search</th>
<th width="33%">A* Search</th>
</tr>
<tr>
<td valign="top">Follows one branch as far as it goes, then backtracks.</td>
<td valign="top">Spreads outward, finishing each distance before the next.</td>
<td valign="top">Expands the cell with the lowest estimated total cost.</td>
</tr>
<tr>
<td align="center"><b>Stack</b><br><sub>last in, first out</sub></td>
<td align="center"><b>Queue</b><br><sub>first in, first out</sub></td>
<td align="center"><b>Open list</b><br><sub><code>f = g + h</code>, Manhattan distance</sub></td>
</tr>
<tr>
<td align="center">Shortest path: <b>not guaranteed</b></td>
<td align="center">Shortest path: <b>guaranteed</b></td>
<td align="center">Shortest path: <b>guaranteed</b></td>
</tr>
</table>

### Head to head

One 31×31 maze (the one pictured above), speed 50%:

```mermaid
xychart-beta
    title "Nodes visited (lower is better)"
    x-axis ["DFS", "A*", "BFS"]
    y-axis "Cells" 0 --> 200
    bar [143, 158, 183]
```

All three returned a **141-cell path**, because a generated maze has exactly one route between any two cells. Results change from maze to maze; open up some walls to create alternative routes and see the paths differ.

## Controls

| Action | How |
| :--- | :--- |
| **Choose an algorithm** | Select DFS, BFS or A* in the **Algorithm** panel |
| **Run** | **Start** |
| **Clear the run, keep the maze** | **Reset** |
| **New maze** | **Generate New Maze** |
| **Change speed** | **Simulation Speed** slider |
| **Change maze size** | **Show Advanced Settings**, then **Maze Size** |
| **Add or remove a wall** | Click a cell before starting |

### Reading the grid

<p align="center">
  <img src="https://img.shields.io/badge/S-Start-10b981?style=flat-square" alt="Start: green">
  <img src="https://img.shields.io/badge/E-End-ef4444?style=flat-square" alt="End: red">
  <img src="https://img.shields.io/badge/Visited-blue-1e40af?style=flat-square" alt="Visited: blue">
  <img src="https://img.shields.io/badge/Frontier-yellow-eab308?style=flat-square" alt="Current: yellow">
  <img src="https://img.shields.io/badge/Path-purple-9333ea?style=flat-square" alt="Path: purple">
</p>

> **Tip:** to compare algorithms fairly, run one, press **Reset**, pick another and press **Start**. The maze stays the same.

## Getting started

**Requirements:** [Node.js](https://nodejs.org/) 18 or newer, with npm.

```bash
git clone https://github.com/K-aligrapher/Maze-solver-algorithms.git
cd Maze-solver-algorithms/project
npm install
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173).

| Command | What it does |
| :--- | :--- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Tech stack

| Layer | Technology | Version | What it does here |
| :--- | :--- | :---: | :--- |
| **UI** | [React](https://react.dev/) | 18.3 | Renders the grid and panels; hooks hold the simulation state |
| **Language** | [TypeScript](https://www.typescriptlang.org/) | 5.5 | Types for cells, positions, algorithms and simulation states |
| **Build tool** | [Vite](https://vite.dev/) | 5.4 | Development server with hot reload, and production builds |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) | 3.4 | Layout, cell colours and dark mode |
| **CSS processing** | PostCSS and Autoprefixer | 8.4 / 10.4 | Compiles Tailwind and adds vendor prefixes |
| **Icons** | [Lucide React](https://lucide.dev/) | 0.344 | Icons on the control buttons |
| **Code quality** | ESLint and typescript-eslint | 9.9 / 8.3 | Linting, including React Hooks rules |
| **Hosting** | [Vercel](https://vercel.com/) |  | Serves the live demo |

### How the pieces fit

```mermaid
flowchart TB
    App[App.tsx] --> Sim[MazeSimulation<br/>state and orchestration]
    Sim --> Grid[MazeGrid]
    Sim --> Sel[AlgorithmSelector]
    Sim --> Ctl[ControlPanel]
    Sim --> Met[PerformanceMetrics]
    Sim --> Gen[mazeGenerator.ts]
    Sim --> Run[simulationRunner.ts]
    Run -. visit, explore, path callbacks .-> Sim
```

Everything runs in the browser; there is no backend. The search functions step with `setTimeout` and report each move through callbacks, which is what drives the animation.

## Project layout

```
project/
├── index.html
├── package.json
├── vite.config.ts
└── src/
    ├── App.tsx                    # Page layout
    ├── main.tsx                   # Entry point
    ├── index.css                  # Styles
    ├── components/
    │   ├── MazeSimulation.tsx     # Simulation state and orchestration
    │   ├── MazeGrid.tsx           # Maze grid and legend
    │   ├── AlgorithmSelector.tsx  # Algorithm picker
    │   ├── ControlPanel.tsx       # Run controls, speed, size
    │   └── PerformanceMetrics.tsx # Run statistics
    ├── utils/
    │   ├── mazeGenerator.ts       # Recursive backtracking
    │   └── simulationRunner.ts    # DFS, BFS, A*
    └── types/maze.ts              # Shared types
```

## Known limitations

| Behaviour | Workaround |
| --- | --- |
| **Resume** does not continue a paused search | Press **Reset**, then **Start** |
| **Execution time** includes the animation delay | Compare runs at the same speed, or compare nodes visited |
| Path length shows "No path found" before the first run | Press **Start** |

## Contributing

Contributions, issues and feature requests are welcome. Fork the repo and submit a pull request.

---

<div align="center">

### See it solve a maze

[![Open the live demo](https://img.shields.io/badge/Open_the_live_demo-14b8a6?style=for-the-badge)](https://maze-solver-algorithm-visualizer.vercel.app/)

<sub>Developed by <a href="https://github.com/K-aligrapher">K-aligrapher</a></sub>

</div>
