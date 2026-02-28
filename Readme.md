🚑 Emergency Medical Response System
(C Language | Dijkstra | Data Structures Based)
📌 Project Overview

The Emergency Medical Response System is a data-structure–based C application that simulates real-time emergency dispatch across cities in Uttarakhand.

The system intelligently:

Finds the nearest ambulance using Dijkstra’s Shortest Path Algorithm

Assigns the nearest available hospital

Updates hospital resource availability

Displays system-wide emergency status

This project demonstrates strong implementation of core Data Structures and Algorithms in C.

🧠 Core Concepts Implemented

📍 Graph using Adjacency List

🚀 Dijkstra’s Algorithm (Shortest Path)

🔺 Min Heap (Priority Queue)

🌳 Binary Search Tree (Hospital Management)

🏥 Resource Allocation Logic

🎨 ANSI Colored Console UI

📦 Dynamic Memory Allocation

🗺️ Simulated Cities (Uttarakhand)
5

The system simulates emergency dispatch between:

Dehradun

Haridwar

Rishikesh

Mussoorie

Nainital

Almora

Ranikhet

Haldwani

Pauri

Cities are connected using weighted edges (distance in km).

🚑 System Workflow

User reports emergency

System calculates shortest path from each ambulance

Nearest ambulance is selected

Nearest available hospital (with beds & doctors) is assigned

Dispatch summary is generated

Hospital resources are updated

🏗️ Data Structures Used
🔹 Graph

Stores cities and distances

Implemented using adjacency list

🔹 Min Heap

Used in Dijkstra for efficient shortest path calculation

🔹 Binary Search Tree

Stores hospitals sorted by distance

Helps in quickly finding nearest available hospital

⚙️ Features

🆘 Report Emergency

🚑 Automatic Ambulance Allocation

🏥 Hospital Resource Tracking

📊 System Status Overview

🗺️ City Map Visualization

🎨 Colored Console Interface

🛠️ Technologies Used

C Programming Language

GCC Compiler

Standard C Libraries

Data Structures & Algorithms

🚀 How to Run
Compile:
gcc medical.c -o emergency
Run:
./emergency

(Windows)

emergency.exe
📁 Project Structure
Emergency-Medical-Response-System/
│
├── main.c
├── README.md
📈 Future Improvements

File-based persistent storage

GUI-based interface

Real GPS integration

Multi-threaded dispatch handling

Cloud integration (AWS deployment)

👨‍💻 Author

Kanak Latwal
