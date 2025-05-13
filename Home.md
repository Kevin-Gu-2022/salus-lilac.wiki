# Smart Entry System with Sensor-Triggered Blockchain Logging <br>*Salus-Lilac*, CSSE4011 Final Project

## Team & Contribution
#### Kevin Gu

#### Lachlan Chun

#### Xinlin Zhong

## Project Description
The **Smart Entry System** is a secure and intelligent access control solution designed to enhance safety and convenience across a range of settings – including homes, offices, warehouses, and other secured environments. The system combines embedded sensor nodes, Bluetooth-based user authentication, MQTT-based sensor communication, and blockchain-backed event logging to create a tamper-resistant and verifiable method of entry.

Traditional access systems rely on physical keys or shared passcodes, which are prone to being lost, stolen, duplicated, or misused. They also typically lack a reliable and immutable record of access events. In increasingly connected environments, there is a growing demand for flexible, user-specific, and auditable access mechanisms.

This project introduces a keyless, sensor-driven entry system that detects and authenticates visitors in real time, and logs all interactions immutably on the blockchain. The base node stores a personalised configuration for each authorised user, including a unique Bluetooth MAC address, an alias, an individual passcode, and an access status (e.g., permanent or temporary). This provides fine-grained control over who can enter and when, offering a more secure and flexible alternative to systems that rely on a single shared passcode – which can be easily leaked, reused without oversight, or exploited if not regularly updated. If access needs to be revoked, the base node can remove the user’s credentials immediately, ensuring that outdated or misused credentials no longer pose a security risk.

#### Base Node
The base node is the central control unit of the system and is responsible for managing user access. It stores the configuration for each authorised user, including their unique Bluetooth MAC address, an alias, a passcode, and access status (permanent or temporary). The base node handles the authentication process by detecting the mobile device’s Bluetooth connection and verifying the passcode associated with the device's unique MAC address. Only devices with a registered MAC address are allowed to attempt authentication. Once the connection is authorised, the base node verifies the passcode and grants or denies access accordingly. It also communicates with the camera and sensor nodes (ultrasonic and magnetometer) via MQTT to monitor visitor presence and detect tampering or unauthorised access attempts. Upon successful authentication, the base node triggers the servo motor to simulate door unlocking, plays an audio confirmation through a speaker, and logs all interactions immutably on the blockchain. The base node also has the ability to update or remove user credentials in real time, ensuring the system remains secure. Additionally, the base node allows the number of invalid passcode attempts to be configured, enabling the system to lock out or temporarily disable further attempts after a set number of failed entries.

#### Mobile Node
The mobile node is a portable device that interacts with the base node via Bluetooth for authentication. Upon successful Bluetooth connection, the mobile node presents a keypad interface for the authorised user to enter their passcode. This passcode is then transmitted securely to the base node for verification. If the passcode matches the one stored on the base node for that specific user, access is granted. The mobile node also provides visual feedback to the user, showing whether the passcode was entered correctly or not.

#### Sensor Nodes (Ultrasonic and Magnetometer)
The sensor nodes consist of an ultrasonic distance sensor and a magnetometer. These nodes are responsible for continuously monitoring the environment around the entry point. The ultrasonic sensor detects the presence of visitors by measuring proximity, while the magnetometer monitors for signs of physical tampering, such as forced entry or attempts to manipulate the system enclosure.

Both sensors communicate with the base node via MQTT, sending real-time data used to assess visitor presence and detect suspicious activity. When a visitor is detected, the sensor data triggers the base node to initiate the password entry process. In the case of tampering, an alert is raised, and both scenarios result in events being logged immutably to the local blockchain, creating a verifiable and tamper-resistant audit trail. This sensor-driven approach enhances situational awareness and ensures the system responds dynamically to both expected and anomalous activity.

#### Camera Node
The camera node captures images of visitors during interaction with the base node. Upon each access attempt - whether successful or failed - the base node sends an MQTT signal to the camera node to trigger image capture. These images are forwarded to the web dashboard to provide visual verification and strengthen the audit trail. The camera operates independently of user input, ensuring consistent event logging without requiring manual triggers.

#### Actuators (Servo Motor and Speaker)
The system includes a servo motor and a speaker to provide physical and auditory feedback during access events. The servo motor controls the entrance opening mechanism, unlocking it upon successful authentication. The speaker emits confirmation tones for successful entries or warning sounds on failed attempts or tampering. Control signals are sent from the base node via GPIO/PWM, ensuring coordinated and immediate response to access events.

#### Web Dashboard
The dashboard is the user interface that provides a comprehensive view of the system's status and event history. It displays real-time information about system status, including whether the door is locked or unlocked, any failed access attempts, and tampering events. Since all interactions are logged on the blockchain, the dashboard allows administrators to review immutable records of every event. This ensures full transparency and provides a secure, auditable trail of all access activity.

## System Overview

## System Integration

## Wireless Network Communications

## Algorithm Schemes

## DIKW Pyramid Abstraction
![DIKW Hierarchy](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwisdomjunkie.blog%2F2017%2F04%2F25%2Fdikw-hierarchy-understanding-the-concept-of-wisdom%2F&psig=AOvVaw1onBDnyFkVKCs3EgzSuB0e&ust=1747237818267000&source=images&cd=vfe&opi=89978449&ved=0CBYQjRxqFwoTCICE27vmoI0DFQAAAAAdAAAAABAU)

## Deliverables and Key Performance Indicators

## Project Management

## Required Equipment