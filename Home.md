# 🧭 TSP Solver Android App

Welcome to the **TSP Solver Android App**! This project provides an intuitive mobile interface for solving the classic **Traveling Salesman Problem (TSP)** using a backtracking algorithm. Users can input distances between cities, visualize the optimal tour, and export results for further analysis.

---

## 🚀 Features

- 🔢 Select number of cities (4–6)
- 📝 Input pairwise distances via dynamic UI
- 🧠 Solve TSP using backtracking algorithm
- 📤 Export tour and total distance to a text file
- 📱 Clean Material Design interface

---

## 📱 Screenshots
<img width="420" height="944" alt="Screenshot 2025-08-30 141032" src="https://github.com/user-attachments/assets/0c2ce425-3fad-43ac-a90a-39d4242f15dc" />
<img width="418" height="938" alt="Screenshot 2025-08-30 141131" src="https://github.com/user-attachments/assets/f55536e4-01dc-4730-8ab7-7b04c9a0f177" />
<img width="418" height="941" alt="Screenshot 2025-08-30 141208" src="https://github.com/user-attachments/assets/c4545983-2f58-4ea9-91c8-59e7e47b18e2" />
---

##  🧠 Algorithm
The app uses a brute-force backtracking approach to solve the TSP:
• 	Recursively explore all permutations of city visits
• 	Track the shortest valid tour
• 	Return the optimal path and its total distance


## 📤 Exporting Results
Results are saved to a file named  in the app’s private external storage directory
## 🛠 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/tsp-solver-android.git

🧪 TestingTo test the app:- Select a city count from the dropdown
- Fill in all pairwise distances
- Tap Solve
- View the optimal tour in a dialog
- Tap Export to save results
