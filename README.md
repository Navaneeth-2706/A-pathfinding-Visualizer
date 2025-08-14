A* Pathfinding Visualizer (Pygame):-
- An interactive visualization of the A* pathfinding algorithm, built in Python with Pygame.
- Place a start and end point, draw barriers, and watch the algorithm find the shortest path in real time.

Features:-
- Visualizes the A* algorithm step-by-step.
- Fully interactive grid:
  - Left-click to place:
     - 1st click → Start node (orange)
     - 2nd click → End node (turquoise)
     - Further clicks → Barriers (black)
  - Right-click to reset any cell (including start/end/barrier).
- Spacebar → Run the A* search.
- C key → Clear the grid and reset.

How It Works:-
- Each square in the grid is a Spot object with position, color, and neighbor data.
- Algorithm and Technique Used
  - g_score → cost from start node to the current node.
  - f_score → estimated total cost (g_score + heuristic).
  - Manhattan distance as the heuristic.
- Priority queue determines the most promising node to explore next.
- Colors during search:
  - 🟩 Green → Open nodes (discovered but not visited)
  - 🟥 Red → Closed nodes (visited)
  - 🟪 Purple → Final shortest path

Installation:-
- Install Python 3.
- Install Pygame:
- pip install pygame

Running:-
- python A-pathfinding-Visualizer
