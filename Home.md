# Smart Door Lock System

## Project Overview
The Smart Door Lock System is an IoT-based project designed to secure doors using Arduino microcontroller, HC-05 Bluetooth module, and a DC motor. It allows users to remotely control the locking and unlocking of a door using a smartphone or any device with Bluetooth capabilities.

## Features
- Remote door locking and unlocking via Bluetooth
- Password authentication for door access
- Integration with a mobile app for convenient control
- Real-time door status monitoring
- Finger Print Sensor

## Components
- Arduino microcontroller (e.g., Arduino Uno)
- HC-05 Bluetooth module
- DC motor and motor driver (e.g., L293D)
- Power source (e.g., battery or power supply)
- Jumper wires and breadboard for connections

## Functionality
1. The Arduino is connected to the HC-05 Bluetooth module for communication with the mobile app.
2. A DC motor and motor driver are used to control the door lock mechanism.
3. The door status sensor detects the current state of the door (locked or unlocked).
4. The Arduino firmware handles the following functionalities:
   - Bluetooth communication: Establishes a connection with the mobile app and receives commands for locking/unlocking the door.
   - Password authentication: Compares the entered password with the stored password for access control.
   - Motor control: Activates the DC motor in the appropriate direction to lock or unlock the door.
   - Door status monitoring: Reads the door status sensor to determine if the door is locked or unlocked.
6. The mobile app communicates with the Arduino via Bluetooth and provides a user-friendly interface for controlling the door lock, entering the password, and managing user profiles.

## Usage
1. Install the Arduino firmware on the Arduino microcontroller.
2. Set up the hardware components as per the circuit diagram.
3. Power on the system and ensure that the Bluetooth module is discoverable.
4. Pair the Bluetooth module with your smartphone or device.
5. Install the mobile app and establish a Bluetooth connection with the HC-05 module.
6. Use the mobile app to send commands for locking/unlocking the door, enter the password for access, and monitor the door status.

## Repository Structure
- `Arduino Code/`: Contains the Arduino firmware code for the Smart Door Lock System.
- `Android App Code/`: Includes the source code and necessary files for the mobile app.
- `Circuit Diagram/`: Provides the circuit diagram of the project.
- `Images/`: Contains images related to the project.

## Contributing
We welcome contributions to enhance the functionality, stability, and usability of the Smart Door Lock System project. 

## License
This project is licensed under the [MIT License](https://github.com/Teameviral/Smartdoorlocksystem/blob/main/LICENSE).
