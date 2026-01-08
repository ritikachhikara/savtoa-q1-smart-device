# Smart Device Control System (Question 1)

## Overview
This project demonstrates a simple and scalable smart device control system implemented using Python and Object-Oriented Programming principles.

The system is designed so that new devices can be added in the future without changing existing logic.

## Features
- Base Device class defining common behavior
- Motor and Light devices implemented using inheritance
- Encapsulation of device ON/OFF state
- Generic Controller class using polymorphism

## Technologies Used
- Python 3

## Project Structure
- device.py – Abstract base class for all devices
- motor.py – Motor device implementation
- light.py – Light device implementation
- controller.py – Generic controller class
- main.py – Driver code

## How to Run
1. Ensure Python 3 is installed
2. Run the program:
   ```bash
   python main.py
