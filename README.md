# Autonomous-Warehouse-Robot-Fleet-Simulator

## Project Overview

The **Autonomous Warehouse Robot Fleet Simulator** is a Python-based simulation system that models a smart warehouse where multiple autonomous robots cooperate to transport packages between storage shelves and delivery stations.

The project is implemented using **pure Python** without external robotics frameworks such as ROS. It focuses on:

- Object-Oriented Programming (OOP)
- Multi-Agent Systems
- Task Scheduling
- Path Planning
- Collision Avoidance
- Battery Management
- Event-Driven Discrete-Time Simulation

---

## Features

### Warehouse Environment

The warehouse is represented as a configurable 2D grid map containing:

- Walls
- Storage Shelves
- Charging Stations
- Loading Stations
- Delivery Stations

The environment layout is loaded from external JSON configuration files.

---

### Robot Fleet Management

The simulator manages multiple autonomous robots.

Each robot maintains:

- Position
- Direction
- Battery Level
- Current Task
- Planned Path
- Operational State

Supported robot states include:

- `Idle`
- `Moving`
- `Loading`
- `Delivering`
- `Charging`
- `Waiting`

---

### Dynamic Package System

Packages are generated dynamically during the simulation.

Each package contains:

- Unique Package ID
- Pickup Location
- Delivery Destination
- Priority Level
- Current Status

---

## Algorithms

### A* Path Planning

The simulator uses the **A\*** (A-Star) search algorithm for efficient route planning.

Features:

- Optimal shortest path calculation
- Obstacle avoidance
- Heuristic-based navigation

---

### Collision Avoidance

To prevent robot conflicts, the simulator implements:

- Cell occupancy checking
- Dynamic collision avoidance
- Path replanning
- Deadlock prevention

---

### Battery Management

Each robot continuously monitors its battery level.

Supported functionality:

- Battery consumption during movement
- Low-battery detection
- Automatic navigation to charging stations
- Charging process
- Task resumption after charging

---

## System Architecture

The project follows Object-Oriented Programming (OOP) principles with a modular architecture.

### WarehouseMap

Responsible for:

- Grid management
- Static obstacles
- Position validation
- Warehouse constraints

---

### Battery

Responsible for:

- Battery capacity
- Energy consumption
- Charging process
- Threshold monitoring

---

### Robot

Responsible for:

- Robot movement
- State transitions
- Task execution
- Path following
- Battery monitoring

---

### Package

Responsible for:

- Package information
- Lifecycle management
- Priority tracking

---

### PathPlanner

Provides:

- A* path planning
- Route calculation
- Collision checking

---

### TaskScheduler

Responsible for:

- Task assignment
- Robot selection
- Scheduling strategies

Implemented strategies:

- Nearest Robot Assignment
- Priority Queue Scheduling

---

### Simulation

Acts as the main execution engine.

Responsibilities include:

- Time-step simulation
- Robot updates
- Package generation
- Scheduler coordination
- Battery updates
- Event handling

---

## Project Structure

```text
Autonomous-Warehouse-Robot-Fleet-Simulator/
│
├── simulation.py
├── warehouse_map.py
├── robot.py
├── battery.py
├── package.py
├── path_planner.py
├── task_scheduler.py
├── config/
│   └── warehouse.json
├── assets/
└── README.md
```

---

## Requirements

- Python 3.10 or later

No external robotics frameworks or ROS are required.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/autonomous-warehouse-robot-fleet-simulator.git
```

Navigate to the project directory:

```bash
cd autonomous-warehouse-robot-fleet-simulator
```

---

## Running the Simulation

Run the simulator using:

```bash
python simulation.py
```

The simulation will automatically:

1. Load the warehouse map.
2. Initialize the robot fleet.
3. Generate package requests.
4. Assign tasks.
5. Execute the simulation loop.

---

## Simulation Workflow

1. Packages are created.
2. The scheduler assigns packages to available robots.
3. Robots calculate paths using A*.
4. Robots move while avoiding collisions.
5. Packages are picked up and delivered.
6. Battery levels are monitored.
7. Robots recharge when necessary.
8. The simulation continues until all tasks are completed.

---

## Design Principles

This project follows:

- Object-Oriented Programming (OOP)
- Encapsulation
- Modularity
- Separation of Concerns
- Reusability
- Scalable Multi-Agent Design

---

## Future Improvements

Potential future enhancements include:

- Reinforcement Learning for robot navigation
- Machine Learning-based task scheduling
- Real-time graphical visualization
- Multi-floor warehouse support
- Dynamic obstacle handling
- Performance analytics dashboard

---

## Learning Objectives

This project demonstrates practical implementation of:

- Multi-Agent Systems
- Artificial Intelligence Fundamentals
- Graph Search Algorithms
- Event-Driven Simulation
- Software Engineering Principles
- Autonomous Robotics Concepts

---

## Author

**Ahmed Al-Farra**

AI Engineering Student  
Python • Robotics • Multi-Agent Systems • Artificial Intelligence
