# SMARTEXPENSETRACKER
Project Overview
The Smart Expense Tracker is a personal finance management tool built to help users track spending, visualize habits, and receive automated financial advice. Originally developed using JSON-based storage, this version has been refactored to use SQLite for professional-grade data integrity and performance.

Key Features:
Relational Persistence: Uses an SQLite database to store expenses, allowing for faster queries and better data safety compared to flat files.

Intelligent Advice Engine: Includes a "Smart Advice" logic that analyzes spending ratios (e.g., alerting you if food expenses exceed 40% of your total budget).

Time-Series Tracking: Automatically logs dates for every transaction to track spending trends over time.

Data Visualization: A dual-chart dashboard showing:

Category Breakdown: Bar charts to see exactly where the money goes.

Spending Velocity: Line graphs to identify "spikes" in daily spending.

Technical Architecture
The project is structured into three distinct logical layers:

Database Layer (Cell 1): Handles the creation of the Expenses table and manages the SQLite connection.

Logic & Analytics Layer (Cell 2): Uses Pandas to aggregate SQL data and Matplotlib to generate visual reports.

User Interface Layer (Cell 3): Provides a simple interface for logging new expenses and viewing the final dashboard.

THE SAMPLE OUTPUT OF THIS PROGRAM:

![image alt](python.png)
