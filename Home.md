# Smart Entry System with Sensor-Triggered Blockchain Logging <br>*Salus-Lilac*, CSSE4011 Final Project

## Team & Contribution
#### Kevin Gu

#### Lachlan Chun

#### Xinlin Zhong

## Project Description
The **Smart Entry System** is a secure and intelligent access control solution designed to enhance safety and convenience across a range of settings – including homes, offices, warehouses, and other secured environments. The system combines embedded sensor nodes, Bluetooth-based user authentication, MQTT-based sensor communication, and blockchain-backed event logging to create a tamper-resistant and verifiable method of entry.

Traditional access systems rely on physical keys or shared passcodes, which are prone to being lost, stolen, duplicated, or misused. They also typically lack a reliable and immutable record of access events. In increasingly connected environments, there is a growing demand for flexible, user-specific, and auditable access mechanisms.

This project introduces a keyless, sensor-driven entry system that detects and authenticates visitors in real time, and logs all interactions immutably on the blockchain. The base node stores a personalised configuration for each authorised user, including a unique Bluetooth MAC address, an alias, an individual passcode, and an access status (e.g., permanent or temporary). This provides fine-grained control over who can enter and when, offering a more secure and flexible alternative to systems that rely on a single shared passcode – which can be easily leaked, reused without oversight, or exploited if not regularly updated. If access needs to be revoked, the base node can remove the user’s credentials immediately, ensuring that outdated or misused credentials no longer pose a security risk.

#### Base Node (nRF52840 DK)
The base node is the central control unit of the system and is responsible for managing user access. It stores the configuration for each authorised user, including their unique Bluetooth MAC address, an alias, a passcode, and access status (permanent or temporary). The base node handles the authentication process by detecting the mobile device’s Bluetooth connection and verifying the passcode associated with the device's unique MAC address. Only devices with a registered MAC address are allowed to attempt authentication. Once the connection is authorised, the base node verifies the passcode and grants or denies access accordingly. It also communicates with the camera and sensor nodes (ultrasonic and magnetometer) via MQTT to monitor visitor presence and detect tampering or unauthorised access attempts. Upon successful authentication, the base node triggers the servo motor to simulate door unlocking, plays an audio confirmation through a speaker, and logs all interactions immutably on the blockchain. The base node also has the ability to update or remove user credentials in real time, ensuring the system remains secure. Additionally, the base node allows the number of invalid passcode attempts to be configured, enabling the system to lock out or temporarily disable further attempts after a set number of failed entries.

#### Mobile Node (M5 Stack Core2)
The mobile node is a portable device that interacts with the base node via Bluetooth for authentication. Upon successful Bluetooth connection, the mobile node presents a keypad interface for the authorised user to enter their passcode. This passcode is then transmitted securely to the base node for verification. If the passcode matches the one stored on the base node for that specific user, access is granted. The mobile node also provides visual feedback to the user, showing whether the passcode was entered correctly or not.

#### Sensor Nodes: Ultrasonic (nRF52840 DK) and Magnetometer (B-L4S5I-IOT01A Discovery Kit)
The sensor nodes consist of an ultrasonic distance sensor and a magnetometer. These nodes are responsible for continuously monitoring the environment around the entry point. The ultrasonic sensor detects the presence of visitors by measuring proximity, while the magnetometer monitors for signs of physical tampering, such as forced entry or attempts to manipulate the system enclosure.

Both sensors communicate with the base node via MQTT, sending real-time data used to assess visitor presence and detect suspicious activity. When a visitor is detected, the sensor data triggers the base node to initiate the password entry process. In the case of tampering, an alert is raised, and both scenarios result in events being logged immutably to the local blockchain, creating a verifiable and tamper-resistant audit trail. This sensor-driven approach enhances situational awareness and ensures the system responds dynamically to both expected and anomalous activity.

#### Camera Node (ESP32-CAM)
The camera node captures images of visitors during interaction with the base node. Upon each access attempt - whether successful or failed - the base node sends an MQTT signal to the camera node to trigger image capture. These images are forwarded to the web dashboard to provide visual verification and strengthen the audit trail. The camera operates independently of user input, ensuring consistent event logging without requiring manual triggers.

#### Actuator: Servo Motor and Speaker
The system includes a servo motor and a speaker to provide physical and auditory feedback during access events. The servo motor controls the entrance opening mechanism, unlocking it upon successful authentication. The speaker emits confirmation tones for successful entries or warning sounds on failed attempts or tampering. Control signals are sent from the base node via GPIO/PWM, ensuring coordinated and immediate response to access events.

#### Web Dashboard
The dashboard is the user interface that provides a comprehensive view of the system's status and event history. It displays real-time information about system status, including whether the door is locked or unlocked, any failed access attempts, and tampering events. Since all interactions are logged on the blockchain, the dashboard allows administrators to review immutable records of every event. This ensures full transparency and provides a secure, auditable trail of all access activity.

## System Overview

## Sensor Integration
### 1. Ultrasonic Distance Sensor (HC-SR04)
- **Purpose**: Detects the presence of a person near the entry point by measuring echo time of ultrasonic waves.
- **Data Type**: Distance in centimeters (float)
- **Integration**:
  - Mounted above or beside the entrance door.
  - Connected to the base node (nRF52840 DK) via **two GPIO pins**: 
    - `TRIG`: Sends a 10 µs pulse
    - `ECHO`: Measures time of return signal
  - Sampling frequency: ~40 Hz
  - Distance is computed as:  
    `distance (cm) = (high level time×velocity of sound (340M/S) / 2`
  - Triggers authentication when the measured distance is below a configured threshold (e.g < 4m)

### 2. Magnetometer Sensor (LIS3MDL on B-L475E-IOT01A)
- **Purpose**: Detects abnormal changes in the magnetic field indicating enclosure tampering or magnetic interference.
- **Data Type**: 3-axis magnetic field vector (X, Y, Z) in microtesla (µT)
- **Integration**:
  - Onboard to the STMicroelectronics B-L475E-IOT01A Discovery Board
  - Communicates over **I2C** with the STM32 microcontroller
  - Accessed via Zephyr's sensor API
  - Sampled periodically (e.g. 5–10 Hz)
  - Threshold-based anomaly detection for:
    - Enclosure tampering
    - Magnetic lock manipulation
    - Strong electromagnetic interference

### 3. Camera Node (ESP32-CAM)
- **Purpose**: Captures images for visual verification, auditing and traceability in response to any potential access-related event.
- **Data Type**: JPEG image (binary or base64-encoded)
- **Integration**:
  - Operates as a standalone **Wi-Fi-enabled camera node**
  - Subscribes to an MQTT topic (e.g. `camera/capture`)
  - Triggered by the base node under the following conditions:
    - A visitor is detected by the **ultrasonic sensor** (proximity threshold met)
    - An **access attempt** is in progress (authorised or unauthorised)
    - An **invalid passcode** is entered
    - A **Bluetooth MAC mismatch** or **unauthorised user** is detected
    - A **tampering event** is inferred from the **magnetometer sensor**
  - Publishes the captured JPEG image via MQTT to the web dashboard
  - Supports optional features:
    - Timestamp overlays on images
    - Basic image compression and filtering
    - Facial detection or recognition (optional advanced extension)
    - Logging image metadata (user ID, timestamp, event type) alongside blockchain entries

## Wireless Network Communications
In total, there will be 4 nodes communicating wirelessly through various different wireless protocols. These include:
- Camera Node: Communicates with the base node via MQTT
- Magnetometer Sensor Node: Communicates with the base node via MQTT
- Mobile Node: Communicates via BLE with the base node when it comes near. The magnetometer and ultrasonic sensors will trigger the base node to initiate a connection.
- Web Dashboard: The base node will communicate via MQTT with the web dashboard.

## Algorithm Schemes

## DIKW Pyramid Abstraction
![DIKW Hierarchy](https://i.snipboard.io/LsTrme.jpg)

### Scenario: Smart Entry System in Home/Office/Warehouse
A secure and intelligent entry system uses sensors, Bluetooth, passcode authentication and blockchain logging to manage access for authorised users like employees or residents. The system monitors presence, authenticates users, captures images, logs events and responds autonomously to ensure both security and traceability.

### 1. DATA – Raw signals collected from the system

These are unprocessed values directly acquired from sensors, devices and user interactions.

- Bluetooth MAC addresses detected by the base node from the mobile node (authorised user)
- User configuration records on the base node: MAC address, alias, passcode, and access status
- Distance measurements from the ultrasonic sensor  
- Magnetic field strength value from the magnetometer sensor   
- Captured JPEG image bytes from the camera node (ESP32-CAM)
- Servo PWM values and lock/unlock direction
- Keystrokes (passcode digits) from the mobile node (M5Stack Core2 keypad interface) 
- Raw MQTT packets (topics and payloads) exchanged between base, sensor, and camera nodes
- Bluetooth connection status flags (connected/disconnected) between base and mobile nodes
- Number of failed authentication attempts tracked
- Speaker activation data: tone ID and playback duration
- Raw blockchain transaction data (event hash, timestamp)
- Servo motor and speaker actuation signals
- Admin user records: user ID, registered MAC address and assigned role

**Abstraction**: Isolated facts with no inherent context — just raw input streams.

### 2. INFORMATION – Structured data with contextual meaning

This is raw data that has been processed, labeled and timestamped to describe meaningful events and interactions within the system.

- “Visitor presence detected at 18:05:12” — triggered by ultrasonic sensor crossing proximity threshold
- “Bluetooth connection established with authorised device AA:BB:CC:DD:EE:FF” — confirmed MAC match from authorised list
- “Passcode entry failed: Attempt 2 of 3” — incorrect input received from mobile node keypad
- “Access granted: Servo motor activated to unlock door for user ‘Matt’ at 18:05:12” — verified MAC address + correct user passcode 
- “Image captured during authentication attempt” — camera node triggered via MQTT on access event 
- “Magnetometer anomaly detected at 18:05:15” — potential tampering (magnetic interference above threshold) 
- “MQTT message received: 'door_auth_init' published by proximity sensor node” — event triggered by ultrasonic detection
- “Blockchain log entry created: access=granted | user=Matt | time=18:05:12 | image_hash=abc123” — permanent and immutable log stored
- “Mobile node connected successfully over Bluetooth and began passcode transmission” — authenticated transport channel established
- “Speaker tone ID: 01 (success chime) played for 2s” — auditory feedback aligned with access result
- “Admin user 'Matt' updated user list at 18:10:05” — configuration event logged to blockchain with timestamp

**Abstraction**: Data has been structured into discrete, meaningful events that the system can use for decision-making, traceability and real-time monitoring.

### 3. KNOWLEDGE – Interpreted patterns and causal relationships

At this level, the system understands why things are happening, combining multiple pieces of information to derive operational logic.

- Correlating each detected Bluetooth MAC address with a stored user profile and assigned access permissions
- Recognising consecutive failed passcode attempts as a probable intrusion  
- Identifying tampering from sustained magnetic field anomalies in the absence of any Bluetooth connection or passcode input
- Correlating ultrasonic presence detection + authorised Bluetooth connection + valid passcode input = valid access event  
- Associating camera image hashes with specific access attempts for traceability  
- Detecting anomalies: e.g. image capture without a matching MAC address or keypad input, suggesting unauthorised presence
- Linking speaker tone feedback to authentication outcomes to reinforce user interaction behavior
- Matching admin configuration changes (e.g. user list updates) with timestamps and logged blockchain transactions

**Abstraction**: Information is now interpreted with meaning, linked across time and components to generate operational insights.

### 4. WISDOM – Strategic response, decision-making and system autonomy

This is the highest layer, where the system or administrator makes proactive, intelligent decisions based on interpreted knowledge, enabling adaptive behavior, policy enforcement and long-term system improvement.

- Automatically revoke or suspend access privileges for users exhibiting suspicious behavior, such as repeated failed authentications combined with tampering indicators 
- Send immediate alert to admin dashboard with captured image and user/device data  
- Dynamically enforce access windows by restricting entry to known usage patterns (e.g. authorised time-of-day ranges per user)  
- Update blockchain with both event outcome and evidence (sensor values + images) for audit integrity  
- Trigger system lockdown mode upon confirmed tampering (e.g. sustained magnetometer anomaly), blocking all access attempts until manually reset
- Recommend passcode reset policy based on historical credential exposure  
- Use behavioral metrics to identify insider threats or misuse (e.g. valid access attempts outside normal time)
- Trigger extended image capture or re-capture when entry patterns deviate from normal authentication behavior
- Dynamically adjust sensor thresholds based on environmental feedback, time of day or sensor calibration drift  
- Generate periodic system health and security summaries to notify administrators of anomalies or policy violations  
- Restrict temporary user accounts to single-use or tightly time-bound MAC/device configurations  

**Abstraction**: Knowledge is now applied to automate decisions, enforce security policies, and adapt system behavior — adding real-world value.

## Deliverables and Key Performance Indicators
For the project to be considered a success, the following Key Performance Indicators (KPIs) are to be met:

1. Authentication Success Rate (%)
- Formula: `(Successful Authentications / Total Authentication Attempts) × 100`
- Purpose: Measures reliability and efficiency of user authentication.

2. Tamper Detection Accuracy (%)
- Formula: (True Tamper Detections / Total Tamper Events) × 100
- Purpose: Evaluates the effectiveness of magnetometer and ultrasonic sensors in detecting real threats versus false positives.

4. Blockchain Logging Integrity (%)
- Formula: (Logged Events Verified / Total Events Triggered) × 100
- Purpose: Ensures that all events (access, tamper, etc.) are immutably recorded and retrievable.

5. Average Access Time (seconds)
- Formula: Total Time from Detection to Unlock / Number of Access Events
- Purpose: Measures the speed of the system from presence detection to door unlocking, impacting user experience.

6. Bluetooth Detection Latency (ms)
- Formula: Average time from Bluetooth signal detection to initiation of passcode prompt
- Purpose: Measures responsiveness of the system in recognizing authorized devices.

8. Image Capture Success Rate (%)
- Formula: (Successful Image Captures / Total Access Attempts) × 100
- Purpose: Assesses reliability of the camera node in documenting access events.

9. MQTT Communication Reliability (%)
- Formula: (Successful MQTT Transactions / Total MQTT Messages Sent) × 100
- Purpose: Evaluates the robustness of inter-node communication, critical for system coordination.

10. Credential Revocation Response Time (seconds)
- Formula: Average time from revocation command to enforcement
- Purpose: Measures how quickly the system can react to revoked access, affecting real-time security.

## Project Management

## Required Equipment