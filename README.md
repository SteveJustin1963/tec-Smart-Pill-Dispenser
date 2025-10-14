# tec-Smart-Pill-Dispenser
https://oshwlab.com/coderscafetech/pcb_pcb_pill_dispenser_2_2025-05-08



Smart Pill Dispenser Plan
Overview
The Smart Pill Dispenser automates medication management to address non-adherence, using a Particle Photon 2 microcontroller, a stepper motor-based dispensing mechanism, a 2-inch Waveshare LCD display, a momentary button with LED, and a web app integrated with Firebase for scheduling and notifications. The system ensures pills are dispensed at the correct time, only upon user confirmation within a grace period, and provides real-time notifications.
System Components

Particle Photon 2: Central microcontroller for controlling dispensing, display, and communication with Firebase.
Dispensing Mechanism: 28BYJ-48 stepper motor with ULN2003 driver, 3D-printed storage and rotor parts.
Display: 2-inch Waveshare LCD (ST7789V, SPI interface) for showing time, pill name, and dispensing status.
Button: Momentary metal push button with LED for user interaction.
PCB: Custom two-layer PCB designed in EasyEDA, connecting all components with JST connectors and a screw terminal for power.
Power Supply: 5V 2A supply, powering the system via VUSB on the Photon 2.
Firebase: Backend for storing and syncing pill schedules, sending notifications.
Web App: Interface for scheduling, viewing upcoming doses, and receiving notifications via Node.js API.

ASCII Flowchart
The flowchart below outlines the pill dispensing process, from schedule retrieval to user interaction and dispensing.
+-----------------+
| Start           |
+-----------------+
        |
        v
+-----------------+
| Fetch Schedule  |
| from Firebase   |
+-----------------+
        |
        v
+-----------------+
| Update Container|
| States (Pill    |
| Name, Qty, Time)|
+-----------------+
        |
        v
+-----------------+
| Monitor Time &  |
| Button Press    |
+-----------------+
        |                      No
        v                      +-----------------+
+-----------------+           |                 |
| Is Current Time |---------->| No Action       |
| in Grace Window?|           |                 |
+-----------------+           +-----------------+
        | Yes
        v
+-----------------+
| Button Pressed? |-----------+
+-----------------+           |
        | Yes                 | No
        v                     v
+-----------------+   +-----------------+
| Pills Dispensed?|   | Send Reminder   |
| This Window?    |   | Notification    |
+-----------------+   +-----------------+
        | No                  |
        v                     |
+-----------------+           |
| Activate Stepper|-----------+
| Motor, Dispense |
+-----------------+
        |
        v
+-----------------+
| Update Timestamp|
| Display Pill Info|
+-----------------+
        |
        v
+-----------------+
| Update Firebase |
+-----------------+
        |
        v
+-----------------+
| Loop to Monitor |
+-----------------+

Pseudocode
The pseudocode below describes the core logic running on the Particle Photon 2, handling schedule retrieval, time monitoring, button input, dispensing, and notifications. It assumes integration with Firebase and the web app for schedule updates.
BEGIN

// Initialize system
INITIALIZE Particle Photon 2
INITIALIZE Stepper Motor with ULN2003 Driver
INITIALIZE Waveshare LCD Display (SPI)
INITIALIZE Momentary Button with LED
CONNECT to Wi-Fi
CONNECT to Firebase
SET grace_window = 15 minutes // Configurable grace period for dispensing

// Main loop
WHILE true DO
    // Fetch and parse schedule from Firebase
    FETCH json_schedule FROM Firebase
    PARSE json_schedule INTO containers
        // containers: array of {pill_name, quantity, scheduled_time}

    // Update display
    DISPLAY current_time ON LCD
    DISPLAY next_scheduled_dose ON LCD

    // Monitor current time and button
    SET current_time = GET_CURRENT_TIME()
    FOR EACH container IN containers DO
        IF current_time WITHIN grace_window OF container.scheduled_time THEN
            SEND_NOTIFICATION(pill_name, quantity, scheduled_time) TO Web App
            IF button_pressed THEN
                IF NOT container.dispensed THEN
                    ACTIVATE stepper_motor FOR container
                    DISPENSE container.quantity OF pill_name
                    UPDATE container.dispensed = true
                    UPDATE container.last_dispensed_timestamp = current_time
                    DISPLAY "Dispensing {pill_name}" ON LCD
                    UPDATE Firebase WITH dispensed_status
                ELSE
                    DISPLAY "Already Dispensed" ON LCD
                END IF
            END IF
        END IF
    END FOR

    // Reset dispensed status for next cycle
    FOR EACH container IN containers DO
        IF current_time > container.scheduled_time + grace_window THEN
            SET container.dispensed = false
        END IF
    END FOR

    DELAY 1000 milliseconds // Avoid excessive CPU usage
END WHILE

END

Implementation Steps

Hardware Setup:

Configure Particle Photon 2 via setup.particle.io, assign to product, and set Wi-Fi credentials.
3D print dispensing mechanism (storage and rotor parts) and enclosure using Fusion 360 designs.
Assemble PCB with JST connectors, screw terminal, and headers using EasyEDA design.
Connect stepper motor, LCD display, and button to PCB.
Power system with 5V 2A supply via VUSB.


Software Development:

Use Particle Workbench (Visual Studio Code) to program Photon 2.
Implement pseudocode logic for schedule parsing, time monitoring, button input, and motor control.
Integrate Firebase SDK for real-time schedule updates and notifications.
Develop web app with Node.js API for scheduling, viewing doses, and sending web push notifications.


Testing and Calibration:

Test dispensing mechanism with various pill sizes, adjusting rotor design as needed.
Verify LCD display shows correct time, pill name, and dispensing status.
Confirm button LED provides clear feedback and dispensing occurs only within grace window.
Validate Firebase sync and web app notifications.


Assembly and Deployment:

Secure dispensing mechanisms with M3 screws, attach pill guide, and place cup for collection.
Assemble upper and lower enclosure parts, ensuring compact and stable design.
Test full system with sample schedules and monitor for reliability.



Bill of Materials (BOM)

Particle Photon 2: $20
28BYJ-48 Stepper Motor with ULN2003 Driver: $5
2-inch Waveshare LCD Display (ST7789V): $15
Momentary Metal Push Button with LED: $5
Custom PCB (fabricated via EasyEDA): $20
5V 2A Power Supply: $10
PLA+ Filament for 3D Printing: $20
M3 Screws and JST Connectors: $10
Total Estimated Cost: ~$200

Notes

The system uses a modular design, allowing for scalability (e.g., adding more dispensing mechanisms).
Firebase ensures real-time synchronization, but offline functionality should be considered for robustness.
The web app’s Node.js API must handle secure push notifications to comply with privacy standards.
Regular calibration of the stepper motor and rotor is required for different pill sizes.
