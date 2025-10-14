# tec-Smart-Pill-Dispenser
https://oshwlab.com/coderscafetech/pcb_pcb_pill_dispenser_2_2025-05-08

## Smart Pill Dispenser Plan

### Overview
The Smart Pill Dispenser automates medication management to address non-adherence, using a Particle Photon 2 microcontroller, a stepper motor-based dispensing mechanism, a 2-inch Waveshare LCD display, a momentary button with LED, and a web app integrated with Firebase for scheduling and notifications. The system ensures pills are dispensed at the correct time, only upon user confirmation within a grace period, and provides real-time notifications.

### System Components
- **Particle Photon 2**: Central microcontroller for controlling dispensing, display, and communication with Firebase.  
- **Dispensing Mechanism**: 28BYJ-48 stepper motor with ULN2003 driver, 3D-printed storage and rotor parts.  
- **Display**: 2-inch Waveshare LCD (ST7789V, SPI interface) for showing time, pill name, and dispensing status.  
- **Button**: Momentary metal push button with LED for user interaction.  
- **PCB**: Custom two-layer PCB designed in EasyEDA, connecting all components with JST connectors and a screw terminal for power.  
- **Power Supply**: 5V 2A supply, powering the system via VUSB on the Photon 2.  
- **Firebase**: Backend for storing and syncing pill schedules, sending notifications.  
- **Web App**: Interface for scheduling, viewing upcoming doses, and receiving notifications via Node.js API.  

### ASCII Flowchart
```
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
```

### Pseudocode
```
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
    FETCH json_schedule FROM Firebase
    PARSE json_schedule INTO containers

    DISPLAY current_time ON LCD
    DISPLAY next_scheduled_dose ON LCD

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

    FOR EACH container IN containers DO
        IF current_time > container.scheduled_time + grace_window THEN
            SET container.dispensed = false
        END IF
    END FOR

    DELAY 1000 milliseconds
END WHILE

END
```

### Implementation Steps

#### Hardware Setup
1. Configure Particle Photon 2 via setup.particle.io and set Wi-Fi credentials.  
2. 3D print dispensing mechanism and enclosure using Fusion 360 designs.  
3. Assemble PCB with JST connectors, screw terminal, and headers.  
4. Connect stepper motor, LCD, and button to PCB.  
5. Power with 5V 2A supply via VUSB.  

#### Software Development
1. Program Photon 2 using Particle Workbench (VS Code).  
2. Implement pseudocode logic and integrate Firebase SDK.  
3. Develop web app with Node.js API and web push notifications.  

#### Testing and Calibration
- Test dispensing mechanism with different pill sizes.  
- Verify LCD display and button LED operation.  
- Confirm Firebase sync and notification delivery.  

#### Assembly and Deployment
- Secure mechanisms, guides, and collection cup.  
- Assemble enclosure and verify operation.  
- Test system reliability with sample schedules.  

### Bill of Materials (BOM)
| Item | Description | Cost |
|------|--------------|------|
| Particle Photon 2 | Main MCU | $20 |
| 28BYJ-48 + ULN2003 | Stepper + Driver | $5 |
| Waveshare LCD (ST7789V) | 2" SPI Display | $15 |
| Push Button | Metal with LED | $5 |
| Custom PCB | EasyEDA | $20 |
| Power Supply | 5V 2A | $10 |
| PLA+ Filament | For 3D prints | $20 |
| Screws & Connectors | M3, JST | $10 |
| **Total** |  | **~$200** |

### Notes
- Modular design allows scaling to multiple dispensers.  
- Firebase provides real-time sync; consider offline cache.  
- Node.js backend must handle secure notifications.  
- Stepper calibration needed for varying pill sizes.  
