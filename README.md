# AI-Assignment-3

Overview  
This project implements graph search and pathfinding algorithms to solve real-world navigation problems. It consists of three main parts:  
1. Shortest path between Indian cities using Dijkstra’s Algorithm  
2. UGV navigation in a grid with static obstacles using A* Algorithm  
3. UGV navigation in a dynamic obstacle environment using replanning  

---

1. Dijkstra Algorithm (Indian Cities)

A graph is created using a dataset of Indian cities with distances between them.  
Dijkstra’s algorithm is used to compute the shortest path between a user-defined source and destination.

Input  
- Dataset: indian-cities-dataset.csv  
- Columns: Origin, Destination, Distance  

Output  
- Shortest distance between cities  
- Optimal path  

---

2. UGV Navigation with Static Obstacles  

A grid environment is created where obstacles are placed randomly based on density.  
The A* search algorithm is used to find the shortest path from start to goal.

Features  
- Grid size: 20x20 (can be extended to 70x70)  
- Obstacle densities: 0.1, 0.2, 0.3  
- Heuristic: Manhattan distance  

Output  
- Path length  
- Nodes explored  
- Execution time  
- Path from start to goal  

---

3. UGV Navigation with Dynamic Obstacles  

In this scenario, obstacles are not fixed and can appear during navigation.  
The algorithm continuously replans the path when obstacles block the current route.

Features  
- Dynamic obstacle generation  
- Real-time path recalculation  
- Goal-based navigation  

Output  
- Whether goal is reached  

---

Measures of Effectiveness  

The performance of algorithms is evaluated using:  
- Path Length  
- Time Taken  
- Nodes Explored  
- Success Rate  

---

Technologies Used  
- Python  
- Jupyter Notebook  
- Pandas  
- Heapq  
- Random  
- Time

---

How to Run  

Step 1  
Install required libraries:  
pip install pandas  

Step 2  
Run the Jupyter Notebook and execute all cells.  

Step 3  
For Dijkstra:  
Enter start and destination cities  

Step 4  
For UGV:  
Enter obstacle density (0.1 / 0.2 / 0.3)  

---

Conclusion  

This project demonstrates the use of graph search algorithms in solving shortest path problems in both static and dynamic environments. It highlights the efficiency of Dijkstra’s algorithm for weighted graphs and A* for grid-based navigation.  
