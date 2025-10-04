# Network Logs Anomaly Detection

This project implements a Python-based tool for analyzing network security logs to detect anomalies, such as multiple failed login attempts or suspicious activity patterns. It uses SQLite for data storage and SQL queries for analysis, with results presented in a clear tabular format using pandas.

## Features
- **Database Setup**: Creates a SQLite database with tables for users, devices, and network logs.
- **Anomaly Detection**:
  - Identifies IP addresses with more than 2 failed login attempts.
  - Detects users with more than 3 failed login attempts within a 5-minute window.
  - Finds users with both failed and successful activities, indicating potential suspicious behavior.
- **Scalability**: Supports extensible synthetic data for testing and demonstration.
- **Modular Code**: Organized into reusable functions with error handling and documentation.

## Technologies Used
- Python 3.x
- SQLite
- pandas
- SQL

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/6215642-design/Network-Logs-Anomaly-Detection.git